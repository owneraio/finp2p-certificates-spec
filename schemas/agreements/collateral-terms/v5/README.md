# collateral-terms/v5

v4's machine, with one thing changed: a manual resolve and its answer now say what they are
about exactly once, in the event's reference list, and the body no longer repeats it.

Everything else is v4 byte for byte. Same states, same transitions, same other events.

## What changed

### 1. `manual-resolve` carries only its own id and a reason

Gone: `reportId`, `exceptionIds`. The exceptions a request answers are the ones the event CITES,
and the report is the one holding them.

```
v4   { manualResolveId, reportId, exceptionIds, reason }
v5   { manualResolveId, reason }
```

`manualResolveId` stays. The id is born on the request and clients answer by it through the API.

### 2. `manual-resolve-decision` becomes two documents

`manual-resolve-accepted.schema.json` and `manual-resolve-rejected.schema.json`, selected by event
type. Each pins `status` to the one value its type can carry:

```
v4   one document, "status": { "enum": ["accepted", "rejected"] }
v5   two documents, "status": { "const": "accepted" } / { "const": "rejected" }
```

Gone from the answer body: `reportId`, `manualResolveId`, `exceptionIds`. Which request is answered
is the citation.

### 3. The answer guards require exactly one request

Both answer guards gain:

```
event.referencedEventIds.exists_one(m, agreement.events.existsByIdAndType(m, 'manual-resolve'))
```

An answer citing two requests decides neither, so it is refused at the door rather than admitted
and dropped later.

## Why

The outcome and the subject were each named twice: once in the signed reference list, which the
admission guards read, and once in the base64 body, which nothing checked until the fold. When the
two disagreed the event was admitted, the state machine moved, the fold refused to apply it, and the
answer guard still counted the dead accept. The exception it was about could then never be answered
again for the life of the agreement.

Removing the second naming leaves nothing to disagree with. Pinning `status` by event type does the
same for the outcome.

## For a client

Through the collateral API nothing changes. `POST /collateral/reports/{reportId}/manual-resolves`
still takes `{exceptionIds, reason}`, and the respond endpoint still takes `{status, reason}`. The
facade turns those into citations.

Through the generic agreement events API, put the ids in `reference` rather than in the payload, and
cite the exception EVENT ids rather than the business `exceptionId` values. Read them off the
agreement log.

## For a reader of the log

A manual resolve no longer says which report it belongs to. Walk its citation to the exception, and
the exception's citation to the report. Anything that selected these events by `payload.reportId`
has to follow the chain instead.
