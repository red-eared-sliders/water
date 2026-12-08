# water — H2O Obsidian Vault

Obsidian knowledge graph for Red-Eared Slider water chemistry, biological filtration, water-change SOPs, test logs, and troubleshooting runbooks.

## Opening in Obsidian

1. Clone this repository:
   ```bash
   git clone https://github.com/red-eared-sliders/water.git
   ```
2. Open Obsidian -> **Open folder as vault** -> select the `water/` directory.
3. Start at [`00_Home.md`](./00_Home.md).

## Vault Layout

```text
water/
├── .obsidian/                 # Preconfigured Obsidian vault settings & graph color groups
├── 00_Home.md                 # Master Map of Content (MOC)
├── 00_Inbox/                  # Quick captures & unsorted notes
├── 01_Daily/                  # Daily water logs (YYYY-MM-DD)
├── 02_Water_Chemistry/        # Parameters, nitrogen cycle, dechlorination & source water
├── 03_Protocols_and_SOPs/     # Water change SOP, testing SOP, filtration & flow sizing
├── 04_Troubleshooting/        # Water quality triage & emergency runbook
├── 05_Templates/              # Daily log, water test record, and incident report templates
└── 99_Attachments/            # Diagrams, photos, and reference charts
```

## Quick Parameter Reference (Adult Red-Eared Slider)

| Parameter | Healthy Target | Action Threshold |
| :--- | :--- | :--- |
| **Ammonia (`NH3/NH4+`)** | `0 ppm` | Any reading `> 0 ppm` |
| **Nitrite (`NO2-`)** | `0 ppm` | Any reading `> 0 ppm` |
| **Nitrate (`NO3-`)** | `< 20–40 ppm` | `> 40 ppm` |
| **pH** | `6.5–8.0` (stable) | Sudden swing `> 0.5` |
| **KH** | `3–8 dKH` | `< 2 dKH` |
| **GH** | `4–12 dGH` | `< 3 dGH` |
| **Water Temp** | `75–78 °F` (`78–82 °F` hatchlings) | `< 72 °F` or `> 82 °F` |

## Git Hygiene

Dynamic workspace state (`.obsidian/workspace*.json`, `.obsidian/cache/`, `.trash/`) and secrets are excluded via [`.gitignore`](./.gitignore) so the vault stays clean across devices.
