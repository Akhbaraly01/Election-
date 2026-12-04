# Nigeria electoral geography register — public source snapshot

**Snapshot date:** 2026-12-04  
**Status:** National counts recorded; complete underlying rows not yet acquired.  
**Scope:** Public geographic reference data only.

## National counts reported by NEIS

The current indexed NEIS methodology page reports these database figures:

| Tier | NEIS-displayed count |
|---|---:|
| Registered-voter baseline | 93,755,885 |
| States and FCT | 37 |
| Local Government Areas | 774 |
| Electoral wards / Registration Areas | 8,809 |
| Polling units | 176,846 |
| Senatorial districts | 109 |
| Federal constituencies | 360 |
| State Assembly constituencies | 993 |

Sources:
- https://polls.neis.ng/methodology
- https://neis.ng/

These are values displayed by NEIS, not an independent reconciliation of every geography or voter-register row. NEIS itself says source reconciliation and unresolved geography work are tracked separately. The registered-voter baseline is not a current voter register.

## Other public directory reference

Nigeria Open Data's polling-unit directory has been indexed as reporting 176,846 polling units in 8,809 wards across 36 states and the FCT and provides a state/LGA/ward browsing interface:

https://www.nigeriaopendata.com/elections/polling-units

Earlier indexed directory values included:
- Bauchi: 5,423 polling units, 20 LGAs, 212 wards.
- Kano: 11,222 polling units, 44 LGAs, 484 wards.
- FCT: 2,822 polling units, 6 LGAs, 62 wards.
- Ekiti: 2,445 polling units, 16 LGAs, 177 wards.

The current NEIS methodology page separately displays 2,444 polling units for Ekiti. This one-unit difference is a reconciliation item, not something to silently resolve by choosing one figure. The state-level directory values are transcribed from indexed public content and should be checked against the live source before operational use.

## Official lookup

INEC provides a public polling-unit locator at:

https://www.inecnigeria.org/polling-units/

Use INEC's official portal as the primary authority for current polling-unit assignments and locations. This repository does not claim to be an official INEC register. Respect the portal's published terms; do not automate collection or bulk-copy personal voter details.

## Missing data required for a complete register

The following raw geographic rows still need to be obtained from a lawful, authoritative public source and committed with provenance:
- All 37 state/FCT records and official identifiers.
- All 774 LGA records with parent-state identifiers.
- All 8,809 ward/Registration Area records with parent-LGA identifiers.
- All 176,846 polling-unit records with stable INEC identifiers, names, codes, parent ward identifiers and source status.
- Coordinates only where explicitly published by an authoritative source; null values must remain null.

No missing rows have been fabricated. No voter names, photographs, addresses, PVC details, or private agent/observer information belong in this public repository.
