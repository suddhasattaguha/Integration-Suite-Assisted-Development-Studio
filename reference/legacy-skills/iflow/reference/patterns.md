# Flow patterns and design rules

Rules follow SAP's published "Integration Flow Design Guidelines" (copyable packages in Integration Suite → Discover).

## Patterns (step skeletons)

### P1 Scheduled pull and push (polling, delta)
Timer Start → Content Modifier (read last-run variable, set query params) → Request-Reply (OData receiver, S/4 via Cloud Connector; paging via Looping Process Call if large) → Router (no data? → Terminate/End) → Mapping (Message Mapping / XSLT / Groovy) → Request-Reply or Send (target, e.g. HTTP OAuth2) → Write Variables (new last-run timestamp) → End
Exception Subprocess: Error Start → Content Modifier (error details) → Error End

### P2 Synchronous API facade (request-reply)
HTTPS Sender → Content Modifier (headers/properties) → optional XML Validator / Converter → Request-Reply (backend) → Mapping → End Message (response)
Exception Subprocess: build an error response → Escalation End or End Message with HTTP status header (`CamelHttpResponseCode`)

### P3 Asynchronous guaranteed delivery
Flow A: Sender (HTTPS/IDoc/SOAP) → minimal checks → Send to JMS queue → End (fast acknowledgement)
Flow B: JMS Sender (retry, exponential backoff, max attempts) → Idempotent Process Call → Mapping → Request-Reply/Send target → End
Exception Subprocess in B: Error End (message stays in queue for retry) or move to dead-letter after max retries

### P4 Event-driven
AMQP Sender (Event Mesh queue, S/4 business event) → Content Modifier (extract key) → Request-Reply (OData read full object from S/4) → Mapping → target → End

### P5 Split and process a batch
Sender/Timer → Request-Reply (get batch) → Splitter (General/Iterating, streaming) → per-item mapping → Send/Request-Reply → Gather (if combined response needed) → End

### P6 Content-based routing / multi-target
Sender → Router (conditions + default) → branch-specific mapping → receivers; or Multicast (parallel/sequential) → Join → Gather when all must be called

### P7 Enrichment / lookup
… → Content Enricher (lookup system, key-based enrich) or Request-Reply + Content Modifier → …; codes via Value Mapping

### P8 File transfer
SFTP Sender (poll, post-processing: archive/delete) → Converter (CSV→XML) → Mapping → target; or reverse with SFTP receiver

## Design rules (checklist)
1. **Boundaries**: set timeouts, payload size expectations, transaction handling (Required when JMS/Data Store/JDBC participate).
2. **Decouple**: use JMS/ProcessDirect to separate inbound acknowledgement from slow targets.
3. **Readability**: name every step meaningfully; one purpose per Local Integration Process; avoid giant scripts.
4. **Errors**: Exception Subprocess in every process; meaningful error text in a property/header; decide retry vs fail.
5. **Security**: least-privilege roles, no secrets in content, OAuth2/certificates to cloud.
6. **Idempotency**: Idempotent Process Call or target-side upsert when re-delivery is possible.
7. **Externalization**: all environment-specific values as parameters ({{param}}).
8. **Monitoring**: set `SAP_ApplicationID` / custom header properties for MPL search; payload logging only behind a debug parameter.
9. **Scripting**: only when no standard step fits; prefer Groovy; no hard-coded values.
10. **Reuse**: check Discover for SAP standard content first; use ProcessDirect for shared sub-flows.
