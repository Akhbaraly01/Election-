# Nigeria electoral geography register — public source snapshot

**Snapshot date:** 2026-12-04  
**Status:** National counts recorded; complete underlying rows not yet acquired.  
**Scope:** Public geographic reference data only.

## National counts reported by NEIS

The NEIS methodology page currently reports these database counts:

| Tier | Reported count |
|---|---:|
| States and FCT | 37 |
| Local Government Areas | 774 |
| Electoral wards / Registration Areas | 8,809 |
| Polling units | 176,846 |
| Senatorial districts | 109 |
| Federal constituencies | 360 |
| State Assembly constituencies | 993 |

Source: https://polls.neis.ng/methodology

The NEIS homepage repeats the 37 / 774 / 8,809 / 176,846 hierarchy: https://neis.ng/

These are values reported by NEIS, not an independent reconciliation of every geography row.

## Other public directory reference

Nigeria Open Data's polling-unit directory also reports 176,846 polling units in 8,809 wards across 36 states and the FCT and provides a state/LGA/ward browsing interface:

https://www.nigeriaopendata.com/elections/polling-units

Its indexed page displayed examples including:
- Bauchi: 5,423 polling units, 20 LGAs, 212 wards.
- Kano: 11,222 polling units, 44 LGAs, 484 wards.
- FCT: 2,822 polling units, 6 LGAs, 62 wards.
- Ekiti: 2,445 polling units, 16 LGAs, 177 wards.

These state-level figures are transcribed from the public directory's indexed page and should be checked against the live directory before operational use.

## Official lookup

INEC provides a public polling-unit locator at:

https://www.inecnigeria.org/polling-units/

Use INEC's official portal as the primary authority for current polling-unit assignments and locations. This repository does not claim to be an official INEC register.

## Missing data required for a complete register

The following raw rows still need to be obtained from a lawful, authoritative public source and committed with provenance:
- All 37 state/FCT records and official identifiers.
- All 774 LGA records with parent-state identifiers.
- All 8,809 ward/Registration Area records with parent-LGA identifiers.
- All 176,846 polling-unit records with stable INEC identifiers, names, codes, parent ward identifiers and source status.
- Coordinates only where explicitly published by an authoritative source; null values must remain null.

No missing rows have been fabricated.