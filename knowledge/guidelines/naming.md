# Naming guideline — SAP BTP Integration Suite

Source of truth: `templates/specs/Naming_Guideline_BTP_IS.docx` (v0.1 baseline, Draft). This file is its agent version:
same rules, same IDs (NR-nn). When the Word document changes, regenerate this file from it. Cite rule IDs in designs and reviews.

## 1. General rules
| ID | Rule |
|---|---|
| NR-01 | Every customer artefact Id starts with the customer prefix `Z` (`Z_`, `ZVM_` …). |
| NR-02 | Ids use ASCII letters, digits and `_` only. No spaces, hyphens, dots, umlauts or special characters. |
| NR-03 | Segments are PascalCase, separated by `_` (`Z_S4_SalesOrder_Replicate_SFDC`). |
| NR-04 | Ids ≤ 60 characters; shorter where possible. Some runtime objects have lower limits (verify on the tenant). |
| NR-05 | Ids cannot be renamed after creation (only display names). Agree the Id in design review. |
| NR-06 | No environment names (DEV, QA, TEST, PRD …) in any Id, parameter or alias; environment values come from parameters. |
| NR-07 | No version numbers in Ids; use the artefact version. Exception: a breaking change that must run in parallel gets `_V2`. |
| NR-08 | English only; only registered codes from Appendix A–C. |
| NR-09 | No person names, project codes or ticket numbers in Ids (put them in description or tags). |
| NR-10 | Display names are readable sentences: `<Action> <Object> from <Source> to <Target>`. |
| NR-11 | Descriptions start with the spec reference (Interface ID, e.g. `INT-0042`), then one sentence of purpose. |

## 2. Building blocks
| Segment | Meaning | Format | Examples |
|---|---|---|---|
| `<Domain>` | Business area owning the content | 2–4 uppercase letters (Appendix C) | `SD`, `FIN`, `CMN` |
| `<Source>` / `<Target>` | System code of sender / receiver | Appendix A | `S4`, `SFDC` |
| `<Object>` | Business object, singular | PascalCase noun (Appendix B) | `SalesOrder` |
| `<Action>` | What the flow does | Verb below | `Replicate` |
| `<Purpose>` | Short purpose of shared objects | PascalCase, ≤ 20 chars | `ErrorHandling`, `Resend` |

Action verbs:
| Verb | Use when | Style |
|---|---|---|
| Replicate | Master/transactional data copied to another system (create and change) | Async |
| Create / Update / Upsert / Delete | One explicit operation on the target | Async or sync |
| Post | Posting a business document (invoice, journal entry, goods movement) | Async |
| Send | Delivering a message or file without target-side business logic | Async |
| Get | Synchronous read/query on behalf of a caller | Sync |
| Sync | Bi-directional alignment of the same object | Async |
| Publish / Consume | Events to or from an event broker | Async |
| Notify | Alerts or notifications (mail, chat) | Async |
| Forward | Pass-through / routing without transformation | Async or sync |

## 3. Integration packages
| Object | Pattern | Example | Notes |
|---|---|---|---|
| Package Id | `Z<Domain><Source><Target>` or `Z<Domain><Theme>` | `ZSDS4SFDC`, `ZCMNCommon` | One package per integration group (spec field "Integration group") or per source–target pair; shared content in `ZCMN…` |
| Package name | `Z <Domain> – <Theme or Source to Target>` | `Z SD – S/4HANA to Salesforce Order-to-Cash` | May change later |
| Short description | Spec/programme reference + purpose | `INT-0040…0045: order-to-cash between S/4HANA and Salesforce` | |
| Tags | Domain, source, target, line of business | `SD`, `S4`, `SFDC`, `Sales` | |
| Vendor / Version | Company / package version | `ACME` / `1.0.0` | |

## 4. Integration artefacts (Ids are tenant-global)
| Object | Pattern | Example | Notes |
|---|---|---|---|
| Integration flow | `Z_<Source>_<Object>_<Action>_<Target>` | `Z_S4_SalesOrder_Replicate_SFDC` | Exactly five segments; display name `Replicate Sales Order from S/4HANA to Salesforce`. Enforced by the builder |
| Sub-flow (ProcessDirect) | `Z_<Domain>_<Purpose>_Sub` | `Z_CMN_ErrorHandling_Sub` | Not called by external systems |
| Value mapping | `ZVM_<Domain>_<Object>` | `ZVM_SD_OrderStatus` | Agency = system code (`S4`, `SFDC`); identifier = code list (`OrderStatus`) |
| Message mapping | `ZMM_<Source>_<Object>_<Target>` | `ZMM_S4_SalesOrder_SFDC` | One per direction and structure pair |
| Script collection | `ZSC_<Domain>_<Purpose>` | `ZSC_Common_Library` | Shared Groovy; prefer over scripts copied into iFlows |
| Function library | `ZFL_<Domain>_<Purpose>` | `ZFL_CMN_DateFormat` | UDFs for message mappings |
| Data type / Message type | `ZDT_<Object>` / `ZMT_<Object>_<Purpose>` | `ZDT_SalesOrder`, `ZMT_SalesOrder_Create` | |
| REST / SOAP / OData API | `ZRA_` / `ZSA_` / `ZOA_` + `<Object>_<Purpose>` | `ZRA_SalesOrder_Status` | |

## 5. Inside an iFlow
Participants, processes, channels:
| Object | Pattern | Example | Notes |
|---|---|---|---|
| Sender / receiver participant | `<System>` code | `S4`, `SFDC` | Add a role only if a system appears twice (`S4_Lookup`). In the spec: `system` field |
| Channel | `<IN\|OUT>_<Adapter>_<System>` | `IN_IDOC_S4`, `OUT_HTTP_SFDC` | Direction from the iFlow's view |
| Integration process | `Main – <Action> <Object>` | `Main – Replicate Sales Order` | |
| Local integration process | `LIP – <Purpose>` | `LIP – Enrich Customer` | One purpose each |
| Exception subprocess | `Exception – <Scope>` | `Exception – Main` | One per process |

Flow steps and files:
- Steps: `<Verb> <Object or purpose>` in Title Case with spaces: `Set Monitoring Headers`, `Map Order to Salesforce`, `Check Order Type`, `Call Salesforce Upsert`. Never keep default names (`Content Modifier 1`) — always set `name` on every spec step.
- Router routes describe the condition (`Order Type ZOR or ZRUS`); the default route says what happens (`Default – Not Relevant`).
- Groovy: file `<verb><Object>.groovy` camelCase (`setMonitoringHeaders.groovy`); functions camelCase.
- XSLT `<Source>_<Object>_to_<Target>.xsl`; schemas `<System>_<Object>[_<Variant>].xsd|wsdl|edmx`.

Headers, properties, variables:
| Object | Pattern | Example | Notes |
|---|---|---|---|
| Exchange property | camelCase | `orderNumber` | Default for values used inside the flow |
| Custom header | PascalCase | `OrderNumber` | Only when a receiver or the monitor needs it (headers leave the iFlow) |
| SAP standard headers | As defined by SAP | `SAP_ApplicationID`, `SAP_Sender`, `SAP_Receiver`, `SAP_MessageType` | Business key in `SAP_ApplicationID` |
| Reserved prefixes | Never for own names | `SAP_`, `Camel`, `JMS` | |
| Local / global variable | camelCase / `ZGV_<Domain>_<Name>` | `lastRunTimestamp` / `ZGV_SD_LastOrderSync` | Global variables always prefixed |

Externalized parameters:
| Object | Pattern | Example | Notes |
|---|---|---|---|
| Connection setting | `<Participant>_<Setting>` | `SFDC_Address`, `SFDC_Credential`, `SFDC_Timeout`, `S4_LocationID` | Spec receiver `name` = system code, so the prefix matches |
| Sender endpoint | `Sender_Address` | | As generated |
| Behaviour switch | `enable<Feature>` | `enableLog` | Boolean, default `false` |
| Tunable | `<feature><Unit>` | `maxRetries`, `pageSize` | Document default and range |

Endpoints:
| Object | Pattern | Example | Notes |
|---|---|---|---|
| HTTPS / SOAP sender path | `/<source>/<object>/<action>` | `/s4/salesorder/replicate` | Lowercase; `/v2` only for parallel breaking versions |
| IDoc sender path | `/idoc/<source>/<messagetype>` | `/idoc/s4/orders05` | One path per message type |
| ProcessDirect address | `/pd/<domain>/<purpose>` | `/pd/cmn/errorhandling` | Unique per tenant |

## 6. Runtime and security objects
| Object | Pattern | Example | Notes |
|---|---|---|---|
| JMS queue | `ZQ_<Source>_<Object>_<Target>` | `ZQ_S4_SalesOrder_SFDC` | Dead letter: + `_DLQ`. Length-limited (verify on tenant) |
| Data store | `ZDS_<Object>_<Purpose>` | `ZDS_SalesOrder_Resend` | Entry Id = business key |
| Number range | `ZNR_<Domain>_<Object>` | `ZNR_FIN_InvoiceBatch` | |
| User / OAuth2 client credentials | `<system>_<auth>` lowercase, auth `oauth` \| `basic` | `sfdc_oauth`, `s4_basic` | Same alias in every tenant. Enforced by the builder |
| Key pair / certificate | `<system>_cert` | `sfdc_cert`, `sfdc_sign_cert` | |
| PGP keys | `<partner>_pgp_<pub\|sec>` | `coupa_pgp_pub` | |
| Secure parameter | `<system>_<purpose>_secret` | `sfdc_webhook_secret` | |
| Cloud Connector location ID | Short uppercase landscape code | `S4RISE` | Same in all tenants if possible, else externalize |

## 7. Worked example (INT-0042, S/4HANA sales orders → Salesforce)
Package `ZSDS4SFDC` (`Z SD – S/4HANA to Salesforce Order-to-Cash`) · iFlow `Z_S4_SalesOrder_Replicate_SFDC` (`Replicate Sales Order from S/4HANA to Salesforce`) · description `INT-0042: replicate new and changed sales orders to Salesforce` · value mapping `ZVM_SD_OrderStatus` (agencies `S4`, `SFDC`) · message mapping `ZMM_S4_SalesOrder_SFDC` · channels `IN_IDOC_S4`, `OUT_HTTP_SFDC` · sender path `/idoc/s4/orders05` · parameters `Sender_Address`, `SFDC_Address`, `SFDC_Credential`, `SFDC_Timeout`, `enableLog` · queue `ZQ_S4_SalesOrder_SFDC` (+ `_DLQ`) · alias `sfdc_oauth` · `SAP_ApplicationID` = sales order number.

## 8. Governance
- Names are checked in design review (`review-checklist.md`) and, where possible, by the builder.
- New system codes, domains, objects or verbs are added to the appendices before first use; never invent one silently — propose it in the design under "Assumptions and open questions".
- Deviations go in the artefact description with reason and approver.

## Appendix A. System codes
| Code | System | Notes |
|---|---|---|
| S4 | SAP S/4HANA (RISE Private Cloud) | Add instance only if several (`S4FIN`) |
| ECC | SAP ERP Central Component | |
| SFDC | Salesforce | |
| SF | SAP SuccessFactors | |
| ARIBA | SAP Ariba | |
| CPQ | SAP CPQ | |
| SSC | SAP Sales and Service Cloud (C4C) | |
| COUPA | Coupa | |
| BASW | Basware | |
| EM | SAP Event Mesh / Advanced Event Mesh | |
| HTTP | Generic HTTP caller | Generic utility flows only |

## Appendix B. Business objects
`BusinessPartner` (customer/supplier master) · `SalesOrder` · `PurchaseOrder` · `SupplierInvoice` (AP) · `ARInvoice` (AR customer invoice) · `Product` (not `Material`) · `Employee` · `CostCenter` · `Quote`

## Appendix C. Domains
`SD` sales and distribution · `FIN` finance · `MM` procurement/materials · `HR` human resources · `LOG` logistics/warehouse · `MD` master data · `CMN` common/shared
