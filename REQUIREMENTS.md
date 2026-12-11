# Requirements: signalkit

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| signalkit | T2 | umbrella crate over the signal engine | MS-5, MS-6, MS-7: no hot path, service or binary |
| signalkit-core | T2 | snapshot store and velocity scoring (numbers others consume) | MS-5, MS-6, MS-7: no hot path, service or binary |
| signalkit-integrity | T2 | engagement-integrity signals (security adjacent) | MS-5, MS-6, MS-7: no hot path, service or binary |
