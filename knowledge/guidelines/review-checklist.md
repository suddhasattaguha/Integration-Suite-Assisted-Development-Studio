# Integration review checklist

## Blocking
- [ ] No credentials, tokens or hostnames hard-coded (use Security Material + externalised parameters)
- [ ] Exception subprocess present; failures are alertable
- [ ] Ids follow `naming.md`
- [ ] Auth to cloud targets is OAuth2 or client certificate
- [ ] On-prem / RISE connectivity via Cloud Connector with a defined location ID

## Warnings
- [ ] Payload logging disabled by default (debug parameter only)
- [ ] Idempotency defined for async/retry flows
- [ ] Message size and volume assumptions documented
- [ ] Monitoring: custom headers (SAP_ApplicationID / correlation id) set
