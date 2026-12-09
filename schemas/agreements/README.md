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

## Why a new directory, and not an edit

`collateral-terms/v5` exists because the manual-resolve documents had to change:
the answer split per outcome, and the request's duplicated `reportId` and
`exceptionIds` went away.

Editing v2, v3 and v4 in place was considered and dropped. No collateral
agreement existed anywhere at the time, so nothing signed would have broken, but
it would have left the published history dishonest: a reader fetching
`collateral-terms/v4` would get a document v4's agreements were never signed
against. A version is a claim about what was published under that name, and the
claim has to keep holding.

What a new version costs, and what it does not:

- the facade writes the shape the agreement's OWN bundle declares, so earlier
  bundles keep their body copies and v5 drops them;
- existing agreements keep their machine for life, so a defect closed in v5
  stays open on v2, v3 and v4 until an agreement is re-proposed;
- nothing needs evicting and nothing needs sequencing, because no published
  document changed.

The cache note still matters for any edit that IS taken in place: bodies are
cached for `agreement_schema_cache_ttl` (24h by default) in Redis, so a restart
does nothing, and the keys are `<prefix>:agreementSchema:<url>`.
