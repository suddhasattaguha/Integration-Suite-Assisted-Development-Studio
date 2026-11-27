# Adapters and connectivity — design reference

Sender = system calls the iFlow. Receiver = iFlow calls the system. Adapter availability depends on tenant and license; if unsure, say so.

## Common adapters
| Adapter | Sender | Receiver | Typical use | Auth options |
|---|---|---|---|---|
| HTTPS | ✓ | — | Inbound REST/HTTP calls to the iFlow | User role / client certificate / OAuth (BTP) |
| HTTP | — | ✓ | Outbound REST APIs (e.g. Salesforce REST) | None, Basic, Client Cert, OAuth2 Client Credentials, Principal Propagation |
| OData (V2/V4) | ✓ (V2) | ✓ | S/4HANA released APIs, SuccessFactors, any OData service | Basic, Client Cert, OAuth2, Principal Propagation |
| SOAP (SOAP 1.x / SAP RM) | ✓ | ✓ | SOAP web services; S/4 SOAP APIs | Basic, Client Cert, Principal Propagation |
| IDoc (via SOAP) | ✓ | ✓ | S/4 IDoc exchange | Basic, Client Cert |
| RFC | — | ✓ | Call BAPIs/function modules (via Cloud Connector) | Basic, Principal Propagation (via destination) |
| ProcessDirect | ✓ | ✓ | iFlow-to-iFlow calls on the same tenant (modular design) | — |
| JMS | ✓ | ✓ | Internal queues for async decoupling and retry | — |
| AMQP | ✓ | ✓ | Event Mesh / Advanced Event Mesh / brokers | OAuth2, Basic, Client Cert |
| Kafka | ✓ | ✓ | Kafka topics | SASL, Client Cert |
| SFTP / FTP | ✓ | ✓ | File transfer (polling sender) | SSH key / user+password (SFTP) |
| Mail | ✓ | ✓ | Notifications, mail-based exchange | Basic, OAuth2 |
| JDBC | — | ✓ | Databases (via data source) | Data source alias |
| AS2 / AS4 | ✓ | ✓ | B2B / EDI | Certificates |
| SuccessFactors | ✓ | ✓ | SF OData/SOAP/REST | Basic, OAuth2 |
| Ariba | ✓ | ✓ | SAP Ariba | Ariba credentials |
| XI | ✓ | ✓ | SAP PI/PO and S/4 proxies (XI protocol) | Basic, Client Cert |
| Timer (start event) | ✓ | — | Scheduled start (not an adapter, but the usual trigger) | — |

Salesforce: a dedicated adapter may be available separately; default to **HTTP receiver + OAuth2** against the Salesforce REST API unless the user says otherwise.

## S/4HANA RISE Private Cloud connectivity
- S/4 is on-premise from the iFlow's point of view → **Cloud Connector**: proxy type `On-Premise`, virtual host/port, **Location ID** if several connectors.
- Auth: technical user (Basic or client certificate) for system-to-system; Principal Propagation only when the end user must be passed through.
- Prefer **released APIs**: OData V2/V4 (e.g. `API_BUSINESS_PARTNER`), SOAP; IDoc only when no released API exists; RFC/BAPI as last resort.
- **S/4 → iFlow** (push): S/4 calls the HTTPS/SOAP/IDoc sender via Cloud Integration's public endpoint; or S/4 business events → Event Mesh → AMQP sender.

## Security rules
- Credentials live only in **Security Material** (User Credentials, OAuth2 Client Credentials, keystore). The design references **aliases** only.
- Inbound: restrict with role-based authorization (user role) or client certificates.
- Always set timeouts on receivers; externalize them.
