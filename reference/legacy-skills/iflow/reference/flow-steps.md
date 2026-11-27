# Cloud Integration flow steps — design reference

Grouped as in the integration flow editor palette. Names may vary slightly by tenant release; if a step is not available in the user's tenant, say so.

## Processes
| Step | Use when | Key settings |
|---|---|---|
| Integration Process | Main flow (exactly one entry per sender) | Transaction handling (Required for JMS/JDBC/Data Store), timeout |
| Local Integration Process | Reusable / readable sub-logic, loops | Called via Process Call / Looping Process Call |
| Exception Subprocess | Handle any error in its process | Error Start → steps → Error End / Escalation End / End Message |

## Events
| Step | Use when |
|---|---|
| Start Message | Flow triggered by a sender adapter |
| Timer Start | Scheduled/polling flows (run once, every N minutes, cron-like) |
| End Message | Normal end; returns response to sync sender |
| Error End | Mark message as failed (status FAILED) |
| Escalation End | End with ESCALATED status, e.g. after handled error in sync call |
| Terminate Message | Stop processing silently (e.g. nothing to do) |
| Error Start | First step inside Exception Subprocess |

## Message transformers
| Step | Use when | Key settings |
|---|---|---|
| Content Modifier | Set headers, exchange properties, body; read values via XPath/expressions | Header/property name, source type (constant, XPath, expression, header, property), body |
| Converter | Format change | CSV↔XML, JSON↔XML, XML↔JSON, EDI↔XML |
| Filter | Keep part of an XML payload | XPath, value type (node/nodelist/string) |
| XML Modifier | Remove XML declaration / namespaces | — |
| Message Digest | Hash for comparison/idempotency | Algorithm, canonicalization |
| Script | Logic no standard step covers | Groovy (preferred) or JavaScript; function name |
| Encoder / Decoder | Base64, GZIP, ZIP, MIME multipart | Type |

## Mappings
| Step | Use when |
|---|---|
| Message Mapping | Graphical structure mapping (XSD/WSDL/EDMX based) |
| XSLT Mapping | XML-to-XML transformations, complex restructuring |
| Operation Mapping | Reuse ES Repository / PI mappings |
| ID Mapping | Map IDs between systems (persisted) |
| Value Mapping (artifact) | Lookup tables (codes); used from mappings or scripts |

## Calls
| Step | Use when | Notes |
|---|---|---|
| Request-Reply | Synchronous call to a receiver; response replaces body | Most common external call |
| Send | Fire-and-forget to a receiver | Async; response ignored |
| Content Enricher | Merge a lookup response into the current payload | Combine or enrich (key-based) |
| Poll Enrich | Pull a file/message mid-flow (e.g. SFTP) | |
| Process Call | Call a Local Integration Process | |
| Looping Process Call | Repeat a local process (paging, e.g. OData $skiptoken) | Max iterations, condition |
| Idempotent Process Call | Process each message ID once (duplicate protection) | Message ID source, skip-on-duplicate |

## Routing
| Step | Use when | Key settings |
|---|---|---|
| Router | Content- or header-based branching | XML (XPath) or Non-XML (header/property) conditions; **always a default route** |
| Multicast | Same message to several branches | Parallel or Sequential; usually followed by Join + Gather |
| Splitter | Split large/batched payload | General, Iterating, IDoc, EDI, Zip/Tar, PKCS#7; streaming, parallel processing, grouping |
| Join | Merge branches after Multicast | |
| Gather | Combine split/multicast results | Combine strategy (e.g. concatenate, same XML format) |
| Aggregator | Collect related messages over time | Correlation expression, completion condition, timeout (uses Data Store) |

## Persistence
| Step | Use when |
|---|---|
| Data Store Operations (Write/Get/Select/Delete) | Store messages for later/async processing or retry |
| Write Variables | Keep values across runs (e.g. last successful timestamp for delta loads) |
| Persist | Save a message copy for audit/monitoring |

## Security
| Step | Use when |
|---|---|
| Encryptor / Decryptor | PGP or PKCS#7/CMS payload encryption |
| Signer / Verifier | PKCS#7/CMS, XML Digital Signature, Simple Signer |

## Validators
| Step | Use when |
|---|---|
| XML Validator | Validate payload against XSD before processing |
| EDI Validator | Validate EDI documents |

## Choosing quickly
- Need a value from payload for later → Content Modifier (property via XPath).
- Branch by content → Router (default route required).
- Call API and use response → Request-Reply; just deliver → Send.
- Paging through OData → Looping Process Call + Local Integration Process.
- Delta load → Write Variables (last run timestamp) + filter in query.
- Duplicates possible → Idempotent Process Call.
- Large batch → Splitter (streaming) → process → Gather if a combined result is needed.
