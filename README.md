# Ship Station: Starship Active Cooling

**CONCEPT — not SpaceX hardware**

**Current paper: Rev 1.9 — Published on GitHub (`Craignut/Starship-Active-Cooling`), 26 Dec 2026 — signed off by Craig Hoenderop.** Rev 1.9 specifies the windward hull-side board as the `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), retained by robotic capacitor-discharge (CD) stud-welded pins with ceramic retaining caps (Section 10.1A). Governing acreage peak `231.2 °C` at `400 kg/m³`, `7.2 °C` cooler than Rev 1.8 `238.4 °C` (`DERIVED`). Nominal board mass unchanged from Rev 1.8 (`0.0 kg` delta). The locked Rev 1.8 crown stack is unchanged. The §10.1A open engineering items (3-D post-foot recheck, CD-pin weld-foot check, coupon tests) remain open.

Rev 1.8 was published 26 Dec 2026 (AEDT) on `Craignut/Starship-Active-Cooling`, signed off by Craig Hoenderop, and is kept on `main` below. Craig Hoenderop's "fix all" (26 Dec 2026) locks S1 Option A, S4 and S3 as the Rev 1.8 baseline.

> [!IMPORTANT]
> **Errata, Rev 1.7 → Rev 1.8 (26 Dec 2026), locked by "fix all":**
>
> - **Revision:** ~~Rev 1.7~~ → **Rev 1.8**, published 26 Dec 2026 (AEDT).
> - **S1, LN₂ sizing — locked Option A:** usable capacity ~~`27.32 t`~~ → **`28.68 t`** (`DERIVED`), closing `84.89 kg/s × 5.63 min = 28.68 t` with purely passive chokes and `0` active throttling valves.
>   - Internal volume `38.788 → 40.719 m³` (`+1.931 m³`). Pocket cylinder length **`+239 mm` per tank** (`+0.477 m` total).
>   - Dry mass `8,869.6 → 9,244.0 kg` (**`+374.4 kg`**). Wet mass `37.103 → 38.882 t` (**`+1.779 t`**).
>   - **Option B discarded**, kept for traceability only: keep `27.32 t` usable plus active feed-valve throttling (`UNKNOWN` until valve dynamics are closed).
> - **S4, crown height — locked:** ~~`20.5 mm` and `30.5 mm` treated as a conflict~~ → open-field crown **`30.5 mm`** (`10.5 mm` board + `10.0 mm` `316H` T-slot bar + `10.0 mm` tube). Under the 8-barrel collector the tubes step down **`10.0 mm`** onto the bare board, crown `20.5 mm`, `2.0 mm` clearance under `Z_BOT = 22.5 mm` (`DERIVED`).
> - **S3, tube-to-barrel entry — locked:** ~~`90°` stub bend `PASS`~~ → **`PASS` withdrawn**. At the stepped-down centreline the `R = 25 mm` bend hits bottom dead centre at `43.9°`. Locked entry: **`φ = 25°`** forward of bottom dead centre with a **`63°` (`63.4°`) `R = 25 mm` bend**, within `1.6°` of normal, zero barrel lift, protrusion stays `137.0 mm`.
> - **S10:** the updated leeward hero prints **female sockets** ("4 passive female sockets", "FORWARD FEMALE SOCKETS", "AFT FEMALE SOCKETS").
> - **Labels:** the blanket bulk-label phrase is removed. Working-baseline inputs are no longer tagged `DERIVED`.
> - **S2 / S21:** Flight 16 coolant closure and descent-soak note added. LN₂ stands; LCH₄ and LOX are HARD KILL; He and CO₂ FAIL. The 1.0× Mode A case on `519.7 m²` uses `27.57 t`, which fits the locked `28.68 t` usable capacity. Descent / post-entry soak remains `UNKNOWN`.

## Paper

- [Ship_Station_Starship_Active_Cooling_Rev1.9.md](Ship_Station_Starship_Active_Cooling_Rev1.9.md) — Rev 1.9, published 26 Dec 2026 (AEDT), signed off by Craig Hoenderop.
- [Ship_Station_Starship_Active_Cooling_Rev1.9.pdf](Ship_Station_Starship_Active_Cooling_Rev1.9.pdf) — Rev 1.9 PDF, published 26 Dec 2026 (AEDT).

## Previous revision (archived, kept on `main`)

- [Ship_Station_Starship_Active_Cooling_Rev1.8.md](Ship_Station_Starship_Active_Cooling_Rev1.8.md) — Rev 1.8, published 26 Dec 2026 (AEDT).
- [Ship_Station_Starship_Active_Cooling_Rev1.8.pdf](Ship_Station_Starship_Active_Cooling_Rev1.8.pdf) — Rev 1.8 PDF, published 26 Dec 2026 (AEDT).


## Earlier published papers (kept on `main`)

- [Ship Station: Starship Active Cooling — Preliminary Rev 1.6 (PDF)](Ship_Station_Starship_Active_Cooling_Preliminary_Rev1.6.pdf) — previous published revision, 24 Dec 2026.
- [Preliminary Rev 1.5 (PDF)](Ship_Station_Starship_Active_Cooling_Preliminary_Rev1.5.pdf)
- [Preliminary Rev 1.4 (PDF)](Ship_Station_Starship_Active_Cooling_Preliminary_Rev1.4.pdf)
- [Preliminary Rev 1.3 (PDF)](Ship_Station_Starship_Active_Cooling_Preliminary_Rev1.3.pdf)

Rev 1.7 was not on `Craignut/Starship-Active-Cooling` `main`.

## Earlier renders (chronological, earliest first)

These four renders are already on `main` and are kept.

1. 24 Dec 2026, 3:13 PM AEDT — [Ship Station Rev 1.3 overview cutaway, pass 4](renders/01_ship_station_rev13_p4_2560x1440.png)

![01 — Ship Station Rev 1.3 Overview Cutaway (Pass 4)](renders/01_ship_station_rev13_p4_2560x1440.png)

2. 24 Dec 2026, 3:23 PM AEDT — [Ship Station Tile 21 collector and shoulder duct cutaway, pass 2](renders/02_ship_station_tile21_collector_cad_p2.png)

![02 — Ship Station Tile 21 Collector and Shoulder Duct Cutaway (Pass 2)](renders/02_ship_station_tile21_collector_cad_p2.png)

3. 24 Dec 2026, 4:39 PM AEDT — [Ship Station Tile 21 warmed N2 gas exit path](renders/03_ship_station_tile21_gas_exit_cad.png)

![03 — Ship Station Tile 21 Warmed N2 Gas Exit Path](renders/03_ship_station_tile21_gas_exit_cad.png)

4. 24 Dec 2026, 4:44 PM AEDT — [Ship Station Tile 21 welded cold inlet chokes](renders/04_ship_station_tile21_chokes_cad.png)

![04 — Ship Station Tile 21 Welded Cold Inlet Chokes](renders/04_ship_station_tile21_chokes_cad.png)

## S39 renders (chronological, earliest first)

Viewed 26 Dec 2026. Each carries "CONCEPT — not SpaceX hardware" and no personal name. The updated leeward hero prints **female sockets**.

1. 25 Dec 2026, 5:24 PM AEDT — [leeward hero, S39 nose cap, female sockets](renders/01_ship_station_v3_leeward_hero_s39_2560x1440.png)

![Ship Station Starship V3 leeward hero, S39 nose cap, female sockets, 25 Dec 2026 5:24 PM AEDT](renders/01_ship_station_v3_leeward_hero_s39_2560x1440.png)

2. 25 Dec 2026, 5:24 PM AEDT — [windward orbital view, S39 nose cap](renders/02_ship_station_v3_windward_orbit_x_s39_2560x1440.png)

![Ship Station Starship V3 windward orbital view, S39 nose cap, 25 Dec 2026 5:24 PM AEDT](renders/02_ship_station_v3_windward_orbit_x_s39_2560x1440.png)

3. 25 Dec 2026, 5:27 PM AEDT — [leeward orbital view, S39 nose cap](renders/03_ship_station_v3_leeward_orbit_x_s39_2560x1440.png)

![Ship Station Starship V3 leeward orbital view, S39 nose cap, 25 Dec 2026 5:27 PM AEDT](renders/03_ship_station_v3_leeward_orbit_x_s39_2560x1440.png)

## Rev 1.9 renders (chronological, earliest first)

Signed off by Craig Hoenderop, 26 Dec 2026. Each carries "CONCEPT — not SpaceX hardware" and no personal name. The historical render `02_ship_station_tile21_collector_cad_p2.png` (24 Dec 2026) is kept unchanged; the brand-cleaned Rev 1.9 collector CAD is a new file.

1. 26 Dec 2026, 2:17 PM AEDT — [Ship Station Rev 1.9 Tile 21 collector CAD, pass 2, brand-cleaned](renders/29_ship_station_rev19_collector_cad_p2.png)

![Ship Station Rev 1.9 Tile 21 collector CAD, pass 2, brand-cleaned, 26 Dec 2026 2:17 PM AEDT](renders/29_ship_station_rev19_collector_cad_p2.png)

2. 26 Dec 2026, 2:17 PM AEDT — [Ship Station Rev 1.9 windward stack and board-pin cross-section](renders/30_ship_station_rev19_windward_stack_cross_section.png)

![Ship Station Rev 1.9 windward stack and board-pin cross-section, 26 Dec 2026 2:17 PM AEDT](renders/30_ship_station_rev19_windward_stack_cross_section.png)

> **No item in this design is locked without Craig Hoenderop's explicit sign-off.** S1 Option A, S3 and S4 are locked by his "fix all" on 26 Dec 2026.
