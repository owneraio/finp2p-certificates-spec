# Agreement schema bundles

One directory per `termsType`, one subdirectory per version: `<family>/<version>/`
holds `agreement.schema.json`, `definition.dsl.json` and an `events/` document
per event type. The version directory IS the wire value — `collateral-terms/v4`
is both the folder here and the `termsType` on the agreement.

## A published version is immutable once an agreement is signed against it

A router does not fetch these documents by content hash. It resolves
`<registry prefix> + <termsType> + / + <path>`, and the prefix is deployment
configuration (`agreement_schema_document_prefix`), so the same url can serve
different bytes on different days. What closes that gap is the digest ritual:

1. at **propose**, the router fetches each document and writes its sha256 into
   the agreement definition;
2. both parties **sign** the definition, digest included;
3. at **every event append**, the router re-fetches and refuses the event if the
   digest moved.

So editing a published document in place does not "update" the agreements that
already exist — it breaks them, permanently and one event type at a time, with
no re-pin API. Add a new version directory instead.

## The one exception taken so far

`collateral-terms` v2, v3 and v4 were edited in place in December 2026, when the
manual-resolve documents were split per outcome and the request's duplicated
`reportId` and `exceptionIds` were removed. That was safe only because no
collateral agreement existed anywhere at the time, on any bundle, so there was
nothing signed to break. Do not read it as precedent: once a family has live
agreements, the rule above is the only one.

Two things an in-place edit needs even then, and both were needed here:

- the routers' cached bodies must be evicted (`agreement_schema_cache_ttl`
  defaults to 24h and the cache is Redis-backed, so a restart does nothing);
  the keys are `<prefix>:agreementSchema:<url>`, one per edited document;
- it must land before the code that depends on it, because an agreement proposed
  against the old body pins the old digest for good.
