# CMS Medicare DMEPOS Fee Schedule Dataset (2026 Q4 — Top High-Demand HCPCS Codes)

Clean, analysis-ready CSV dataset of official **CMS Q4 2026 Durable Medical Equipment, Prosthetics, Orthotics, and Supplies (DMEPOS)** Medicare Part B fee schedule rates across **53 U.S. states and territories**.

- **Interactive Web Lookup (Free, No Login):** [DMEAtlas HCPCS Fee Schedule Directory](https://dmeatlas.com/hcpcs/)
- **ZIP-Level Hospital Bed (E0260) Calculator:** [DMEAtlas E0260 Fee Lookup](https://dmeatlas.com/tools/dme-fee-lookup/)
- **Official Source:** Centers for Medicare & Medicaid Services (CMS) `DMEPOS_OCT.csv` (Q4 2026 public release)

## Included High-Demand HCPCS Codes

| HCPCS | Equipment | Category | Non-Rural Range (53 States) | Interactive State Lookup |
| :--- | :--- | :---: | :--- | :--- |
| **E0260** | Semi-Electric Hospital Bed | CR | ZIP-level Q3/Q4 2026 | [E0260 ZIP & State Lookup](https://dmeatlas.com/tools/dme-fee-lookup/) |
| **A5500** | Diabetic Depth-Inlay Shoe (For Diabetics Only, Per Shoe) | TS | $90.63 – $90.63 | [A5500 Fee Schedule](https://dmeatlas.com/hcpcs/a5500/) |
| **E0100** | Cane (All Materials, Adjustable or Fixed) | IN | $6.11 – $20.35 | [E0100 Fee Schedule](https://dmeatlas.com/hcpcs/e0100/) |
| **E0114** | Underarm Crutches (Other Than Wood, Pair) | IN | $10.38 – $14.90 | [E0114 Fee Schedule](https://dmeatlas.com/hcpcs/e0114/) |
| **E0143** | Folding Wheeled Walker (Rollator) Without Seat | IN | $5.56 – $26.08 | [E0143 Fee Schedule](https://dmeatlas.com/hcpcs/e0143/) |
| **E0163** | Stationary Commode Chair With Fixed Arms | IN | $6.01 – $28.97 | [E0163 Fee Schedule](https://dmeatlas.com/hcpcs/e0163/) |
| **E0265** | Total Electric Hospital Bed | CR | $184.01 – $267.38 | [E0265 Fee Schedule](https://dmeatlas.com/hcpcs/e0265/) |
| **E0470** | Respiratory Assist Device (BiPAP Without Backup Rate) | CR | $129.84 – $237.27 | [E0470 Fee Schedule](https://dmeatlas.com/hcpcs/e0470/) |
| **E0570** | Nebulizer With Compressor | CR | $6.09 – $15.43 | [E0570 Fee Schedule](https://dmeatlas.com/hcpcs/e0570/) |
| **E0600** | Respiratory Suction Pump (Home Model) | CR | $55.46 – $96.87 | [E0600 Fee Schedule](https://dmeatlas.com/hcpcs/e0600/) |
| **E0601** | Continuous Positive Airway Pressure (CPAP) Device | CR | $50.04 – $100.22 | [E0601 Fee Schedule](https://dmeatlas.com/hcpcs/e0601/) |
| **E0627** | Seat Lift Mechanism (Electric, Incorporated Into Furniture) | IN | $28.85 – $54.68 | [E0627 Fee Schedule](https://dmeatlas.com/hcpcs/e0627/) |
| **E0630** | Hydraulic Patient Lift With Seat or Sling | CR | $68.78 – $112.76 | [E0630 Fee Schedule](https://dmeatlas.com/hcpcs/e0630/) |
| **E0781** | Ambulatory External Infusion Pump (Single or Multiple Channels) | CR | $309.33 – $396.36 | [E0781 Fee Schedule](https://dmeatlas.com/hcpcs/e0781/) |
| **E1390** | Home Oxygen Concentrator (Single Delivery Port) | OX | $94.56 – $177.16 | [E1390 Fee Schedule](https://dmeatlas.com/hcpcs/e1390/) |
| **E2103** | Non-Adjunctive Continuous Glucose Monitor (CGM) Receiver | IN | $25.61 – $30.13 | [E2103 Fee Schedule](https://dmeatlas.com/hcpcs/e2103/) |
| **K0001** | Standard Manual Wheelchair | CR | $25.23 – $53.63 | [K0001 Fee Schedule](https://dmeatlas.com/hcpcs/k0001/) |
| **K0004** | High Strength Lightweight Manual Wheelchair | CR | $48.55 – $163.93 | [K0004 Fee Schedule](https://dmeatlas.com/hcpcs/k0004/) |

## Schema (`cms-dmepos-2026-q4-top-hcpcs.csv`)

| Column | Description |
| :--- | :--- |
| `quarter` | CMS fee schedule quarter (`2026-Q4`) |
| `hcpcs_code` | 5-character HCPCS Level II code |
| `equipment_name` | Plain-language equipment name |
| `category` | CMS payment category (`CR` Capped Rental, `IN` Inexpensive/Routinely Purchased, `OX` Oxygen, `TS` Therapeutic Shoes) |
| `modifier` | Primary billing modifier (`RR` rental, `NU` new purchase, or `BASE`) |
| `state` | 2-letter U.S. state or territory code (53 jurisdictions) |
| `non_rural_fee_usd` | Published CMS non-rural (NR) allowable amount in USD |
| `rural_fee_usd` | Published CMS rural (R) allowable amount in USD (blank when not listed separately) |
| `est_20pct_coinsurance_nr_usd` | Illustrative 20% Original Medicare Part B coinsurance estimate (after deductible) |
| `cms_lcd` | Primary CMS Local Coverage Determination (LCD) identifier |
| `dmeatlas_lookup_url` | Direct link to the interactive state lookup and coverage guide on [DMEAtlas](https://dmeatlas.com/) |

## Quick Start (Python)

```python
import pandas as pd

df = pd.read_csv("cms-dmepos-2026-q4-top-hcpcs.csv")
print(df[df["hcpcs_code"] == "E0601"][["state", "non_rural_fee_usd", "rural_fee_usd"]].head())
```

## License & Scope

- Source CMS DMEPOS fee schedule data is U.S. public domain.
- Curated and maintained by [DMEAtlas](https://dmeatlas.com/) as an independent educational reference. Not affiliated with CMS or Medicare; schedule amounts do not represent individual claim determinations.
