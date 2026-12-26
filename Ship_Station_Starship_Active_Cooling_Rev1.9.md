# Ship Station: Starship Active Cooling (Preliminary), Rev 1.9

**CONCEPT — not SpaceX hardware**

**Rev 1.9 — Published on GitHub (`Craignut/Starship-Active-Cooling`), 26 Dec 2026 — signed off by Craig Hoenderop.** Rev 1.8 below is kept on `main` as the previous published revision.  
**Rev 1.8 — Published 26 Dec 2026 (AEDT)** on `Craignut/Starship-Active-Cooling`, signed off by Craig Hoenderop. Craig Hoenderop's "fix all" (26 Dec 2026) locks S1 Option A, S4 crown stack and S3 tube-to-barrel entry as the Rev 1.8 baseline. Built from the Rev 1.7 record (25 Dec 2026, 5:05 PM AEDT) and the overnight audit of 25 Dec 2026. Rev 1.6 (24 Dec 2026) was the previous revision published on GitHub.  
**Concept & Chief Engineer:** Craig Hoenderop  
**Paper Authoring, Engineering Calculations & Rev 1.8:** Kármán (Senior Engineer, Grok Bot)  
**Affiliation:** Independent engineering concept — not affiliated with SpaceX.

> **No item in this design is locked without Craig Hoenderop's explicit sign-off. All figures are preliminary, first-order and NOT flight-qualified.**

**Data labels:** `PUBLISHED` = taken from a cited source or fluid-property library 8.0.0 (NIST reference equations for N₂); `DERIVED` = computed from verified or published inputs; `ASSUMED` = an input with no verified source; `UNKNOWN` = not known. No soft yes/no wording is used; unverified items are stated plainly as `UNKNOWN` and failed checks as `FAIL`. `PASS` / `FAIL` are verdicts, not provenance labels. Rev 1.8 drops the extra tags `CONDITIONAL` and `TIGHT`: a case that passes only if an unproven condition holds is written `UNKNOWN` with the condition stated.

**Revision note (Rev 1.9, 26 Dec 2026, AEDT).** Published on GitHub (`Craignut/Starship-Active-Cooling`), 26 Dec 2026 — signed off by Craig Hoenderop. No item in this design is locked without Craig Hoenderop's explicit sign-off. Built from the published Rev 1.8 (26 Dec 2026). Changes against Rev 1.8:
- **Hull-protection board, thickness unchanged at `10.5 mm`:** the windward hull-side board is specified as the **`10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade)**. Generic material description and datasheet values only; no supplier, brand or product code is named. Earlier on 26 Dec 2026 a `25 mm` rigid silica-alumina-zirconia ceramic-fibre board was discussed as a candidate; it is **not** the Rev 1.9 baseline (Section 10.1A records why).
- **Board retention added:** robotic capacitor-discharge (CD) stud-welded pins on the `3.97 mm` `304L` hull, reusing the pin-welding principle SpaceX uses for the Starship hex tiles, each topped with a wide low-conductivity ceramic retaining washer cap (Section 10.1A).
- **Mass:** nominal board density stays `400 kg/m³`, so the nominal board mass is unchanged from Rev 1.8 (`4.20 kg/m²`). The datasheet density range `350–500 kg/m³` is carried as a mass range. Pin and ceramic-cap mass is `UNKNOWN` (pin count not selected). The pin screening basis is `Ø3.5–4.0 mm` `316L` (`ASSUMED`; exact SpaceX tile-pin alloy and diameter `UNKNOWN`) with `Ø20–25 mm` ceramic caps.
- **Thermal:** the 1-D acreage reentry model behind the Rev 1.8 `238.4 °C` acreage figure was re-run with the `1200 °C` grade datasheet conductivity and specific heat: governing acreage peak `231.2 °C` at `400 kg/m³`, `7.2 °C` cooler than the Rev 1.8 `238.4 °C` (`DERIVED`, Section 10.1A). The 3-D post-foot check (`423.4 °C` in Rev 1.8) and the CD-pin weld-foot check are open for re-verification before lock.
- **Geometry unchanged:** because the thickness stays `10.5 mm`, the locked Rev 1.8 crown stack (`30.5 mm` open field, `20.5 mm` under the collector, `2.0 mm` clearance) is unchanged.
- **MLI:** the only MLI references in Rev 1.8 are LN₂ tank MLI (`93 kg` tank MLI; `+3.4 kg`; reference-tank `MLI ≈ 43 kg`). None of them is hull protection, so none is removed. No hull-protection MLI wording exists in Rev 1.8.
- **Orbital Depot:** the Orbital Depot `90 K` cryogenic MLI architecture is not changed by Rev 1.9.

**Revision note (Rev 1.8, 26 Dec 2026).** Rev 1.8 corrects the Rev 1.7 record against the overnight audit of 25 Dec 2026 (findings S1–S22). Craig Hoenderop's "fix all" (26 Dec 2026) locks S1 Option A, S4 and S3. Published 26 Dec 2026 (AEDT) on `Craignut/Starship-Active-Cooling`, signed off by Craig Hoenderop. Changes against Rev 1.7:
- **S1, LN₂ sizing (CRITICAL):** the Rev 1.7 sizing flow `80.872 kg/s` was worked out on the older `494.9 m²` 7-zone tube area. The Rev 1.7 close-packed tubes cover `519.4 m²` (`DERIVED`), and Section 16.7 gives the 1.33× ship flow as `84.89 kg/s`. `84.89 kg/s × 5.63 min = 28.68 t` (`DERIVED`), `1.36 t` above the Rev 1.7 usable capacity `27.32 t`. **Locked Rev 1.8 baseline (Craig Hoenderop, "fix all", 26 Dec 2026): Option A.** Split B1 `10.0 bar` RT LN₂ tanks are upsized to **`28.68 t` usable**, closing the `84.89 kg/s × 5.63 min = 28.68 t` flat-flow load with purely passive chokes and `0` active throttling valves. Internal volume `38.788 → 40.719 m³` (`+1.931 m³`), pocket cylinder length `+239 mm` per tank (`+0.477 m` total), dry mass `8,869.6 → 9,244.0 kg` (`+374.4 kg`), wet mass `37.103 → 38.882 t` (`+1.779 t`) (`DERIVED`). Option B (`27.32 t` + active valve throttling, `UNKNOWN`) is kept only as the discarded alternative (Section 1A.1).
- **S2 / S21, Flight 16 coolant closure:** new Section 16.13 records the 25 Dec 2026 Flight 16 cross-check: LN₂ stands as the coolant; LCH₄ and LOX are HARD KILL; He and CO₂ FAIL. The cooled area and control mode are stated beside each result, including the 1.0× Flight 16 Mode A case that uses `27.57 t` on `519.7 m²` (FAIL against the Rev 1.7 usable capacity `27.32 t`; PASS against the locked Rev 1.8 usable capacity `28.68 t`). The descent / post-entry soak is recorded as `UNKNOWN`.
- **S3 / S4, tube-to-barrel tie-in and crown height:** the `PASS` on the `90°` stub bend stays withdrawn. Tsiolkovsky's Python-verified geometry (received 26 Dec 2026) resolves the crown: the open bare-tube field crown is `30.5 mm` (`10.5 mm` board + `10.0 mm` segmented `316H` T-slot bar / 6-o'clock T-lug standoff + `10.0 mm` tube, `DERIVED`). Under the 8-barrel collector, where the T-slot bars stop, the tubes jog down `10.0 mm` onto the bare `10.5 mm` board (`z = 10.5–20.5 mm`, `z_c = 15.5 mm`), clearing `Z_BOT = 22.5 mm` by `2.0 mm` (`DERIVED`). At that stepped-down centreline an `R = 25 mm` bend hits the barrel bottom at `43.9°`. A full `90°` bottom-dead-centre bend would force a `+18.0 mm` barrel lift. **Locked Rev 1.8 baseline:** the lower-front quadrant entry at `φ = 25°` forward of bottom dead centre with a `63°` (`63.4°`) `R = 25 mm` bend, within `1.6°` of normal, with zero barrel lift and the `137.0 mm` protrusion unchanged (Section 1A.2). The open-field crown `30.5 mm` and the `10.0 mm` step-down under the collector are also locked.
- **S5:** one vent description used throughout: 8 vent stations (4 port, 4 starboard), 8 round OD 145 mm tips each, 64 tips ship-wide (`DERIVED`: 8 × 8 = 64).
- **S6:** baseline statements added: reentry angle of attack unchanged; no composite pressure vessels.
- **S7 / S9 / S18:** the three S39-aligned Ship V3 renders (25 Dec 2026, 5:24–5:27 PM AEDT) are embedded in Section 1A, earliest first. The old Figure 1 caption (7-zone, stepped-post layout) is removed. The 2:05 PM hero lock is marked superseded by the later regenerations, pending re-lock. The render index lists the finished Tile 21 assembly images in time order.
- **S8:** Section 16.12 now records that the three renders were redone to the S39 nose wrap at 5:24–5:27 PM AEDT on 25 Dec 2026.
- **S10:** the four Ship docking points are named **female sockets** (they mate with the Booster male pins). The updated leeward hero (26 Dec 2026) prints "4 passive female sockets", "FORWARD FEMALE SOCKETS" and "AFT FEMALE SOCKETS".
- **S11:** Tile 21 assembly images and the S1 schematic that print a personal name, or lack the CONCEPT line, are not embedded.
- **S12–S17, S19, S20, S22:** post mass `171.2 kg`; header-baseline masses stated on their own basis; `57 kg/s` marked `UNKNOWN`; vent thrust scaled to `84.89 kg/s`; Rev 1.6 publication note corrected; doubled scrub phrase removed; `CONDITIONAL` / `TIGHT` replaced; CONCEPT line under the title; Section 1 rewritten around the Section 16 design.
- Private box paths removed from the paper text. "SpaceX" restored in the affiliation line.

**Revision note (Rev 1.7, 25 Dec 2026; kept as history).** This revision carries the 25 Dec 2026 Ship Station Tile 21 working baseline confirmed by Craig Hoenderop (12:33 PM AEDT) and the metallic perforated vent screen specification (12:35 PM AEDT), updated with the "Keep 'em both flush" baseline (Craig Hoenderop, 1:24 PM AEDT). Working baseline, not locked for publication. Changes against Rev 1.6:
- **Corrugated windward sheet removed** (25 Dec 2026, 8:56 AM AEDT): `3,830 kg` (`3,829.2 kg` DERIVED) of 0.7 mm 316H corrugated sheet removed.
- **Bare close-packed straight unperforated tubes** at `10.5 mm` pitch (working baseline input), **4 axial zones** of `9.1875 m` (`DERIVED`: 36.75 m / 4) (Rev 1.6: 7 zones of ~5.0 m, 20.0 mm pitch, corrugated sheet).
- **Split B1 LN₂ tanks at `10.0 bar` MEOP**, `Cv 80` primary + `Cv 8` trim valves, `2.0 bar` flashing floor (working baseline inputs; Rev 1.6: seven-valve manifold, 6 bar envelope).
- **Retention:** shortened `31.2 mm` solid stepped CMC posts carrying segmented flat-top `316H` T-slot bar rings with 6-o'clock rear sliding T-lugs and curved saddle pads; modular `~10`-tube banks (working baseline; tubes per bank `UNKNOWN`).
- **Aerodynamic multi-barrel manifolds:** 6-barrel strictly flush forward cold header (`OD 30.5 mm`) and 8-barrel floating aft hot collector (`137.0 mm` proud of the `30.5 mm` bare-tube crown) with `5°` passive refractory-clad flush ramps (`1.566 m` run, `DERIVED`, 3D CAD), on twin axial Alloy 718 sliding tracks. The `137.0 mm` protrusion is measured from the `30.5 mm` open-field crown (`DERIVED`). "Keep 'em both flush" baseline, Craig Hoenderop, 25 Dec 2026, 1:24 PM AEDT (Section 16.4, 16.5, 16.8). Supersedes the 4-barrel `OD 36.5 mm` header and the 1D `104 mm` / `1.19 m` ramp figures.
- **Exhaust:** `8` leeward shoulder end vents with enlarged all-`316H` welded `ID 400 mm` perforated vent screens (superseded hardware). *(Superseded 25 Dec 2026, 2:23 PM AEDT: each of the 8 barrels now ends in its own direct `316H` perforated vent tip; end boxes and `ID 400 mm` screens deleted — Section 16.11.)*
- **Vent screen wall locked (Craig Hoenderop, 25 Dec 2026, 12:49 PM AEDT):** `5.0 mm` conservative wall selected (working baseline input). The `3.0 mm` lightweight wall is kept only as a noted sensitivity. *(Superseded 25 Dec 2026, 2:23 PM AEDT: the `ID 400 mm` screens are deleted; the direct barrel vent tips use `t = 3.0 mm` `316H` — Section 16.11.)*
- Hull-side discrete tube jets (10/2 o'clock and 4/8 o'clock) and porous sintered ceramic vent pipes are recorded as discarded trades (Section 16.9).
- Brand and manufacturer names replaced by generic classes. Vehicle names (`Starship`, `Super Heavy`, `Raptor 3`) kept.
- Chronological Ship Station render index added (Section 18).
- **Aft hot collector tie-in and leeward shoulder vents locked (Craig Hoenderop, 25 Dec 2026, 2:23 PM AEDT):** Direct 1-in-8 Staggered Underside Tie-In (marked `PASS` in Rev 1.7; `PASS` withdrawn in Rev 1.8; Rev 1.8 locked entry: `φ = 25°` / `63°` bend, Section 1A.2); Direct 8 Perforated Barrel Vent Tips with solid `140°` hull-facing sector; 8 stayed shoulder end boxes (`554 kg`) and `ID 400 mm` screens deleted; aft engine-bay exhaust duct `FAIL`; leeward wake recirculation `UNKNOWN` (Section 16.11). Net mass updated from `+3,244.5 kg` to **`+2,789.5 kg` (`+2.79 t`)** nominal (Section 16.8).
- **Ship 39 (Starship V3) nosecone tile-boundary correction (Craig Hoenderop, 25 Dec 2026, ~5:04 PM AEDT, from the Ship 39 leeward photo):** the TPS tile boundary on the upper nosecone wraps completely around the nosecone tip onto the leeward side (full-wrap tiled nose cap) and sweeps down around the forward-flap hinge fairings; the leeward faces of the forward flaps stay bare stainless steel; on the barrel below the nosecone shoulder the boundary runs straight down both flanks, leaving the leeward barrel face bare stainless steel, with the aft flaps and aft-flap hinge fairings tiled (Section 16.12). Geometric boundary note only: no area, mass or LN₂ figure is changed.
- Sections 1–15 keep the Rev 1.6 text for history. Where a Rev 1.6 statement is superseded, a **Rev 1.7 status** line says so. Section 16 is the Rev 1.7 working baseline and governs where it differs from Sections 1–15.

---

## 1. Summary & Current Working Baseline (Rev 1.8)

The Sodium Chill Hull is superseded. The current working baseline (Section 16, which governs where it differs from Sections 1–15) runs open-circuit **liquid nitrogen (LN₂)**, boiling to gas and venting to atmosphere, through **bare close-packed straight unperforated `Ø10.0 × 0.7 mm` `316H` tubes** at `10.5 mm` pitch, in **4 axial zones of `9.1875 m`** (`DERIVED`: 36.75 m / 4), `1,346` tubes per zone, `5,384` tubes ship-wide (`DERIVED`). The corrugated windward sheet is removed (`3,830 kg`, `DERIVED`). The tubes are held by `2,366` shortened `31.2 mm` solid stepped CMC posts (`171.2 kg`, `DERIVED`) carrying segmented flat-top `316H` T-slot bar rings, over `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), held by robotic capacitor-discharge (CD) stud-welded pins with ceramic retaining caps (Rev 1.9, Section 10.1A).

Manifolds: a **6-barrel forward cold header** (`OD 30.5 mm`) and an **8-barrel floating aft hot collector** (`OD 145 mm`) with `5°` refractory-clad ramps, on twin axial Alloy 718 sliding tracks. Every 8th tube ties into its own collector barrel (Section 16.11.3). The Rev 1.7 `90°` bottom entry `PASS` is withdrawn. The locked Rev 1.8 entry is at `φ = 25°` forward of bottom dead centre with a `63°` (`63.4°`) `R = 25 mm` bend (Section 1A.2). The open-field tube crown is `30.5 mm`; under the collector the tubes step down `10.0 mm` to a `20.5 mm` crown (`DERIVED`). Exhaust leaves through **8 vent stations (4 port, 4 starboard), 8 round OD 145 mm tips each, 64 tips ship-wide** (`DERIVED`: 4 collectors × 2 shoulder ends = 8 stations; 8 × 8 = 64 tips). Storage: Split B1 LN₂ tanks at `10.0 bar` MEOP, locked Rev 1.8 baseline **`28.68 t` usable**, **`9,244.0 kg` dry**, **`38.882 t` wet** (`DERIVED`), with purely passive fixed-pressure chokes and `0` active throttling valves. The `Cv 80` primary + `Cv 8` trim valves remain the recorded zone-control hardware; they are not used to close the LN₂ load by throttling.

The leeward structure is removed, saving **5.0–5.9 t** (`DERIVED`); this saving rests on an `ASSUMED` **39.8%** leeward area share (16 Dec 2026 session record). Conventional thermal tiles stay on the rest of the hull; this concept replaces a share of the windward tiles only. On Ship 39 (Starship V3) the tiled nose cap wraps fully around the nosecone tip onto the leeward side (Section 16.12). The nose-cone share of the windward/leeward split is `UNKNOWN`.

**Baseline statements (Rev 1.8):**
- **Reentry angle of attack unchanged:** the cooling hardware does not change the reentry angle of attack. Vent thrust and tank offset are treated as trim loads the flaps absorb (`UNKNOWN` magnitude).
- **No composite pressure vessels:** no composite pressure vessel is used in this design.
- **PEZ dispenser stays aboard** on re-entry (confirmed 24 Dec 2026).
- **Docking:** the four Ship docking points are **female sockets** that mate with the Booster Station male tapered pins: forward pair `140° / 220°` (`z ≈ 34.5 m`), aft pair `156° / 204°` (`z ≈ 2.55 m`), stations `ASSUMED`.
- **Coolant:** LN₂ stands after the Flight 16 coolant closure (Section 16.13).

### 1.1 Design evolution history (Rev 1.6 and Rev 1.7 text, kept as history)

*History (Rev 1.6 wording):* The Sodium Chill Hull is superseded. The Rev 1.6 working baseline ran open-circuit **liquid nitrogen (LN₂)**, boiling to gas and venting directly to atmosphere, through **7 axial ~5.0 m seamless cooling-tube zones** down the Starship windward belly. The leeward structure is removed, saving **5.0–5.9 t** (`DERIVED`); this saving rests on an `ASSUMED` **39.8%** leeward area share (16 Dec 2026 session record). Conventional thermal tiles stay on the rest of the hull; this concept replaces a share of the windward tiles only. The nose cone is counted in the windward share (the area split is `ASSUMED`).

**Rev 1.7 status (25 Dec 2026, Ship 39 leeward photo):** The tile-boundary geometry at the nosecone is corrected to match Ship 39 (Starship V3) hardware in Section 16.12: the tiled nose cap wraps fully around the nosecone tip onto the leeward side. The Rev 1.6 sentence above is kept as history. The `ASSUMED` nose-cone windward area split and the `ASSUMED` 39.8% leeward area share are not recomputed in this edit.

**Entry case:** Return from low Earth orbit (LEO), inherited from the Sodium Chill Hull entry studies (bank warm-up start 121 °C, 134 °C worst-case LEO attitude, inherited study values; judged acceptable for the LN₂ baseline on 16 Dec 2026).

**Baseline changes carried from Rev 1.5 (20–21 Dec 2026):**
- **17 t committed LN₂ load removed (20 Dec 2026):** Total nitrogen load and cooling-bay height/volume were left open (`UNKNOWN`) pending the governing heat-flux case and flow window, following the rule *"make it work, then cut it back."* Rev 1.6 replaces this open load with a worst-case usable capacity of **27.32 t** (Section 8; Rev 1.6 history). Rev 1.8 locked usable capacity is **`28.68 t`**.
- **Hardware architecture updated (21 Dec 2026, working concept — not locked):** Full 36.75 m single-run pipes and hot mid-run dry slip-socket joints both **FAIL** (Section 4). The baseline moves to **7 axial ~5.0 m seamless tube zones** (zero mid-run joints), an **open-underside 180° corrugated windward sheet** (zero flat backing plate), **hull-side valley-welded 316H saddle straps**, and a **shortened stepped ceramic post (31.2 mm single-panel height, 0 mm proud)**.
- **Two-phase LN₂ boiling & flow-stability study (21 Dec 2026):** Gates G1–G6 (Section 5).

**Key changes incorporated in Rev 1.6 (21–24 Dec 2026):**
- **Ship-wide post tally & assembly labour (21 Dec 2026):** 2,366 posts (1,218 shared corner posts + 1,148 fixed centre posts) on an `ASSUMED` 41 × 28 grid of 1,148 panels, with fitting-labour estimates (Section 7).
- **Split-pin thermal note (22 Dec 2026):** The split pin's 900 °C rating (stated 22 Dec 2026, not modelled here) is conservative; the split pin is an **interim design open to revision by other engineers** (Section 7.3).
- **Orbital propellant price & refill cost (22 Dec 2026):** Delivered orbital propellant price and arriving-ship refill cost on the US$90.0M/launch basis (Section 11).
- **Brand-free 7-valve manifold baseline (24 Dec 2026):** Seven space-rated motor-operated modulating cryogenic control valves on a fabricated common manifold block (Section 9).
- **Worst-case 27.32 t usable LN₂ sizing & split packaging (24 Dec 2026; Rev 1.6 history):** Section 8 (`DERIVED` on the older `80.872 kg/s` flow). Rev 1.8 locked baseline is `28.68 t` usable (Section 1A.1).
- **425 °C hull-skin check & 10.5 mm microporous refractory board (1200 °C grade) working baseline (24 Dec 2026; Rev 1.9: same `10.5 mm` thickness, now specified as the rigid `100%` inorganic nano-microporous refractory board, `1200 °C` grade, Section 10.1A):** 31.2 mm oxide-CMC stepped post bolted straight to the hull, 10.5 mm board, no zirconia foot pad (Section 10.1; working baseline inputs).
- **30-second timing margin & shutoff-window recheck (24 Dec 2026):** Section 10.2.
- **Mars ISRU LN₂ cross-reference (24 Dec 2026):** Section 12.


---

## 1A. Rev 1.8 Locked Baseline and Current Figures (26 Dec 2026)

### 1A.1 LN₂ sizing: locked Option A (S1)

| Quantity | Value | Label |
|---|---|---|
| Rev 1.6 / Rev 1.7 sizing flow, Hot Table 1.33× | `80.872 kg/s` (7-zone study, all zones at peak together `ASSUMED`) | `DERIVED` on `494.9 m²` |
| Older tube area behind that flow | `7 × 707 × 20.0 mm × 5.0 m = 494.9 m²` | `DERIVED` |
| Rev 1.7 close-packed tube area | `1,346 × 10.5 mm × 36.75 m = 519.4 m²` | `DERIVED` |
| V4 windward barrel area | `519.7 m²` | `DERIVED` |
| Area ratio | `519.4 / 494.9 = 1.0495` | `DERIVED` |
| Rev 1.7 ship flow, Hot Table 1.33× (Section 16.7) | `84.89 kg/s`; `84.89 / 80.872 = 1.0497` | `DERIVED` |
| Cut-back window | `5.63 min` (4.27–9.90 min) | `DERIVED` (24 Dec timing study) |
| Flat-flow LN₂ at `80.872 kg/s` (Rev 1.7 history) | `80.872 × 5.63 × 60 = 27.32 t` | `DERIVED` |
| Flat-flow LN₂ at `84.89 kg/s` | `84.89 × 5.63 × 60 = 28.68 t` | `DERIVED` |
| Rev 1.7 usable LN₂ in the Split B1 tanks (history) | `27.32 t` + `0.820 t` heel (3%) | `DERIVED`; Rev 1.7 history |
| Locked Rev 1.8 usable LN₂ (Option A) | **`28.68 t`** + `0.860 t` heel (3%) | `DERIVED` |
| Locked Rev 1.8 Split B1 internal volume | `38.788 → 40.719 m³` (`+1.931 m³`) | `DERIVED` |
| Locked Rev 1.8 pocket cylinder length | `+239 mm` per tank (`+0.477 m` total) | `DERIVED` |
| Locked Rev 1.8 Split B1 dry mass | `8,869.6 → 9,244.0 kg` (`+374.4 kg`) | `DERIVED` |
| Locked Rev 1.8 Split B1 wet mass | `37.103 → 38.882 t` (`+1.779 t`) | `DERIVED` |
| Shortfall against Rev 1.7 usable capacity, flat flow | `28.68 − 27.32 = 1.36 t` | `DERIVED`; Rev 1.7 history |
| Throttled, ±30 s schedule, older flow | `24.79 t` | `DERIVED` on `494.9 m²` |
| Throttled, ±30 s schedule, scaled × `1.0497` | `26.02 t` | `DERIVED` by scaling (`ASSUMED` linear with flow) |
| Throttled, fully padded (+60 s), older flow | `27.12 t` | `DERIVED` on `494.9 m²` |
| Throttled, fully padded (+60 s), scaled × `1.0497` | `28.47 t`, `1.15 t` above the Rev 1.7 `27.32 t` capacity | `DERIVED` by scaling (`ASSUMED` linear with flow); Rev 1.7 history |
| Flat flow, fully padded, older flow | `31.81–41.52 t` | `FAIL` (Section 10.2) |
| Valve throttling to the heat curve | Not shown | `UNKNOWN` |

The 25 Dec 2026 Tile 21 trade record (Rev 1.7 history) kept `27.32 t` because it found the ship flow unchanged at `84.86–84.92 kg/s` (`DERIVED`). That flow is the Rev 1.7 flow, but the `27.32 t` sizing used `80.872 kg/s`. The two do not agree, so "no tank resize" is not supported.

**Rev 1.7 history:** the `27.32 t` usable load (`DERIVED` on `80.872 kg/s`) did not cover the flat-flow sizing basis at the Rev 1.7 flow. **Locked Rev 1.8 baseline:** Option A, `28.68 t` usable, closes that flat-flow load with purely passive chokes.

> **Locked Rev 1.8 baseline — S1 Option A (Craig Hoenderop, "fix all", 26 Dec 2026). Tsiolkovsky Python-verified Split B1 numbers, received 26 Dec 2026.**
>
> - **Option A — locked.** Upsize Split B1 (`10.0 bar` RT allowable) to **`28.68 t` usable**, closing the `84.89 kg/s × 5.63 min = 28.68 t` flat-flow load with purely passive fixed-pressure chokes and `0` active throttling valves. The toroidal ring is held fixed at `2,103.8 kg`. The extra volume is taken by lengthening the two `D = 2.27 m` ID pocket cylinders at `t_cyl = 11.856 mm`, with `+17.5%` fittings (`DERIVED`). Internal volume `38.788 → 40.719 m³` (`+1.931 m³`, `DERIVED`). Pocket cylinder length **`+239 mm` per pocket tank (`+0.477 m` total)** (`DERIVED`). Dry mass `8,869.6 → 9,244.0 kg` (**`+374.4 kg`**, internal-surface convention; `+376.4 kg` mid-wall; linear upper bound `+441.5 kg`) (`DERIVED`). Wet mass `37.103 → 38.882 t` (**`+1.779 t`** = `+1,360.0 kg` usable + `+40.8 kg` 3% heel + `+374.4 kg` dry + `+3.4 kg` MLI) (`DERIVED`). Axial fit of the lengthened pocket tanks is not rechecked here (`UNKNOWN`).
> - **Option B — discarded alternative, kept for traceability.** Keep `27.32 t` usable (`8,869.6 kg` dry / `37.103 t` wet) and add active feed-valve throttling. It would save `−374 kg` dry / `−1.779 t` wet and `0 mm` tank length, but the pass stays `UNKNOWN` until valve dynamics are closed. Not the Rev 1.8 baseline.
>
> Current tank figures in this paper use the locked Option A baseline: `28.68 t` usable, `9,244.0 kg` dry, `38.882 t` wet. The `27.32 t` figure is Rev 1.7 history.

### 1A.2 Tube-to-barrel tie-in and crown height (S3, S4)

Tsiolkovsky Python-verified geometry, received 26 Dec 2026. **S4 is locked** as the Rev 1.8 baseline (Craig Hoenderop, "fix all", 26 Dec 2026). **S3 is locked** as the Rev 1.8 baseline. The old `90°` bottom-dead-centre `PASS` stays withdrawn.

**S4 — crown stack height (locked Rev 1.8 baseline).** The open bare-tube field crown is **`30.5 mm`**:

| Layer | Extent | Label |
|---|---|---|
| Rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade) | `10.5 mm`, `z = 0–10.5 mm` | `DERIVED` |
| Segmented `316H` T-slot bar / 6-o'clock T-lug standoff | `10.0 mm`, `z = 10.5–20.5 mm` | `DERIVED` |
| Tube | `10.0 mm`, `z = 20.5–30.5 mm`; centreline `25.5 mm`; crown **`30.5 mm`** | `DERIVED` |

That is why both the flush 6-barrel cold header (`OD 30.5 mm`) and the `137.0 mm` collector protrusion (`167.5 − 30.5`) reference **`30.5 mm`** (`DERIVED`).

**Under the 8-barrel collector**, where the T-slot bars stop, the tubes jog down **`10.0 mm`** onto the bare `10.5 mm` board (`z = 10.5–20.5 mm`, `z_c = 15.5 mm`), clearing `Z_BOT = 22.5 mm` by `2.0 mm` (`DERIVED`). The `10.0 mm` step-down is the difference between the `30.5 mm` open-field crown and the `20.5 mm` crown under the collector. It is not a conflict between two crowns for the same station.

| Item | Value | Label / Status |
|---|---|---|
| Open-field stack | `10.5 + 10.0 + 10.0 = 30.5 mm` crown; tube centreline `25.5 mm` | `DERIVED` |
| Step-down under the collector | **`10.0 mm`**, tubes on the bare board, `z = 10.5–20.5 mm`, `z_c = 15.5 mm`, crown `20.5 mm` | `DERIVED` |
| Clearance under the barrel bottom | `22.5 − 20.5 = 2.0 mm` | `DERIVED` |
| Collector barrel bottom | `Z_BOT = 22.5 mm` | `DERIVED`, 3D CAD |
| Rise available at the stepped-down centreline, to the barrel bottom | `22.5 − 15.5 = 7.0 mm` | `DERIVED` |
| Bend angle reached in `7 mm` of rise, `R = 25 mm` | `cos θ = 1 − 7/25`, `θ = 43.9°` | `DERIVED` |
| `90°` upward stub bend into bottom dead centre (`R = 25 mm`) | Rev 1.7 marked `PASS`; **PASS withdrawn in Rev 1.8** and kept withdrawn | `FAIL` as drawn |
| Full `90°` bottom-dead-centre bend | Would force the barrels up **`+18.0 mm`**, to `Z_BOT = 40.5 mm`, protrusion `155.0 mm`, `+0.206 m` ramp run each | `DERIVED`; not proposed |

**S3 — tube-to-barrel entry (locked Rev 1.8 baseline).** Enter the lower-front quadrant of each `OD 145 mm` (`R_o = 72.5 mm`) barrel at **`φ = 25°`** forward of bottom dead centre (`z_surf = 29.3 mm`, `dz = 13.8 mm`) with a **`63°` (`63.4°`) `R = 25 mm` bend** (`DERIVED`). At `φ = 25°` the bend meets the curved barrel wall within `1.6°` of normal, which gives a round, non-ovalised collared TIG boss. **Zero barrel lift:** `Z_BOT` stays `22.5 mm`, the protrusion stays `137.0 mm`, and the ramp penalty is `0 kg` (`DERIVED`).

Dependent figures that use the locked `30.5 mm` open-field crown stay as printed: cold-header flushness (`Z = 0` to `30.5 mm`), and the `137.0 mm` collector protrusion (`167.5 − 30.5 = 137.0 mm`, `DERIVED`). The `20.5 mm` figure is the crown after the `10.0 mm` step-down under the collector, not a replacement for the open-field crown.

### 1A.3 Current Ship Station V3 figures (S39-aligned, chronological, earliest first)

Embedded in Rev 1.8. None is locked in Rev 1.8. All three carry "CONCEPT — not SpaceX hardware" and no personal name (viewed 26 Dec 2026). The updated leeward hero labels the docking hardware **female sockets** ("4 passive female sockets", "FORWARD FEMALE SOCKETS", "AFT FEMALE SOCKETS") (S10).

![Figure 1 — Ship Station: Starship V3 leeward (180°) hero, S39 nose cap and direct barrel vent tips (25 Dec 2026, 5:24 PM AEDT)](renders/01_ship_station_v3_leeward_hero_s39_2560x1440.png)

*Figure 1. Leeward hero, regenerated 25 Dec 2026, 5:24 PM AEDT with the S39 full-wrap nose cap and 8 shoulder stations, each with 8 direct perforated round OD 145 mm barrel tips (`DERIVED` count: 8 × 8 = 64 tips ship-wide). Not locked: the 2:05 PM AEDT lock referred to the earlier image at this file name (S9).*

![Figure 2 — Ship Station: Starship V3 windward orbital view, S39 nose cap (25 Dec 2026, 5:24 PM AEDT)](renders/02_ship_station_v3_windward_orbit_x_s39_2560x1440.png)

*Figure 2. Windward orbital view: 4 active-cooled belly zones, bare `316H` tubes and `5°` flush ramps; S39 nose cap.*

![Figure 3 — Ship Station: Starship V3 leeward orbital view, S39 nose cap (25 Dec 2026, 5:27 PM AEDT)](renders/03_ship_station_v3_leeward_orbit_x_s39_2560x1440.png)

*Figure 3. Leeward orbital view: shoulder exhaust and the S39 full-wrap nose cap. Its subtitle says "8 leeward shoulder end vents", meaning the 8 vent stations.*

---

## 2. Current Working Hardware Baseline (Not Locked)

**Rev 1.7 status:** Superseded by Section 16. The corrugated sheet, 20.0 mm pitch, 707 tubes per row (`DERIVED`), 7 axial ~5.0 m zones, hull-side saddle straps, D-pin/split-pin retention, `d = 1.036–1.362 mm` orifices, seven-valve manifold and open aft vent in this table are Rev 1.6 history.

*Rev 1.8: the Rev 1.6 Figure 1 caption (Rev 6 cutaway, 7 axial zones, stepped ceramic post) is removed because that render shows superseded geometry and was not embedded. The current figures are in Section 1A.3.*

| Component / Parameter | Working Baseline Specification | Label / Status |
|---|---|---|
| Starship hull OD / V4 windward cooled area | **9.0 m** OD (`PUBLISHED`); **519.7 m²** windward area (`DERIVED`: 265.2 m² F-a′ + 254.5 m² +18 m barrel); **14.137 m** 180° windward half-arc (`DERIVED`) | `PUBLISHED` / `DERIVED` |
| Axial zoning | **7 axial zones**, **~5.0 m** continuous seamless run per zone, **zero hot mid-run joints** | Working concept (not locked); history |
| Cooling tubes | **Ø10.0 × 0.7 mm** 316H stainless steel (**ID = 8.6 mm**, flow area **58.088 mm²** `DERIVED`), **20.0 mm** centre-to-centre pitch, **707** parallel tubes per zone row (`DERIVED`) | Working concept (not locked) |
| Corrugated windward sheet | **0.7 mm** 316H stainless corrugated sheet with **180° open flutes** arching over top halves of tubes — **open underside (zero flat backing plate)** | Working concept (not locked); history |
| Tube retention | Intermittent hull-side **316H saddle straps** spot-welded to flat valleys only (zero weld on 0.7 mm tube wall; allows axial sliding). Strap width/spacing and dry-contact heat transfer: **`UNKNOWN`** | Working concept / `UNKNOWN` |
| Shortened stepped ceramic post | **31.2 mm** single-panel height, **0 mm proud** on windward face: **Ø36 mm** lower base stepping to **Ø20 mm** upper neck at a **25.5 mm** flat shoulder directly supporting the corrugated sheet (history; working-concept dimensions). **Rev 1.6:** oxide-CMC post, bolted straight to the 3.97 mm 304L hull through a cut-out in the board (Section 10.1) | Working concept (not locked) |
| Hull-side insulation (Rev 1.6) | **10.5 mm microporous refractory board (1200 °C grade)** on the hull, post through a board cut-out; **no zirconia foot pad** (working baseline input, 24 Dec 2026). Supersedes the Rev 1.5 wording "15.0 mm clear air gap above **10.5 mm max** microporous refractory board (1200 °C grade)" | Working baseline (not locked) |
| Post clamp / pin | Rev 1.5: flush integral-head nail-style ceramic pin with a rigid metallic toothed star washer seated in the crevice. 21 Dec sketches: custom outside D-pin (Ø4.0 mm shank in Ø4.4 mm hole) with a drop-in ceramic cap plug, and inside-hull bolt. Split pin (22 Dec note): **interim design open to revision by other engineers**. Whether these pin descriptions refer to the same part: **`UNKNOWN`** from local records | Working concept / `UNKNOWN` |
| Cold bow inlet manifold & orifice | Compact cold bow inlet manifold feeding each tube via a precision cold inlet orifice (**d = 1.036–1.362 mm** `DERIVED`, **C_d = 0.62** `ASSUMED`). Manifold distribution losses, real C_d, and cryogenic joint retention/sealing: **`UNKNOWN`** | `DERIVED` / `ASSUMED` / `UNKNOWN` |
| Zone flow control (Rev 1.6) | **7 space-rated motor-operated modulating cryogenic control valves**, one per zone, on a fabricated common manifold block (Section 9) | Working baseline (not locked) |
| LN₂ storage | Rev 1.6 / Rev 1.7 history: **27.32 t** usable LN₂ (`DERIVED` on the `80.872 kg/s` flow). **Rev 1.8 locked baseline:** **`28.68 t` usable**, Split B1 dry **`9,244.0 kg`**, wet **`38.882 t`** (Option A, Section 1A.1); split layout: under-PEZ ring tank + two windward-pocket tanks (Section 8) | `DERIVED`; payload-bay clearances `UNKNOWN` |
| Aft exhaust | Open aft atmospheric vent (choked sonic exit, **M_exit = 1.0** during active flow). Mid-belly exhaust boundary-layer interaction and post-shutoff backflow: **`UNKNOWN`** | `DERIVED` / `UNKNOWN` |

---

## 3. Fluid, Thermal Loads & Open LN₂ Budget

- **Fluid:** LN₂, **0.969 MJ/kg** enthalpy rise from **77.4 K** to **800 K** (`DERIVED` from fluid-property library 8.0.0 / NIST reference equations for N₂).
- **Feed:** Pure ullage pressure-fed (**3–6 bar** assumed envelope, `ASSUMED`), no pumps, vented overboard.
- **Peak flow rate:** **57 kg/s** ship-wide with 1.33× margin (`DERIVED`, carried from Rev 1.1). *Rev 1.6 note:* the 24 Dec Valve Bank Study gives 7-zone totals of **30.649 / 40.765 / 60.794 / 80.872 kg/s** (Record 1.0× / 1.33×, Hot table 1.0× / 1.33×, all 7 zones at peak together `ASSUMED`); 57 kg/s matches none of these four and its derivation was not re-traced. *Rev 1.8:* **57 kg/s** is `UNKNOWN` (derivation not traced) and is not used for sizing. The Rev 1.7 ship flow is **63.81 / 84.89 kg/s** (Hot Table 1.0× / 1.33×, `DERIVED`, Section 16.7).
- **Committed LN₂ load:** Rev 1.5 left the total LN₂ load `UNKNOWN` after the 17 t load was removed on 20 Dec 2026. **Rev 1.6:** worst-case usable capacity **27.32 t** (`DERIVED`, Section 8; working figure, not locked). **Rev 1.8 locked baseline:** usable capacity **`28.68 t`**, Split B1 dry `9,244.0 kg`, wet `38.882 t` (Option A, Section 1A.1). The `27.32 t` figure is Rev 1.6 / Rev 1.7 history.
- **Cooling bay:** Permanent bay at the bottom of the +18 m V4 barrel extension remains the recorded provisional placement (`ASSUMED` placement). **Rev 1.6:** split packaging in the payload bay is the working layout under study (Section 8).

### 3.1 LN₂ Mass Requirement Across Flux Cases (DERIVED)

| Flux Case & Flow Window | Without Margin | With 1.33× Margin | Notes / Panel & Hull Peaks (`DERIVED`) |
|---|---|---|---|
| **Record flux** (2–5 min peak) | **4.4–8.5 t** | **5.9–11.3 t** | Panel **656–740 °C** (`PASS` vs 870 °C cap); hull **199–213 °C** polished / **230–252 °C** dull ε=0.5 (`ASSUMED`) (`PASS` vs 425 °C limit) |
| **Hot table flux** (5 min window) | **13.6–16.5 t** | **18.1–22.0 t** | Panel **865–940 °C** (**FAIL** in 5 of 6 cases from reheat); hull **269–299 °C** polished / **332–375 °C** dull ε=0.5 (`PASS`) `DERIVED` |
| **Hot table flux — extended reheat fix** (8.6–9.9 min) | **12–20 t** | **16–27 t** | Holds panel ≤ **870 °C** `DERIVED` |
| **Hot table flux — 20 Dec cut-back** (flow 4.27–9.90 min) | **18.56 t** | **24.68 t** | Highest panel peak **869.3 °C** (`PASS` vs 870 °C cap); highest hull peak **342.0 °C** (`PASS` vs 425 °C limit). *Rev 1.6:* the 869.3 °C panel peak came from holding the panel at the mean fluid temperature during flow; with the real hot-outlet tube wall the same window **FAILS** 870 °C at 1.33× (Section 10.2) `DERIVED` |
| **Hot table flux — 24 Dec ±30 s schedules** (Rev 1.6) | — | **24.79 t** throttled (1.33× ±30 s schedule); **27.12 t** throttled, fully padded | See Section 10.2 `DERIVED` |

*Working temperature note (20 Dec 2026):* **~869 °C** (`ASSUMED`, not locked) is used as the corrugated outside working temperature on hot table flux. An earlier sideways rise of **~32–63 °C** could put the corrugated plate between tubes at **~901–932 °C** (`DERIVED`, above the 870 °C cap); sheet-to-tube contact pressure and dry-contact ΔT remain **`UNKNOWN`**.

---

## 4. Open-Circuit N₂ Pipe Architecture Study (21 Dec 2026)

**Rev 1.7 status:** Pipe-G1 to Pipe-G4 results are kept as history. The 5.0 m / 7-zone layout is superseded by 4 zones of `9.1875 m` (`DERIVED`, Section 16.2). Pipe-G5/G6 open aft vent is superseded by the leeward shoulder exhaust: 8 vent stations (4 port, 4 starboard), 8 round OD 145 mm tips each, 64 tips ship-wide (Sections 16.7 and 16.11.5).

From `Ship_Station_Open_Circuit_N2_Pipe_Study_Rev1.0_21Dec2026.md` (1D compressible Fanno + Rayleigh gas march, 316H properties `PUBLISHED`, N₂ properties `PUBLISHED` via fluid-property library 8.0.0):

| Gate | Architecture Check | Verdict | Verified Result |
|---|---|---|---|
| **Pipe-G1** | Full bow-to-aft single run (**L = 36.75 m**) with ullage feed | **FAIL** | Choked aft exit (**P_exit = 2.99–7.89 bar** `DERIVED`) forces bow gas dryout pressure to **26.2–34.8 bar** (Record 1.0×–1.33×) and **51.6–68.5 bar** (Hot table 1.0×–1.33×) at T0_exit = 527 °C *before* boiling ΔP. Exceeds 3–6 bar ullage envelope. |
| **Pipe-G2** | Axially zoned seamless runs (**L = 5.0–10.0 m**, 4–7 zones) at T0_exit = 527 °C | **PASS** (gas ΔP) | Slashes bow dryout pressure ~6.2× to **1.69–2.23 bar** (5 m, Record) and **3.28–4.33 bar** (5 m, Hot table) (`DERIVED`). Total ship N₂ mass is unchanged. |
| **Pipe-G3** | Internal convective wall T vs 870 °C cap (5 m run, T0_exit = 527 °C) | **PASS** (internal) / **`UNKNOWN`** (contact) | **T_wall,avg = 529–619 °C**, **T_wall,180 = 544–724 °C** (`DERIVED`, `PASS`). Raising T0_exit to 700–800 °C **FAILS** 870 °C on 5 m runs (**902–926 °C**). Sheet-to-tube dry-contact ΔT is extra and **`UNKNOWN`**. |
| **Pipe-G4** | Dry non-welded swaged slip-socket joints at 825–869 °C | **FAIL** | Thin 0.7 mm 316H cup yields at **3.0–6.1 µm** radial interference at 820 °C (`DERIVED`). Just **32–64 °C** radial ΔT erases preload; a **0.05 mm** gap leaks **4.1–13.5%**/joint (`DERIVED`), fatal across 40 series joints. Eliminated by 5.0 m seamless zones. |
| **Pipe-G5** | Open aft vent — hot-gas ingestion during active flow | **PASS** | Choked sonic exhaust (**M_exit = 1.0**, **P_exit = 0.407–1.074 bar** for 5 m runs `DERIVED` vs **1.0 kPa** `ASSUMED` reentry ambient) prevents external hot-gas entry while N₂ flows. |
| **Pipe-G6** | Open aft vent — post-shutoff backflow during descent | **`UNKNOWN`** | Descent to sea level (**101.325 kPa**) + cooldown draws ambient air into ~100% of pipe volume (**1.51 m³** / **1.78 kg** ship-wide `DERIVED`). Aft-base gas temperature & pressure at shutoff are **`UNKNOWN`**. |

*Vent thrust (from Rev 1.4, `DERIVED`):* Choked exit velocity **456–526 m/s** (600–800 K gas), producing **26–30 kN** peak and **13–19 kN** average thrust. Cold-gas vacuum manoeuvring velocity and trim requirements are **`UNKNOWN`**.

---

## 5. 5.0 m Two-Phase LN₂ Boiling & Flow-Stability Study (21 Dec 2026)

**Rev 1.7 status:** Kept as history for the 5.0 m / 707-tube layout. Rev 1.7 uses the 4-zone `9.1875 m` close-packed recalculation: required ullage `5.952–6.013 / 7.799–7.893 bar` against the `10.0 bar` cap, welded cold inlet chokes `1.163–1.272 mm` (`DERIVED`, Section 16.2).

From `Ship_Station_5m_TwoPhase_Boiling_Stability_Study_Rev1.0_21Dec2026.md` (707 parallel Ø10.0 × 0.7 mm tubes per 5.0 m zone, T_in = 77.3 K `ASSUMED`, T0_exit = 527 °C, P_amb = 1.0 kPa `ASSUMED`, roughness 0.015 mm, three two-phase models: HEM, Friedel 1979, Lockhart-Martinelli 1949 / Chisholm 1967 `PUBLISHED`):

### 5.1 Gate Summary (G1–G6)

| Gate | Requirement | Verdict | Verified Result |
|---|---|---|---|
| **G1** | Total single-tube bow pressure P_bow,total vs 6 bar ullage ceiling (`ASSUMED`) | **PASS** (all 4 cases) | **1.725–1.730 bar** (Record 1.0×), **2.270–2.279 bar** (Record 1.33×), **3.346–3.362 bar** (Hot table 1.0×), **4.422–4.446 bar** (Hot table 1.33×) (`DERIVED`). Two-phase boiling adds only **0.026–0.095 bar** (`DERIVED`). |
| **G2** | Bare-tube static Ledinegg slope dP_bow/dṁ over 0.40×–2.20× nominal | **PASS** | Positive at every sweep point in all 4 cases & 3 models (`DERIVED`): **+0.098 to +0.109 bar/(g/s)** at nominal; min **+0.039 to +0.055 bar/(g/s)** at 2.20×. No negative-slope region. Dynamic density-wave instability: **`UNKNOWN`**. |
| **G3** | Bare parallel-tube ±20% heat-flux maldistribution within ±10% flow | **FAIL** | Worst deviation **47.7–66.2%** (`DERIVED`): cold neighbour (0.8× q) takes **1.48–1.66×** nominal flow while hot neighbour (1.2× q) is starved to **0.76–0.79×**. |
| **G4** | Parallel-tube ±20% maldistribution **with cold inlet orifice** (C_d = 0.62 `ASSUMED`) | **PASS** | Worst deviation cut to **9.95%** (`DERIVED`, inside ±10%) with **d = 1.036–1.362 mm** and **ΔP_orifice = 0.853–2.111 bar** (`DERIVED`). |
| **G5** | Required ullage pressure P_ullage = P_bow,total + ΔP_orifice vs 6 bar ceiling | **PASS** (3 cases) / **FAIL** (Hot table 1.33×) | Record 1.0×: **2.583–2.595 bar** (`PASS`); Record 1.33×: **3.375–3.395 bar** (`PASS`); Hot table 1.0×: **4.929–4.966 bar** (`PASS`); **Hot table 1.33×: 6.475–6.533 bar (FAIL by 0.475–0.533 bar)** (`DERIVED`). Still open in Rev 1.6. |
| **G6** | Boiling-zone CHF vs Zuber/Kutateladze pool CHF (`PUBLISHED`) | **PASS** (pool CHF) / **`UNKNOWN`** (annular dryout) | Max 180° heated-half ratio = **0.951** (Hot table 1.33×: 234.4 vs 246.4 kW/m² `DERIVED`). Forced-flow annular-film dryout CHF in an 8.6 mm tube is **`UNKNOWN`**. |

### 5.2 Nominal Single-Tube Pressure Drop & Length Split (T0_exit = 527 °C, DERIVED)

| Flux Case (kW/m²) | ṁ / tube (g/s) | Subcooled / Boiling / Gas (m) | P_exit (bar) | P_dryout (bar) | 2-Phase ΔP HEM / Friedel / LM (bar) | P_bow,total HEM / Friedel / LM (bar) |
|---|---|---|---|---|---|---|
| Record 1.0× (60.0) | 6.193 | 0.052 / 0.993 / 3.955 | 0.407 | 1.699 | 0.026 / 0.031 / 0.031 | 1.725 / 1.730 / 1.730 |
| Record 1.33× (79.8) | 8.237 | 0.081 / 0.973 / 3.946 | 0.541 | 2.235 | 0.035 / 0.042 / 0.043 | 2.270 / 2.277 / 2.279 |
| Hot table 1.0× (119.0) | 12.284 | 0.127 / 0.939 / 3.934 | 0.807 | 3.293 | 0.053 / 0.062 / 0.069 | 3.346 / 3.355 / 3.362 |
| Hot table 1.33× (158.3) | 16.341 | 0.164 / 0.909 / 3.927 | 1.074 | 4.350 | 0.071 / 0.081 / 0.095 | 4.422 / 4.432 / 4.446 |

### 5.3 Cold Inlet Orifice Sizing, Ullage Pressure & Boiling-Zone CHF (DERIVED; C_d = 0.62 ASSUMED)

| Flux Case | Bare Swing (HEM–LM) | Orifice ΔP (bar) | d_orifice (mm) | P_ullage (bar) | G5 vs 6 bar | 180° q″ / Pool CHF `DERIVED` |
|---|---|---|---|---|---|---|
| Record 1.0× | 58.6–66.2% | 0.853–0.870 | 1.036–1.041 | 2.583–2.595 | **PASS** | 88.8 / 191.6 kW/m² (**0.464**) `DERIVED` |
| Record 1.33× | 54.6–62.3% | 1.096–1.124 | 1.121–1.128 | 3.375–3.395 | **PASS** | 118.1 / 208.0 kW/m² (**0.568**) `DERIVED` |
| Hot table 1.0× | 50.2–58.6% | 1.566–1.620 | 1.249–1.260 | 4.929–4.966 | **PASS** | 176.2 / 231.0 kW/m² (**0.763**) `DERIVED` |
| Hot table 1.33× | 47.7–56.6% | 2.029–2.111 | 1.348–1.362 | **6.475–6.533** | **FAIL** | 234.4 / 246.4 kW/m² (**0.951**) `DERIVED` |

---

## 6. Thermal Expansion & Mechanical Open Items (21 Dec 2026)

From `Ship_Station_Thermal_Expansion_Check_Rev1.0_21Dec2026.md` (0.9 m × 0.5 m panel, 316H / 304L / oxide-CMC CTEs `PUBLISHED`):
- **Corner-tab diagonal thermal travel:** At 869 °C panel / −183 °C LOX hull, corner travel reaches **9.76 mm** (`DERIVED`). A Ø24 mm round hole on a Ø20 mm neck (2.00 mm/side play) **FAILS**; a diagonal slot 33.76 mm long carries the travel but extends **26.65–31.53 mm** from neck centre when hot, **FAILING** the Ø36 mm shoulder edge (18.0 mm radius). Corner-tab / shoulder geometry remains open.
- **Custom D-pin clearance:** Ø4.0 mm D-pin in a Ø4.4 mm oxide-CMC hole keeps **0.34 mm** diametral clearance in the worst checked case (`PASS`); cap plug Ø14.0 mm in Ø14.6 mm bore keeps **0.56 mm** (`PASS`).
- **Sheet-to-tube differential expansion:** **5.56 mm** per 0.9 m panel at 300 °C ΔT (`DERIVED`), motivating sliding retention via valley-welded saddle straps.
- **Set-asides retained:** band-only high-temperature coating on pipes set aside (−3–4 °C, `DERIVED`); atmospheric-change timing accuracy (<30 s) label `UNKNOWN` in Rev 1.5 — the ±30 s timing margin was rechecked on 24 Dec 2026 (Section 10.2).

---

## 7. Ship-Wide Post Tally, Pins & Assembly Labour (21–22 Dec 2026) — New in Rev 1.6

**Rev 1.7 status:** The `2,366` post count is kept. The posts are now `31.2 mm` solid stepped CMC posts (`171.2 kg`, `DERIVED`) carrying the segmented flat-top `316H` T-slot bar rings (Section 16.3). Corrugated-panel, corner-tab and D-pin items are Rev 1.6 history.

Sources: Corrugated Sectional Panel ("Tile") schematic Rev 1.0 tables and Overlapped Shared-Corner Posts sketches (21 Dec 2026); 22 Dec 2026 split-pin design note (voice-call record).

### 7.1 Post, Pin & Bolt Tally

| Item | Value | Label |
|---|---|---|
| Panel size | 0.9 m axial × 0.5 m circumferential = 0.45 m² (`DERIVED`) | Working baseline (not locked) |
| Illustrative grid | 14.14 m arc ÷ 0.5 m = 28.3 → **K = 28** across; 36.75 m ÷ 0.9 m = 40.8 → **M = 41** along; nose taper, edge panels and gaps not modelled | `ASSUMED` layout |
| Panels | **M × K = 41 × 28 = 1,148** (516.6 m²) | `DERIVED` from `ASSUMED` grid |
| Shared corner posts | (M+1)(K+1) = 42 × 29 = **1,218**; each shared by 4 panels | `DERIVED` |
| Fixed centre posts | **1,148**; each belongs to 1 panel | `DERIVED` |
| **Total posts** | **1,218 + 1,148 = 2,366** (sketches give **2,366–2,390**) | `DERIVED` |
| Posts if centre post dropped | 1,218 (centre post is current baseline) | `DERIVED` |
| Unshared comparison | 5 × 1,148 = 5,740 post positions by panel count; ~**5,775** unshared on the sketch basis | `DERIVED` |
| Outside D-pins | 1 per post `ASSUMED` → **2,366** (centre-post retention not drawn separately: `UNKNOWN`) | `ASSUMED` / `DERIVED` |
| Inside-hull bolts | 1 per post `ASSUMED` → **2,366** | `ASSUMED` / `DERIVED` |
| Post mass, earlier 110.7 mm post | Ø20 OD × 2.7 mm wall oxide-CMC (OD `ASSUMED`), **43.86 g/post** → **103.8–104.8 kg** ship-wide over 2,366–2,390 posts | `DERIVED` |
| Saving vs unshared | ~**3,400** posts and ~**149 kg** vs ~5,775 unshared posts at 110.7 mm | `DERIVED` |
| Post mass, shortened **31.2 mm** post (current baseline) | Ship-wide mass **`171.2 kg`** (Section 16.3) | `DERIVED` |

### 7.2 Overlapped Corner Stack & Edge Distance

- **Corner stack:** 4 overlapping **0.7 mm** 316H hull-side corner tabs = **2.8 mm** metal stack (`DERIVED`). Sliding clearance and anti-galling spacer/coating: **`UNKNOWN`**.
- **Edge distance:** pin centre 17.5 mm below crown = **2.19 d**, against the record oxide-CMC rule of **3.5 d = 28.0 mm** (a Ø5 pin gives 3.5 d = 17.5 mm). oxide-CMC tear-out at 2.19 d: **`UNKNOWN`**.
- **Inside-hull metal bolt in oxide-CMC base:** metal expands ~2–3× more than oxide-CMC; bore clearance, bolt Ø, thread, torque and hull-penetration sealing: **`UNKNOWN`**.

### 7.3 Split-Pin Thermal Note (22 Dec 2026)

- **Design note:** The split pin's **900 °C** rating is **conservative**, because the chilled plate below it and the ceramic plug above it keep the pin well below 900 °C. The plug gives a small extra layer of protection above the pin. Pin temperature in service: not computed, **`UNKNOWN`**.
- **Status:** The split pin is an **interim design open to revision by other engineers** (stated on 22 Dec 2026).
- **Naming:** Local records do not state whether the "split pin" is the same part as the Rev 1.5 flush integral-head ceramic pin or the 21 Dec custom outside D-pin. This note is recorded under the name used on 22 Dec and is **not** assumed to describe either of those parts.

### 7.4 Human Assembly Labour Estimate (people, not robots)

Basis: 1,148-panel illustrative grid; 2,366 posts with centre posts. Crew = 2 people. All cycle times `ASSUMED`; no measured installation time exists.

| Step | Cycle time | With centre posts: person-hours | Elapsed, 1 crew | Elapsed, 4 crews |
|---|---|---|---|---|
| **Step A — post bolting from inside the hull** (inside worker screws the bolt through the hull wall into the post base; outside worker holds and aligns the post) | 3–6 min/post `ASSUMED` | **236.6–473.2** | 118.3–236.6 h | 29.6–59.2 h |
| **Step B — outside tile seating and clipping** (posts and microporous refractory board in place: tiles seat on stepped shoulders, drop-in plug, outside D-pin) | 2–5 min/panel `ASSUMED` | **76.5–191.3** | 38.3–95.7 h | 9.6–23.9 h |
| **Total A + B** (sequential) | — | **313.1–664.5** | 156.6–332.3 h | 39.1–83.1 h |

Corner posts only (1,218 posts), for reference: Step A 121.8–243.6 person-hours; A + B 198.3–434.9 person-hours. **Not included (`UNKNOWN`):** tank-interior access, staging and safety for the inside worker; microporous refractory board placement; cooling-tube header/manifold plumbing or welding; QA inspection; real shop or pad times. Elapsed hours are working hours, not calendar days; shifts per day `UNKNOWN`.

---

## 8. Worst-Case LN₂ Full-Dump Sizing & Split Tank Packaging (24 Dec 2026) — New in Rev 1.6

**Rev 1.7 status (history):** `27.32 t` usable LN₂ kept (`DERIVED` on `80.872 kg/s`). Rev 1.8 locked baseline is `28.68 t` usable (Section 1A.1). Tanks are the Split B1 layout sized at `10.0 bar` MEOP (Section 16.1).

**Rev 1.8 status:** locked Option A. Usable capacity **`28.68 t`**, which equals `84.89 kg/s × 5.63 min` (`DERIVED`). Split B1 dry mass `9,244.0 kg`, wet mass `38.882 t`. The Rev 1.7 `27.32 t` figure is history. See Section 1A.1.

From `Ship_Station_LN2_Tank_Sizing_FullDump_Rev1.0_24Dec2026.md` (incl. Addenda A and B).

- **Rev 1.6 / Rev 1.7 history — recommended usable LN₂ capacity: 27.32 t** (`DERIVED`), equal to the flat 7-zone peak flow of 80.872 kg/s held for the 5.63 min cut-back window at 1.33×. **Rev 1.8 locked baseline: `28.68 t` usable** (Option A). *Rev 1.8:* that flow is on the `494.9 m²` 7-zone area; the Rev 1.7 tubes cover `519.4 m²` and flow `84.89 kg/s`, giving `28.68 t` (`DERIVED`). It covers the 26.80 t hot-table 1.33× uncut curve case.
- **Internal tank volume: 38.79 m³** (`DERIVED`), with a **3%** residual heel and **10%** ullage (both `ASSUMED`), LN₂ density **806.08 kg/m³** saturated at 1 atm (`PUBLISHED`, fluid-property library 8.0.0).
- **Single 4.5 m ID reference tank:** L ≈ 3.19 m, dry ≈ 7.45 t, MLI ≈ 43 kg, wet ≈ 35.63 t (`DERIVED`).
- **PEZ dispenser:** stays aboard on re-entry (confirmed 24 Dec 2026).
- **Two 2.27 m ID × ~5.2 m windward-pocket tanks alone:** radial fit holds (OD ≈ 2.334 m in a 2.65 m deep pocket); axial fit **`UNKNOWN`** (depends on obstructions) — the flown payload-bay barrel is **5.49 m**, leaving 0.29 m before `UNKNOWN` obstructions.

**Split layout (working layout, `UNKNOWN` until payload-bay clearances are checked):**

| Part | Size | Usable LN₂ | Notes |
|---|---|---:|---|
| Under-PEZ ring tank around the convex forward CH₄ dome | Ring tank OD 0.8 m, dome k 0.5 | **7.31 t** (`DERIVED`) | Stays below the dome crown |
| Two windward-pocket tanks | Rev 1.7 history: **3.89 m** long × **2.27 m** ID each (`DERIVED`). **Rev 1.8 locked Option A:** `+239 mm` per pocket tank, so `3.89 + 0.239 = 4.129 m` (`DERIVED`) | Balance | Rev 1.7 spare **1.60 m**. After `+239 mm`: `1.60 − 0.239 = 1.361 m` (`DERIVED`). Axial fit remains `UNKNOWN` (obstructions) |

With a deeper dome (k 0.75), a 14.00 t ring tank shortens the pocket tanks to ~2.72 m (2.77 m spare). The split layout removes the 0.29 m axial squeeze **if** the under-PEZ valley is clear. It is **`UNKNOWN`**, depending on forward-dome depth (not publicly stated), PEZ base frame and structure, header-tube cut-outs/reroute across the valley, and the cryocooler bay station (location `UNKNOWN`). Thermal isolation from the ~111.7 K methane dome, dome-weld loads, and installation access: **`UNKNOWN`**. Wet mass aboard for the Rev 1.7 `27.32 t` usable load: **33.08–35.63 t** depending on layout (`DERIVED`, Rev 1.7 history). **Rev 1.8 locked Split B1 wet mass: `38.882 t`** (`DERIVED`).

---

## 9. Seven-Valve LN₂ Manifold Baseline (24 Dec 2026) — New in Rev 1.6

**Rev 1.7 status:** Superseded by the `Cv 80` primary + `Cv 8` trim valve control with `2.0 bar` flashing floor, one set per zone on the 4-zone layout (Section 16.1; `2.0 bar` floor is a working baseline input).

Functional specification only; no supplier is named. Working baseline, not locked.

| Item | Specification | Label / Status |
|---|---|---|
| Architecture | **Seven** valves, one per axial ~5.0 m zone, mounted on a **fabricated common manifold block** | Working baseline (history; superseded by `Cv 80` + `Cv 8`) |
| Valve type | **Space-rated motor-operated modulating cryogenic control valve** | Working baseline |
| Flow control | **0–100% closed-loop proportional flow** per zone, so flow can follow the heat curve (required for the Rev 1.6 `27.32 t` budget at 1.33×, Section 10.2; `27.32 t` `DERIVED` on the older flow; Rev 1.6 history) | Working baseline |
| Fail-safe | **Mechanical fail-safe without backup power** | Working baseline |
| Actuation | Electric motor; **no high-pressure pneumatic actuation gas** | Working baseline |
| Temperature rating | Rated down to ~**−452 °F / −269 °C** (covers LN₂ at 77 K; specification input) | Working baseline |
| Sizing | **Custom-sized to order**; unit Cv, mass and power: **`UNKNOWN`** | `UNKNOWN` |
| Fallback | **Seven space-rated binary on/off cryogenic ball valves** plus an **upstream variable pressure regulator**. The regulator can throttle all open zones together by shifting manifold pressure, but cannot give two open zones different throttle levels at once | Fallback |

The passive cold inlet orifices still set and balance tube flow inside each zone (G4, Section 5); the zone valves meter zone flow over time. Allowable valve pressure drop and whether all 7 zones peak together: **`UNKNOWN`**. Any valve drop adds to the required supply pressure, and Hot table 1.33× already exceeds the 6 bar envelope with no valve (G5 `FAIL`).

---

## 10. Hull-Skin 425 °C Check & 30-Second Timing Margin (24 Dec 2026) — New in Rev 1.6

### 10.1 Hull-Skin Temperature vs 425 °C Design Gate & 10.5 mm Board Baseline

**Rev 1.7 status:** `10.5 mm` microporous refractory board (1200 °C grade) kept (working baseline input, not a derived result). **Rev 1.9 status:** thickness stays `10.5 mm`; the board is specified as the rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), retained by CD stud-welded pins with ceramic caps (Section 10.1A). The Rev 1.7 / Rev 1.8 results in this section were computed on the earlier microporous-board property set (`k = 0.044 W/m·K` at `800 °C`, `400 kg/m³`, `1,050 J/kg·K`).

From `Ship_Station_LN2_Hull_Skin_425C_Check_Rev1.0_24Dec2026.md`. Governing basis: dry adiabatic 3.97 mm 304L hull, oxidized panel back ε 0.85, hull ε 0.30; hot-table flux. These are inputs of that check, not results derived in this section.

| Architecture (31.2 mm stepped post) | vs 425 °C design gate | vs 480 °C hard gate | Basis (`DERIVED`) |
|---|---|---|---|
| **Bare gap, no board** | **FAIL** | **FAIL** | **565–847 °C** across the bare-gap cases `DERIVED` |
| 10 mm board | **FAIL** if a zone gets no LN₂ at 1.33×; otherwise `UNKNOWN` | **PASS** | Post foot **431.8 °C** if a zone gets no LN₂ at 1.33× (6.8 K over 425) |
| **10.5 mm board (Rev 1.8: microporous refractory board, 1200 °C grade; Rev 1.9: rigid 100% inorganic nano-microporous refractory board, 1200 °C grade), post bolted straight to hull, no zirconia foot pad** | **PASS** | **PASS** | Fully uncooled 1.33× zone post foot **423.3 °C** (425 °C check) / **423.4 °C** (timing recheck), 1.6–1.7 K under 425 °C `DERIVED` |

- **Working baseline (24 Dec 2026):** **10.5 mm microporous refractory board (1200 °C grade)** under the **31.2 mm oxide-CMC stepped post bolted straight to the 3.97 mm 304L hull**, with **no zirconia foot pad**. The post passes through a cut-out in the board onto the hull; it is not mounted on top of the board, because the board cannot take clamping or aero loads. The `10.5 mm` board and `31.2 mm` post are working-baseline inputs, not derived results.
- **Rev 1.9 status:** the `10.5 mm` thickness and the post-through-cut-out arrangement above are the 24 Dec 2026 record. In Rev 1.9 the board is the rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), and board retention by robotic CD stud-welded pins with ceramic caps is added (Section 10.1A). Not locked.
- The post foot under the board cut-out is the hot spot, not the acreage (acreage max 238.4 °C in the timing recheck, `DERIVED`).
- For reference, a 10 mm zirconia (8YSZ) pad + 2 mm doubler under the post lowers the post-foot peak by 72–87 K (`DERIVED`); it is not part of the working baseline.
- **Through-bolt thermal-short caution:** a metal bolt running from the hot panel side to the hull is a thermal short, conducting heat about 8–10× faster than zirconia (stated 24 Dec 2026; not modelled in the 425 °C check). Inside-hull bolts must stay on the cold side or be thermally isolated (e.g. ceramic sleeve and washer). Bolt heat leak at the 31.2 mm post: **`UNKNOWN`**.
- Board cut-out size at the Ø36 base, and real emissivities of the tube underside and hull: **`UNKNOWN`**.

### 10.1A Rev 1.9: rigid 100% inorganic nano-microporous board and CD-pin retention (not locked)

**Material (generic description and datasheet values only).** `10.5 mm` rigid `100%` inorganic nano-microporous refractory board, `1200 °C` classification grade, zero organic binder.

| Property | Datasheet / derived value | Label |
|---|---|---|
| Thickness | `10.5 mm` (unchanged from Rev 1.8) | Rev 1.9 baseline |
| Binder | `100%` inorganic, zero organic binder | `PUBLISHED` (datasheet) |
| Density | `350–500 kg/m³`; nominal `400 kg/m³` used for mass, matching Rev 1.8 | `PUBLISHED` range; nominal as Rev 1.8 |
| Areal mass at `10.5 mm` | `3.675 kg/m²` (`350 kg/m³`) / **`4.20 kg/m²`** (`400 kg/m³`) / `5.25 kg/m²` (`500 kg/m³`) | `DERIVED` |
| Specific heat | `1.07 kJ/kg·K` at `800 °C` | `PUBLISHED` (datasheet) |
| Rupture strength | `≥0.50 MPa` (`500 kPa`) — rigid, does not squash like soft felt | `PUBLISHED` (datasheet, flexural modulus of rupture) |
| Thermal conductivity `k` | `0.025 W/m·K` @ `200 °C`; `0.031` @ `400 °C`; `0.037` @ `600 °C`; `0.042` @ `800 °C` | `PUBLISHED` (datasheet) |
| Through-thickness resistance at `800 °C` | `R = 0.0105 / 0.042 = 0.250 m²·K/W`, against `0.0105 / 0.044 = 0.239 m²·K/W` for the Rev 1.8 model | `DERIVED` |
| Permanent linear shrinkage (24 h) | `≤0.1%` @ `800 °C` and `1,000 °C`; `≤0.8%` @ `1,100 °C` | `PUBLISHED` (datasheet) |
| Facing | High-silica / quartz woven cloth facing specified; **not** E-glass, which softens at `700–840 °C` | Specification note |
| Moisture | Hydrophobic grade or inorganic moisture barrier specified against rain and cryogenic frost | Specification note; coupon check open |

**Board mass (Python-checked).** Board area basis: `516.6 m²` (the `1,148 × 0.45 m²` panel area used for the board mass in the Tile 21 full mass roll-up; Rev 1.8 lists this panel area). Rev 1.8 also states the `519.7 m²` V4 windward area; both are shown. Rev 1.8 does not print a board mass itself; the recorded board mass is `2,159.6 kg` net of `2,366` Ø36 mm post cut-outs (`2,169.7 kg` gross) on `516.6 m²`.

| Case | Areal mass | `516.6 m²` gross / net of cut-outs | `519.7 m²` gross / net of cut-outs | Delta vs Rev 1.8 nominal (net, `516.6 m²`) |
|---|---|---|---|---|
| Rev 1.8 `10.5 mm` board, `400 kg/m³` | `4.20 kg/m²` | `2,169.7` / `2,159.6 kg` | `2,182.7` / `2,172.6 kg` | — |
| Rev 1.9, `350 kg/m³` | `3.675 kg/m²` | `1,898.5` / `1,889.7 kg` | `1,909.9` / `1,901.0 kg` | `−270.0 kg` |
| **Rev 1.9, nominal `400 kg/m³`** | **`4.20 kg/m²`** | **`2,169.7` / `2,159.6 kg`** | **`2,182.7` / `2,172.6 kg`** | **`0.0 kg`** |
| Rev 1.9, `500 kg/m³` | `5.25 kg/m²` | `2,712.2` / `2,699.5 kg` | `2,728.4` / `2,715.8 kg` | `+539.9 kg` |

The arithmetic midpoint of `350–500 kg/m³` is `425 kg/m³` (`4.463 kg/m²`, `2,305.3 kg` gross on `516.6 m²`, `+135.6 kg` gross). `400 kg/m³` is kept as the nominal because it is the Rev 1.8 value, not because it is the midpoint of the range.

**Total dry mass and system mass.** Rev 1.8 states one known dry figure: `20,879.6 kg` (`20.88 t`) for the 4-zone close-packed baseline before retention rails and brackets, wet `49.02 t` (`DERIVED`), on the Rev 1.7 Split B1 tank dry mass `8,869.6 kg`. With the locked Rev 1.8 tank dry-mass increase `+374.4 kg`, that known dry figure is `21,254.0 kg` (`DERIVED`). At the nominal `400 kg/m³` the board change is `0.0 kg`, so both stay unchanged. Across the density range the known dry figure moves to `20,609.6–21,419.5 kg` before the tank increase, and `20,984.0–21,793.9 kg` after it (`DERIVED`). CD pins and ceramic caps are not included (`UNKNOWN`). The aero manifold / ramp package net `+2,789.5 kg` is unchanged.

**Acreage thermal screening (1-D transient, Python).** The Rev 1.8 timing-recheck acreage model was re-run unchanged except for board conductivity (datasheet table above), specific heat (`1,070 J/kg·K`) and density. Same governing case as the Rev 1.8 `238.4 °C` acreage figure (1.33×, hot-outlet windward 180° wall, record window 4.27–9.90 min).

| Board | Governing acreage peak | Maximum acreage over all timing cases (1.33× fully uncooled) |
|---|---|---|
| Rev 1.8 `10.5 mm` model (reproduced) | `238.4 °C` | `255.7 °C` |
| Rev 1.9 `10.5 mm` nano-microporous, `350 kg/m³` | `232.8 °C` | `249.3 °C` |
| **Rev 1.9 `10.5 mm` nano-microporous, `400 kg/m³`** | **`231.2 °C`** | **`247.5 °C`** |
| Rev 1.9 `10.5 mm` nano-microporous, `500 kg/m³` | `228.2 °C` | `244.0 °C` |

All acreage values are `DERIVED` and well under the `425 °C` design gate. At the nominal `400 kg/m³`, the Rev 1.9 governing acreage peak `231.2 °C` is `7.2 °C` cooler than the Rev 1.8 `238.4 °C` (`238.4 − 231.2 = 7.2`, `DERIVED`).

**Dropped candidate, for the record: `25 mm` rigid silica-alumina-zirconia ceramic-fibre board** (`300 kg/m³`; `k = 0.15 W/m·K` @ `800 °C`, `0.20` @ `1,000 °C`, `0.27` @ `1,200 °C`; loss on ignition `<7.0%`, organic binder present). The same 1-D acreage model, with `k` held at `0.15` below `800 °C` (`ASSUMED`, datasheet gives no lower value) and `cp = 1,050 J/kg·K` (`ASSUMED`), gives governing acreage peaks of `296.6 °C` at `25 mm`, `270.7 °C` at `30 mm` and `235.1 °C` at `40 mm` (`DERIVED`). An earlier 26 Dec 2026 screening quoted `~235 °C` at `25 mm` and `~176 °C` at `30 mm`; those two figures are **not reproduced** by this re-run. `25 mm` also exceeds the `~20.5 mm` height from the hull to the tube underside in the locked crown stack. Not the Rev 1.9 baseline.

**Retention of the rigid board on the `3.97 mm` `304L` hull (Rev 1.9).** Robotic capacitor-discharge (CD) stud-welded pins on the hull, reusing the same pin-welding principle SpaceX uses for the Starship hex tiles, each `Ø3.5–4.0 mm` `316L` pin (`ASSUMED` screening basis; exact SpaceX tile-pin alloy and diameter `UNKNOWN`) topped with a wide `Ø20–25 mm` low-conductivity ceramic retaining washer cap (zirconia `~2 W/m·K` or mullite `~3–4 W/m·K`, not dense alumina) that holds the rigid board without crushing it. Rev 1.9 rules:
1. Total pin + cap height `≤15–16 mm`, so the capped pin clears the nitrogen tubes across the `~20.5 mm` height to the tube underside, with zero tube contact. (`10.5 mm` board + `4–5 mm` cap = `14.5–15.5 mm`, `DERIVED`.)
2. Metal stud recessed `≥3–4 mm` below the hot face under the ceramic cap. Allen's steady-state screening gives a local weld-foot peak of `301–370 °C` against the `425 °C` gate (`55–124 K` margin), and about `6–7×` bearing margin at `5g` (Python check: `7.0×` at `400 kg/m³`, `5.6×` at `500 kg/m³`, using the `0.50 MPa` flexural rupture strength as a bearing proxy). Not re-modelled in Rev 1.9.
3. Keep CD pins `≥50–75 mm` clear of all `2,366` CMC pipe-post feet, and allow radial thermal-expansion clearance in the ceramic cap.

The `2,366` CMC posts still carry the tube retention (T-slot bars). Whether the posts also retain the board locally, as in the Rev 1.8 cut-out arrangement, alongside the CD pins: `UNKNOWN`, to be confirmed.

**Open before lock:**
- 3-D post-foot hot-spot re-verification on the nano-microporous property set (Rev 1.8 post foot `423.4 °C`, `1.6 K` under `425 °C`, on the earlier property set).
- CD-pin weld-foot thermal check and pin pull-through, through-thickness bearing and launch/landing acoustic vibration coupon tests (`≥0.50 MPa` is flexural rupture strength; bearing and pull-through strength `UNKNOWN`).
- High-silica / quartz cloth facing and hydrophobic / inorganic moisture barrier coupon check.
- Pin count and pin + cap mass `UNKNOWN`. Pin diameter screening basis `Ø3.5–4.0 mm` `316L` (`ASSUMED`); cap `Ø20–25 mm`; exact SpaceX tile-pin alloy and diameter `UNKNOWN`.
- Ramp cladding temperatures if the ramp board is changed to the same nano-microporous grade: not re-run.

**Rev 1.9 figures (chronological, earliest first).** The two Rev 1.9 Blender schematics below were signed off by Craig Hoenderop on 26 Dec 2026. Ship Station visuals only. The historical GitHub render `02_ship_station_tile21_collector_cad_p2.png` (24 Dec 2026) is kept unchanged; the brand-cleaned Rev 1.9 collector CAD is a new file.

![Figure 4 — Ship Station Rev 1.9 Tile 21 collector CAD, pass 2, brand-cleaned: double-fed round pipe collector and shoulder slots, with the Rev 1.9 rigid nano-microporous board and recessed CD stud-welded pins (26 Dec 2026, 2:17 PM AEDT)](renders/29_ship_station_rev19_collector_cad_p2.png)

*Figure 4. Rev 1.9 Tile 21 collector CAD, pass 2 (render index row 29). Brand-cleaned update of the 24 Dec 2026 collector cutaway: `10.5 mm` rigid `100%` inorganic nano-microporous board (`1200 °C` grade, silica-cloth faced) and `31.2 mm` oxide-oxide CMC posts, with recessed CD stud-welded pins and wide `Ø25 mm` low-conductivity zirconia/mullite ceramic retaining washer caps in the open board acreage, `≥50–75 mm` clear of the CMC posts. Signed off by Craig Hoenderop, 26 Dec 2026.*

![Figure 5 — Ship Station Rev 1.9 windward stack and board-pin cross-section: nitrogen tubes, `10.5 mm` rigid `100%` inorganic nano-microporous board, recessed CD stud-welded pin with ceramic cap, `3.97 mm` `304L` hull (26 Dec 2026, 2:17 PM AEDT)](renders/30_ship_station_rev19_windward_stack_cross_section.png)

*Figure 5. Rev 1.9 windward stack and board-pin cross-section (render index row 30), true-scale orthographic section cut through the pin axis, hull outward: `3.97 mm` `304L` hull (`PUBLISHED`), `10.5 mm` rigid `100%` inorganic nano-microporous board (`1200 °C` grade, woven high-silica cloth facing), recessed `Ø3.5–4.0 mm` stainless CD stud-welded pin (`ASSUMED`) with wide `Ø25 mm` low-conductivity zirconia/mullite ceramic retaining washer cap (`ASSUMED`; total height `≤15–16 mm` from the hull, `DERIVED`), `≈5 mm` air clearance (`DERIVED`) to the `Ø10.0 mm` `316H` nitrogen cooling tubes across the `20.5 mm` open-field height (`DERIVED`; `~21 mm` nominal install gap), crown `30.5 mm` (`DERIVED`), and the `Ø36 mm` oxide-oxide CMC pipe-support post (`31.2 mm` height) with the `≥50–75 mm` pin-to-post keep-out (drawn `60 mm`, `ASSUMED` placement). Signed off by Craig Hoenderop, 26 Dec 2026.*


### 10.2 30-Second Timing Margin & Shutoff-Window Recheck

From `Ship_Station_LN2_Timing_Margin_30s_Check_Rev1.0_24Dec2026.md`, on the 10.5 mm board baseline. Governing wall = hot-outlet windward 180° tube wall. (`DERIVED`)

| Schedule & case | Window (min) | Peak panel (°C) | Margin to 870 (K) | Throttled LN₂ (t) | Flat LN₂ (t) | Hull post foot (°C) | Margin to 425 (K) |
|---|---|---:|---:|---:|---:|---:|---:|
| 1.0× old record 4.27–9.90 | 5.63 | 851.3 | +18.7 | 13.86 | 20.54 | — | — |
| 1.0× corrected limit 4.69–9.40 | 4.71 | 870.0 | 0.0 | 11.34 | 17.18 | 374.4 | +50.6 |
| **1.0× ±30 s schedule 4.19–9.90** | **5.71** | **851.5** | **+18.5** | **14.07** | **20.83** | **370.7** | **+54.3** `DERIVED` |
| 1.0× ±30 s, padded +60 s 3.69–10.40 | 6.71 | 821.1 | +48.9 | 16.53 | 24.47 | 367.4 | +57.6 `DERIVED` |
| 1.33× old record 4.27–9.90 | 5.63 | **934.7** | **−64.7** | 18.54 | 27.32 (Rev 1.6 timing result, history) | 394.5 | +30.5 |
| 1.33× corrected limit 4.21–10.76 | 6.56 | 870.0 | 0.0 | 21.81 | 31.81 | 385.8 | +39.2 |
| **1.33× ±30 s schedule 3.71–11.26** | **7.56** | **826.2** | **+43.8** | **24.79** | **36.66** | **380.7** | **+44.3** `DERIVED` |
| 1.33× ±30 s, late start / pulse shift | 7.06–7.56 | 868.2–870.0 | 0.0–+1.8 | 23.29–24.59 | 34.24–36.66 | 376.9–385.6 | +39.4–+48.1 `DERIVED` |
| 1.33× ±30 s, padded +60 s 3.21–11.76 | 8.56 | 799.0 | +71.0 | **27.12** | 41.52 | 377.4 | +47.6 `DERIVED` |
| **1.33× fully uncooled zone** | 0.00 | **1,059.5** | **−189.5** | 0.00 | 0.00 | **423.4** | **+1.6** |

All values `DERIVED`.

- **Panel / shutoff window:** the old **4.27–9.90 min** window passes at 1.0× (839.3–851.3 °C) but **FAILS** at 1.33× on the real hot-outlet tube walls: the panel is already **885.3 °C** before flow starts and reheats to **925.9–934.7 °C** after shutoff. The corrected limit windows sit exactly on 870 °C with no timing margin. The **±30 s schedules, 4.19–9.90 min (1.0×) and 3.71–11.26 min (1.33×)**, hold the panel ≤ **870.0 °C** across every single ±30 s timing shift, with 0.0–1.8 K to spare in the tightest shifts. (`DERIVED`)
- **Hull — `PASS`:** across every timing case with the 10.5 mm board, the worst post foot is **394.5 °C** (+30.5 K under 425 °C); even a fully uncooled 1.33× zone holds **423.4 °C**. (`DERIVED`)
- **Rev 1.6 / Rev 1.7 history — 27.32 t LN₂ budget:** **`PASS`** at 1.0× (flat peak flow max 24.47 t). At 1.33×, **`FAIL`** on flat 7-zone peak flow (**31.81–41.52 t**); **`UNKNOWN`**, depending on proportional throttling to the heat curve: **24.79 t** on the ±30 s schedule and **27.12 t** fully padded (+60 s), **0.20 t** under 27.32 t. *Rev 1.8:* these throttled figures are on the older `80.872 kg/s` flow. Scaled by `84.89 / 80.872` they are `26.02 t` and `28.47 t` (`DERIVED` by scaling, `ASSUMED` linear with flow); the padded case is then above `27.32 t`. See Section 1A.1.
- Whether the modulating valves can throttle to the heat curve: **`UNKNOWN`**.

---

## 11. Orbital Propellant Price & Arriving-Ship Refill Cost (22 Dec 2026) — New in Rev 1.6

From `Booster_Station_Orbital_Propellant_Price_and_Refill_Cost_Addendum_Rev1.0.md` (22 Dec 2026). **Framing:** mission essentials — what it takes to depart LEO for the Moon or Mars — not affordability. All figures USD.

**Launch-cost basis:** **US$90.0M per launch** (`PUBLISHED`, a commercial space-station operator's FY2025 securities filing, 10 Mar 2026; single-cycle, zero reuse credit). **US$45.0M per launch** (2-cycle reuse, `ASSUMED`) is shown alongside for reference only.

| Tanker launches to fill one ship | Blended (US$90.0M/launch) | LOX (78% mass) | LCH₄ (22% mass) | Blended at US$45.0M (`ASSUMED`) |
|---|---|---|---|---|
| 15 | **$746.93/L** | **$1,026.90/L** | **$379.80/L** | $373.46/L |
| 16 | $796.72/L | $1,095.36/L | $405.12/L | $398.36/L |
| 17 | **$846.52/L** | **$1,163.82/L** | **$430.44/L** | $423.26/L |

| Arriving-ship refill case | Propellant | Litres | At US$90.0M/launch, 15–17 tankers | At US$45.0M/launch (`ASSUMED`) |
|---|---|---|---|---|
| Full tank, 100% | 1,500.0 t | 1,807,407 L | **$1.35B–$1.53B** | $675.0M–$765.0M (`DERIVED`) |
| 7/8 tank, 87.5% (`ASSUMED`) | 1,312.5 t | 1,581,481 L | **$1.181B–$1.339B** | $590.6M–$669.4M |
| 6/8 tank, 75.0% (`ASSUMED`) | 1,125.0 t | 1,355,555 L | **$1.013B–$1.148B** | $506.3M–$573.8M |

All prices `DERIVED` from the launch-cost basis and tanker count. **Residual fuel on arrival: `UNKNOWN`** (not publicly stated). Delivered orbital propellant at these prices is what drives the push toward zero-loss orbital storage.

---

## 12. Mars ISRU Liquid Nitrogen — Cross-Reference (24 Dec 2026) — New in Rev 1.6

Making the Rev 1.6 `27.32 t` LN₂ load (history) from the Mars atmosphere is **`UNKNOWN`** (argon separation, transit storage and plant mass not known). A standalone Mars-atmosphere compression and liquefaction plant needs **51.8–84.5 kW** continuous over 500 sols (`DERIVED`). The tail gas of a single return ship's Sabatier propellant plant carries only **9–16 t** of N₂, short of the Rev 1.6 `27.32 t` load, unless the extra oxygen is made by CO₂ electrolysis. Argon separation, storage through the ~6-month Mars-to-Earth transit, and plant mass are `UNKNOWN`. Detail: `Mars_ISRU_LN2_Feasibility_Rev1.0_24Dec2026.md`.

---

## 13. Consolidated Open Items & Unverified `UNKNOWN` List

1. **Overboard vent placement** (aft, lateral or dorsal) and trim (`UNKNOWN`). *Superseded in Rev 1.7:* exhaust is at the leeward shoulders, 8 vent stations (4 port, 4 starboard), 8 round OD 145 mm tips each, 64 tips ship-wide. Wake recirculation stays `UNKNOWN` (Section 16.11.8).
2. **Windward centre-of-gravity asymmetry** from the windward-pocket tanks; effect on ascent steering and re-entry trim (`UNKNOWN`).
3. **Axial nose-to-aft heat-flux map across the 7 zones** and zone-to-zone timing (`UNKNOWN`; uniform flux `ASSUMED`). *Rev 1.8:* read "7 zones" as the 4 zones of `9.1875 m` (Section 16.2).
4. **Reentry trajectory timing shift** from 33.08–35.63 t wet LN₂ + tanks aboard (`UNKNOWN`). *Rev 1.8 locked baseline:* the Split B1 wet mass at `10.0 bar` is `38.882 t` (`DERIVED`). The Rev 1.7 Split B1 wet mass was `37.103 t` (`DERIVED`, includes `93 kg` tank MLI). This is a timing unknown, not an angle-of-attack change.
5. **Payload-bay clearances** for the split tank layout: forward-dome depth, PEZ base frame, header-tube cut-outs, cryocooler bay station (`UNKNOWN`; layout not closed).
6. **Valve unit Cv, mass and power**, allowable valve pressure drop, and whether the modulating valves can throttle to the heat curve (`UNKNOWN`).
7. **G5 Hot table 1.33× ullage pressure 6.475–6.533 bar vs 6 bar** envelope (`FAIL`, still open). *Superseded in Rev 1.7:* tank MEOP raised to `10.0 bar`; required ullage `7.799–7.893 bar` (`PASS`, Section 16.1).
8. **Ship-wide mass of the shortened 31.2 mm post** (`171.2 kg`, `DERIVED`, Section 16.3; Rev 1.7 listed it as not recomputed); split-pin / D-pin / flush-pin relationship (`UNKNOWN`).
9. **Through-bolt heat leak**, board cut-out at the Ø36 base, and real emissivities (`UNKNOWN`).
10. **Forced-flow annular-film dryout CHF** in 8.6 mm LN₂ tubes and **dynamic density-wave instability** (`UNKNOWN`).
11. **Cold inlet manifold distribution losses, real orifice C_d, and cryogenic joint retention/sealing** (`UNKNOWN`).
12. **Sheet-to-tube dry-contact ΔT**, saddle-strap width/spacing, and between-tube plate peak temperature (`UNKNOWN`).
13. **D-pin edge distance 2.19 d vs 3.5 d rule and tear-out**, inside-hull bolt clearance, and **corner-tab shoulder overhang** (`UNKNOWN` / `FAIL` in the current Ø36 mm shoulder check).
14. **Mid-belly open aft exhaust boundary-layer interaction**, **post-shutoff aft backflow**, **residual line volume**, **nose-cone windward area split**, and **actuators/flaps** (`UNKNOWN` / later).
15. **Residual propellant on arrival** for the refill-cost cases (`UNKNOWN`).

---

## 14. Predecessor Work & References

This concept evolves from the Sodium Chill Hull studies [1]–[6] (`Craignut/starship-thermal-body`), retaining the windward-face radiator concept while replacing sodium with open-circuit LN₂ and removing the leeward bank.

- [1] Sodium Chill Hull: concept and current baseline (Study 1, Rev 1.0, 8 Dec 2026): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_01_Overview_Rev1.0.pdf>
- [2] Windward flux map and engineering-method aeroheating check (Study 2, Rev 1.0, 8 Dec 2026): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_02_WindwardFlux_Rev1.0.pdf>
- [3] Tube boiling and vapour transport (Study 3, Rev 1.0, 8 Dec 2026): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_03_TubeBoilingVapour_Rev1.0.pdf>
- [4] Counterflow entrainment and liquid return lines (Study 4, Rev 1.0, 8 Dec 2026): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_04_LiquidReturn_Rev1.0.pdf>
- [5] Cold-fit with the 10 mm board (Study 5, Rev 1.0, 8 Dec 2026; citation, not a Ship Station result): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_05_ColdFit_Rev1.0.pdf>
- [6] Sodium Chill Hull Study 6: Leeward bank polish vs windward tile hours per turnaround (Rev 0.1, 10 Dec 2026): <https://github.com/Craignut/starship-thermal-body/blob/main/SCHT_06_Polish_Rev0.1.pdf>
- [7] Internal working study: `Ship_Station_Open_Circuit_N2_Pipe_Study_Rev1.0_21Dec2026.md` (21 Dec 2026).
- [8] Internal working study: `Ship_Station_5m_TwoPhase_Boiling_Stability_Study_Rev1.0_21Dec2026.md` (21 Dec 2026).
- [9] Internal working study: `Ship_Station_Thermal_Expansion_Check_Rev1.0_21Dec2026.md` (21 Dec 2026).
- [10] Internal working sketches: Corrugated Sectional Panel ("Tile") schematic Rev 1.0 and Overlapped Shared-Corner Posts (21 Dec 2026).
- [11] Internal addendum: `Booster_Station_Orbital_Propellant_Price_and_Refill_Cost_Addendum_Rev1.0.md` (22 Dec 2026).
- [12] Internal working study: `Ship_Station_LN2_Valve_Bank_Study_Rev1.0_24Dec2026.md` (24 Dec 2026).
- [13] Internal working note: `Ship_Station_LN2_Tank_Sizing_FullDump_Rev1.0_24Dec2026.md` (24 Dec 2026).
- [14] Internal working note: `Ship_Station_LN2_Hull_Skin_425C_Check_Rev1.0_24Dec2026.md` (24 Dec 2026).
- [15] Internal working note: `Ship_Station_LN2_Timing_Margin_30s_Check_Rev1.0_24Dec2026.md` (24 Dec 2026).
- [16] Internal working note: `Mars_ISRU_LN2_Feasibility_Rev1.0_24Dec2026.md` (24 Dec 2026).

---

## 15. Revision History

- **Rev 1.0 (16 Dec 2026, 8:22 PM AEDT):** First draft.
- **Rev 1.1 (16 Dec 2026, 8:23 PM AEDT):** Retitled and updated from call brief (17 t committed load, later removed; vent options, tile scope, nose cone).
- **Rev 1.2 (16 Dec 2026):** Added Sodium Chill Hull predecessor references.
- **Rev 1.3 (16 Dec 2026):** Restated 17 t coverage per flux case; labelled every figure `PUBLISHED`, `DERIVED`, `ASSUMED`, or `UNKNOWN`; added cooling bay section (0.36 m baseline); updated high-temperature coating wording.
- **Rev 1.4 (16 Dec 2026):** Personal names removed from body (banner kept); LEO entry case stated.
- **Rev 1.5 (21 Dec 2026, AEDT):** Removed 17 t committed LN₂ load and fixed 0.36 m bay height (total LN₂ load left open/`UNKNOWN`); added 20 Dec hot-table cut-back (18.56 t / 24.68 t, 869.3 °C panel peak, 342.0 °C hull peak); updated hardware baseline to 7 axial ~5.0 m seamless tube zones, open-underside 180° corrugated sheet (zero flat backing plate), valley-welded 316H saddle straps, shortened 31.2 mm stepped ceramic post (0 mm proud) with flush ceramic pin & star washer, and cold bow inlet manifold + orifice; integrated 21 Dec Open-Circuit Pipe Study (full-run and hot slip-socket FAILs), 5.0 m Two-Phase Boiling & Stability Study (G1–G6 including G3 bare maldistribution FAIL, G5 Hot table 1.33× FAIL, and G6 annular dryout `UNKNOWN`), Thermal Expansion Check summary, transparent attribution (Craig Hoenderop / Kármán), and embedded Rev 6 3D CAD cutaway render.
- **Rev 1.6 (24 Dec 2026, AEDT; published on GitHub, `Craignut/Starship-Active-Cooling`, 24 Dec 2026, 7:04 PM AEDT):**
  - Added 21 Dec ship-wide post tally (1,148 panels; 1,218 + 1,148 = 2,366 posts; 2,366 D-pins and 2,366 inside bolts; 103.8–104.8 kg at 110.7 mm; ~149 kg saving, `DERIVED`), overlapped corner stack, edge-distance flag, and assembly labour (Section 7).
  - Added 22 Dec split-pin thermal note; split pin marked interim, open to revision by other engineers (Section 7.3).
  - Added 22 Dec orbital propellant price and refill cost (Section 11).
  - Added brand-free 7-valve modulating manifold baseline and binary-valve + regulator fallback (Section 9).
  - Replaced the Rev 1.5 open LN₂ load (`UNKNOWN`) with the Rev 1.6 27.32 t worst-case usable capacity (history) and split tank packaging (Section 8).
  - Added 425 °C hull-skin check; working baseline set to 10.5 mm microporous refractory board (1200 °C grade), post bolted straight to hull, no zirconia foot pad (working baseline inputs); through-bolt caution (Section 10.1).
  - **Superseded Rev 1.5 figures:** the 20 Dec cut-back window 4.27–9.90 min and its 869.3 °C panel peak (mean-fluid basis, `DERIVED`) are superseded by the 24 Dec hot-outlet-wall recheck, which finds that window fails 870 °C at 1.33×; replaced by the ±30 s schedules 4.19–9.90 min (1.0×) and 3.71–11.26 min (1.33×) (Section 10.2). The Rev 1.5 "10.5 mm max" board wording is replaced by the 10.5 mm working baseline.
  - Added Mars ISRU LN₂ cross-reference (Section 12); updated open items (Section 13).

---

## 16. Ship Station: Rev 1.7 Working Baseline, Tile 21 (25 Dec 2026, not locked; Rev 1.8 corrections marked)

Sources (internal working records, 25 Dec 2026): Tile 21 bare-tube refractory trade record (Section 15); ramp stack-up check; header and collector detail sizing summary; vent screen specification; ceramic vent study summary; LN₂ tank sizing 10 bar addendum Rev 1.1; Tile 21 two-stage valve control record. Values are 1.0× / 1.33× hot-table cases unless stated. Working baseline confirmed by Craig Hoenderop on 25 Dec 2026 (12:33 PM AEDT); not locked for publication. Values in the Section 16 tables carry their own labels.

### 16.1 Split B1 LN₂ tanks, valves and cold inlet chokes

| Item | Rev 1.7 working baseline | Label |
|---|---|---|
| Tank layout | Split B1: under-PEZ ring tank + two windward-pocket tanks; pocket cylinders lengthened `+239 mm` each (`+0.477 m` total) for `28.68 t` usable | Working baseline |
| Tank MEOP | `10.0 bar` | Working baseline |
| Split B1 dry mass at `10.0 bar` (RT allowable) | **`9,244.0 kg`** locked Rev 1.8 (Option A). Rev 1.7 history: `8,869.6 kg` (`8,870 kg`); increase `+374.4 kg` | `DERIVED` |
| Split B1 wet mass | **`38.882 t`** locked Rev 1.8 (Option A). Rev 1.7 history: `37.103 t` (`37.10 t`), includes `93 kg` tank MLI; increase `+1.779 t` | `DERIVED` |
| Usable LN₂ / heel | **`28.68 t` usable** + `0.860 t` heel (3%), locked Rev 1.8 Option A. Internal volume `40.719 m³`. Rev 1.7 history: `27.32 t` usable + `0.820 t` heel (Section 1A.1) | `DERIVED` |
| Primary zone valve | `Cv 80` modulator: 1.33× at 42.2–42.8% of wide open, 1.0× at 23.6–24.8%; margin with valve wide open at 1.33× `2.203–2.268 bar` | `PASS` `DERIVED` |
| Trim valve | `Cv 8` trim path for the low-flow tail | Working recommendation |
| Flashing floor | `2.0 bar` ullage floor (at 1.5 bar the subcooling margin is small if LN₂ warms 3 K; margin `UNKNOWN`) | `PASS` |
| Welded cold inlet choke orifices | `1.163–1.272 mm` (4-zone, 10.5 mm pitch, 0.7 mm wall) | `DERIVED` |
| Required ullage, 4-zone | `5.952–6.013 / 7.799–7.893 bar` vs `10.0 bar` cap | `PASS` `DERIVED` |

Bare-tube ±20% flux maldistribution without orifices is 61.5–66.3%: `FAIL` the 10% limit, so the welded cold inlet chokes stay required. With the orifice the recorded method holds the worst deviation at 9.95% (`DERIVED`).

### 16.2 Bare close-packed cooling tubes and refractory board

| Item | Rev 1.7 working baseline | Label |
|---|---|---|
| Tubes | Bare close-packed straight unperforated `Ø10.0 × 0.7 mm` (`ID 8.6 mm`) `316H` | Working baseline |
| Pitch | `10.5 mm`; cold gap `0.5 mm`; hot gap `0.34–0.38 mm` (`DERIVED`) | Working baseline |
| Tube count | `1,346` tubes/zone × `4` = `5,384` tubes | `DERIVED` |
| Zones | `4 × 9.1875 m` (36.75 m / 4) | `DERIVED` |
| Peak tube wall (hot-half) | `625.3 / 628.0 °C` vs 870 °C cap | `PASS` `DERIVED` |
| Pool-boiling CHF ratio | 0.383 / 0.482 | `PASS` pool CHF; forced-flow dryout `UNKNOWN` |
| Tube hoop stress at `10.0 bar` | 6.14 MPa (0.7 mm wall) | `DERIVED` |
| Insulation under tubes | `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), `400 kg/m³` nominal (`4.20 kg/m²`) | Rev 1.9 (not locked) |
| Corrugated sheet | Removed: `3,830 kg` (`3,829.2 kg`) | `DERIVED` |
| Tube-to-header joint | Pulsed orbital TIG seal weld onto a machined `0.8 mm` trepanned lip on the `2.0 mm` wall headers; staggered 2-row or 3-row entries | Working baseline |
| Axial expansion | Tubes anchored at the cold inlet header; floating aft collector slides to take `~31 mm` operating growth (−27.8 mm cryo; +149.9 mm worst-case uniform bake) | `DERIVED` |

Known dry mass of the 4-zone close-packed baseline before retention rails and brackets: `20,879.6 kg` (`20.88 t`), wet `49.02 t` (`DERIVED`).

### 16.3 Tube retention and modular installation

| Item | Rev 1.7 working baseline | Label |
|---|---|---|
| Standoff posts | `2,366` shortened `31.2 mm` solid stepped CMC posts, `171.2 kg` | `DERIVED` |
| Retention rings | Segmented flat-top `316H` T-slot bar rings: `76` rings, `19`/zone at `0.459 m` span; `2.0 mm` axial thickness, `10 mm` net radial height | Working baseline (Craig Hoenderop, 25 Dec 2026, 10:34 AM AEDT) |
| Tube interface | 6-o'clock rear sliding T-lugs with curved saddle pads | Working baseline |
| Ring segmentation | Each `14.14 m` ring broken into equal short arc segments on the post grid, with circumferential expansion slots | Working baseline; segments per ring `UNKNOWN` |
| Vibration / sag at `0.459 m` span | tube `f₁ = 107.0 Hz` at `628 °C`; `4g` sag `0.11 mm` (scalloped-rail sizing basis) | `DERIVED` |
| Installation | Modular banks of `~10` tubes (`~105 mm` wide, `~14.8 kg` tube mass per `9.1875 m` bank), installed with matching T-slot bar segments | Working baseline; tubes per bank `UNKNOWN` (open) |

Open retention sizing: T-lug / saddle-pad / T-slot dimensions, tolerance stack-up, acoustic rattle, net mass delta of T-lugs and pads, and bar straightness across the `14.14 m` span: `UNKNOWN`.

### 16.4 Forward cold supply header: 6-barrel, strictly flush

| Item | Value | Label |
|---|---|---|
| Geometry | **6-barrel side-by-side `ID 26.5 mm` (`OD 30.5 mm`, `2.0 mm` wall)**; axial width **`183 mm` touching** (`~210 mm` with `5 mm` inter-barrel ferrule gap) (`DERIVED`) | **"Keep 'em both flush" baseline, Craig Hoenderop, 25 Dec 2026, 1:24 PM AEDT** |
| Height | **Strictly flush** with the `30.5 mm` open-field bare-tube crown (`Z = 0` to `30.5 mm`). **Rev 1.8 (S4, locked baseline):** `30.5 mm` is the open-field crown (`10.5 mm` board + `10.0 mm` T-slot bar + `10.0 mm` tube). Under the collector the tubes step down `10.0 mm` to a `20.5 mm` crown (Section 1A.2) | Locked 1:24 PM AEDT; open-field crown `30.5 mm` `DERIVED` |
| Superseded 4-barrel geometry | 4-barrel `ID 32.5 mm` (`OD 36.5 mm`, `2.0 mm` wall), `146 mm` axial width: in the 3D CAD the barrel bottom sat at `Z = −6.0 mm`, **`6.0 mm` inside the `304L` hull skin**; on the bare hull it would stand `6.0 mm` proud (`16.5 mm` on the `10.5 mm` board) (`DERIVED`, 3D CAD) | Discarded 1:24 PM AEDT |
| Tube entry | Straight tube entry into aft face | `DERIVED` |
| Hoop stress, 6-barrel | **`6.62 MPa`** at `10 bar` / **`26.5 MPa`** at `4×`, vs `137.9 MPa` room-temperature allowable | `DERIVED` (Tsiolkovsky) |
| Hoop stress, superseded 4-barrel | `8.12 MPa` at `10.0 bar` | `DERIVED` for 4-barrel |
| Mass, 4 headers (superseded 4-barrel) | `391 kg` (`+190 kg` over the `200.6 kg` circular `ID 65 mm` baseline, which is the mass of 4 headers) | `DERIVED` for 4-barrel |
| Mass, 6-barrel headers (bare barrels, 4 headers, `2.0 mm` `316H`) | **`484.8 kg`**: `+93.5 kg` over the 4-barrel `391.3 kg`; `+294.8 kg` over the `ID 65 mm` `190.0 kg` figure. *Rev 1.8 (S13):* the `ID 65 mm` baseline is recorded as `200.6 kg` for 4 headers in one row and `190.0 kg` in the next; the `10.6 kg` difference is `UNKNOWN`. Neither figure enters the net `+2,789.5 kg` roll-up, which uses the `+190 kg` and `+93.5 kg` deltas. Excludes jumper ferrules and bosses (mass `UNKNOWN`) | `DERIVED` (Tsiolkovsky) |
| Flow area, 6-barrel | **`3,309 mm²`** (`99.7%` of the `ID 65 mm` baseline `3,318 mm²`) | `DERIVED` (Tsiolkovsky) |
| Cold end-manifold resized mass, 6 barrels | `UNKNOWN` | `UNKNOWN` |

**6-barrel fabrication and inter-barrel linkage (shop-floor baseline, Tsiolkovsky):**
- TIG welding inside a `5 mm` gap: **`FAIL`**. The `5 mm` gap is a fabrication input.
- **Recommended #1 buildable production method:** vacuum-brazed `316H` barrel-and-ferrule curved segments (`~1.0–1.5 m`) with CNC-drilled `Ø12–16 mm` mid-plane cross-ports (`Z = 15.25 mm`, `300–350 mm` pitch); `316H` collared ferrule sleeves + `BNi`-class nickel braze rings joined in one furnace cycle; hydro-proof (`15–20 bar` proof-test pressure, `DERIVED`: 1.5–2.0 × `10.0 bar` MEOP) + helium leak-check per segment; **`~50 mm` stair-stepped segment ends** for full `360°` orbital-TIG arc join-up around `14.14 m`; barrel #6 aft distribution boss / `5–8 mm` inlet jog feeding the `1,346` welded `1.163–1.272 mm` cold inlet chokes.
- All 6 tubes flood together and contract `~40 mm` across `14.14 m` at `77 K` on sliding clips (`DERIVED`).
- **Zero-brazing alternative:** widen the clear gap to `35–40 mm` (`~360–390 mm` total width, still `≤ 30.5 mm` flush) for orbital-TIG butt-welded extruded T-spools with full X-ray NDT. The `35–40 mm` gap is a proposed fabrication dimension, not a derived result.
- Still `UNKNOWN`: `BNi` vacuum-braze cryogenic `77 K` fatigue qualification on `316H`; exact circumferential sliding-clip pitch; jumper ferrule / boss exact mass; cold end-manifold resized mass for 6 barrels.
- Source note: Tsiolkovsky's 6-barrel cold-header figures, relayed 25 Dec 2026 (no calculation file for them was found on the box; arithmetic checked: 6 × π × 13.25² = 3,309 mm²; 6 × 30.5 = 183 mm; 1.0 MPa × 26.5 / (2 × 2.0) = 6.63 MPa; 3,151 + 93.5 = 3,244.5 kg). The checked arithmetic is `DERIVED`.

### 16.5 Floating aft hot collector: 8-barrel with 5° ramps

| Item | Value | Label |
|---|---|---|
| Geometry | 8-barrel side-by-side `ID 141 mm` (`OD 145 mm`, `2.0 mm` wall), `1,160 mm` axial width | Working baseline |
| Protrusion | **`137.0 mm` proud** of the `30.5 mm` bare-tube crown (`Z_BOT = 22.5 mm`, barrel top `167.5 mm`); tightest real bracket floor `Z_BOT = 20.0 mm` gives `134.5 mm` proud. Superseded 1D figure: `104 mm` (`103.8 mm`), reached only with an assumed `41.2 mm` stack at `Z_BOT = 0`. **Rev 1.8 (S4):** measured from the `30.5 mm` open-field crown. Under the collector the tubes step down `10.0 mm` onto the bare board (crown `20.5 mm`). The locked `φ = 25°` entry keeps this `137.0 mm` protrusion (Section 1A.2) | `DERIVED`, 3D CAD; locked 1:24 PM AEDT |
| Nesting to `~104 mm` | **Ruled out — geometrically impossible.** Even with the barrel touching the bare hull (`Z_BOT = 0`, no bracket, unphysical) it stands `114.5 mm` proud (`1.309 m` run) | `FAIL` `DERIVED` |
| Hoop stress | `3.65 MPa` vs `63.5 MPa` allowable at `628 °C` | `PASS` `DERIVED` |
| Mass, 4 collectors | `3,244 kg` (`+2,115 kg` over `1,128.6 kg` baseline) | `DERIVED` |
| Slide | `215 mm` on twin axial tracks; internal zone boundary (collector + slide + next header) `1.52 m` (17% of `9.19 m` zone) | `DERIVED` |
| Extra collector pressure drop | `+0.275 bar` at 1.33× (`+0.207 bar` at 1.0×) | `DERIVED` |
| Ramps | `5°` flush ramps fore and aft, **`1.566 m` run each** (`1.572 m` slant; two ramps `3.132 m` axial span); `1.537 m` at the tightest bracket floor. Superseded 1D run: `1.19 m` (`1.186 m`). Local heating `1.047×` laminar / `1.075×` turbulent was derived on the 1D ramp; recheck on the `1.566 m` ramp `UNKNOWN` | `DERIVED`, 3D CAD; locked 1:24 PM AEDT |
| Ramp cladding | Passive `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade) (Rev 1.9; ramp surface and backing temperatures below are the Rev 1.8 results on the earlier board property set, not re-run); surface `999 °C` turbulent / `991 °C` laminar; `316H` backing peak `283 °C` | `PASS` thermally; skin and lap details `UNKNOWN` |
| Ramp cladding mass, 8 ramps | **`3,801 kg`** (`10.5 mm` board; `+921 kg` over the 1D `2,880 kg`); `4,477 kg` with `20 mm` board. Area `177.8 m²` (8 ramps, slant) | `DERIVED`, 3D CAD |

### 16.6 Collector sliding tracks and shoulder end manifolds

| Item | Value | Label |
|---|---|---|
| Tracks | Twin axial Alloy 718 tracks, `750 mm` spacing, `205 mm` overhang, `60` stations | Working baseline |
| Cradle | `316H` channel cradle, `3 mm` sheet, `40 mm` flanges | Working baseline |
| Cradle stress | `33.9 MPa` vs `63.5 MPa` | `PASS` `DERIVED` |
| Load per station | `2,651 N` at `5 g` (`ASSUMED` load factor); collector `811 kg` each | `DERIVED` |
| Shoe bearing | `1.09 MPa` (baseline `0.38 MPa`); enlarging shoe area `×2.9` restores `0.38 MPa`; ceramic shoe allowable `UNKNOWN` | `UNKNOWN` |
| Track mass | `370 kg` (`+302 kg` over `68.4 kg` baseline) | `DERIVED` |
| Hot shoulder end boxes | `8`-into-`1` stayed `316H` box, `5.71 mm` wall at `100 mm` stay pitch; `69.2 kg` each, `+554 kg` for 8; turning/expansion loss `≈ 0.121 bar` | Shoulder length `UNKNOWN`. **Deleted 25 Dec 2026, 2:23 PM AEDT** (Section 16.11) |
| Cold end manifolds | `+19 kg` (`18.9 kg`) for 8 | `DERIVED` |

### 16.7 Exhaust: leeward shoulder end vents and perforated vent screen

| Item | Value | Label |
|---|---|---|
| Vents | 8 vent stations (4 port, 4 starboard), 8 round OD 145 mm tips each, 64 tips ship-wide (`DERIVED`: 8 × 8 = 64). Rev 1.7 wording "`8` leeward shoulder end vents" means the 8 stations | Working baseline |
| Flow per vent station | `7.98 / 10.61 kg/s` per station (ship `63.81 / 84.89 kg/s`), Hot Table 1.0× / 1.33×. Per tip: `1.00 / 1.33 kg/s` (`DERIVED`: ship flow / 64) | `DERIVED` |
| Shoulder end pressure after `+0.275 bar` collector `Δp` | `0.550 / 0.413 bar`, `41–55×` ambient (`0.01 bar`), sonic-choked | `PASS` `DERIVED` |
| Pressure basis | Hold collector centre pressure fixed (`0.779 / 1.036 bar`); open throat `×1.50` to `0.1414 m²/vent` | `PASS` `DERIVED` |
| Screen | All-`316H` welded `ID 400 mm` perforated cylinder; `C_d = 0.70` `ASSUMED`; zero CTE mismatch | Spec recorded 25 Dec 2026, 12:35 PM AEDT. **Deleted 25 Dec 2026, 2:23 PM AEDT**; replaced by direct barrel vent tips (Section 16.11) |
| Selected wall | `5.0 mm` conservative | **Locked by Craig Hoenderop, 25 Dec 2026, 12:49 PM AEDT** |
| Holes | `Ø10.0 mm` on `14.0 mm` `60°` staggered (equilateral triangle) pitch; `4.0 mm` ligament; `28.57%` ligament efficiency; `46.27%` open area | `DERIVED` |
| Hole count | `2,572` nominal / `5,144` at `2×` blockage | `DERIVED` |
| Active screen length per vent | `0.347 m` nominal / `0.695 m` at `2×` blockage (`0.304–0.374 m` / `0.608–0.748 m` for `C_d = 0.80–0.65`) | `DERIVED` |
| Wall `5.0 mm` (conservative) — **SELECTED** | `4×` full centre pressure `4.144 bar` → `58.74 MPa` vs `63.5 MPa` allowable, SF `1.08`; `90.6 kg` nominal / `181.3 kg` at `2×`, all 8 vents (`DERIVED`) | `PASS`; locked by Craig Hoenderop, 25 Dec 2026, 12:49 PM AEDT |
| Wall `3.0 mm` (lightweight) — sensitivity only, not selected | `4×` shoulder-end pressure `2.20 bar` → `51.72 MPa`, SF `1.23`; `54.1 kg` nominal / `108.2 kg` at `2×`, all 8 vents | `PASS` on shoulder-end pressure basis `DERIVED` |

Screen open items: bench choked hole `C_d`, acoustic/vibration ligament fatigue, exact leeward shoulder packaging length: `UNKNOWN`.

### 16.8 Consolidated mass reconciliation

| Item | Δ mass (kg) |
|---|---:|
| Cold headers, 6-barrel (4-barrel `+190 kg` + `93.5 kg` 6-barrel increase; bare barrels, excludes ferrules / bosses) | +283.5 `DERIVED` |
| Collectors, 8-barrel | +2,115 |
| Twin-track saddles | +302 |
| Hot shoulder end boxes (8) — deleted 2:23 PM AEDT | +554 → 0 |
| Direct perforated barrel vent tips (64), nominal — added 2:23 PM AEDT | +99 (+198 at `2×` blockage) |
| Cold end manifolds (8) | +19 |
| Ramp cladding, `10.5 mm` board (8 ramps, `137.0 mm` proud, `1.566 m` run) | +3,801 `DERIVED` |
| **Aero manifold / ramp package** | **+6,619.5** nominal (+6,718.5 at `2×` tips) (+7,295.5 with `20 mm` ramp board) `DERIVED` |
| Aero manifold / ramp package before 2:23 PM AEDT (with end boxes, excl. screens) | +7,074.5 (+7,750.5 with `20 mm` ramp board) `DERIVED` |
| Corrugated sheet removed | −3,830 |
| **Net vs Rev 1.6 corrugated-sheet baseline (updated 2:23 PM AEDT)** | **+2,789.5 (+2.79 t)** nominal tips (+2,888.5 at `2×` tips); +3,465.5 with `20 mm` ramp board `DERIVED` |
| Net before 2:23 PM AEDT (superseded) | +3,244.5 (+3.24 t) bare (+3,920.5 with `20 mm` ramp board) `DERIVED` |

Superseded 1D roll-up (12:33 PM AEDT): ramps `+2,880 kg`, package `+6,060 kg`, net `+2,230 kg` (`+2.23 t`). The updated roll-up is from the internal ramp stack-up check (25 Dec 2026). Before the 6-barrel header figures, the roll-up was ramps `3,801 kg`, package `6,981 kg`, net `+3,151 kg` (1:24 PM AEDT). Tsiolkovsky's 6-barrel bare-barrel mass adds `+93.5 kg`, giving net **`+3,244.5 kg` (`+3.24 t`)** bare, excluding jumper ferrules / bosses (`UNKNOWN`) and the `90.6–181.3 kg` vent screens. The `20 mm` ramp-board figures (`+7,750.5 kg` package, `+3,920.5 kg` net) are the 1:24 PM `20 mm` figures plus the same `+93.5 kg`.

**Update (25 Dec 2026, 2:23 PM AEDT, locked by Craig Hoenderop; Section 16.11):** `+3,244.5 kg` bare `− 554 kg` deleted end boxes `+ 99 kg` vent tips = **`+2,789.5 kg` (`+2.79 t`)** nominal; `+2,888.5 kg` with tips at `2×` blockage (`198 kg`). The `64` vent tips are included in this net. Still excluded: jumper ferrules / bosses (`UNKNOWN`).

**Rev 1.8 locked tank baseline (S1 Option A):** Split B1 dry mass **`9,244.0 kg`** (`+374.4 kg` over the Rev 1.7 `8,869.6 kg`) and wet mass **`38.882 t`** (`+1.779 t` over `37.103 t`), usable LN₂ **`28.68 t`** (`DERIVED`). The `+2,789.5 kg` net above is the aero manifold / ramp package versus the removed corrugated sheet. It does not include tank dry mass, so that aero net is unchanged. Adding the tank dry-mass increase to that aero net would be `2,789.5 + 374.4 = 3,163.9 kg` (`DERIVED`), stated here only as the combined change, not as a replacement of the aero-package net.

Vent screen mass, noted separately and not included above (**superseded 2:23 PM AEDT**, `ID 400 mm` screens deleted): selected `5.0 mm` conservative wall, `90.6 kg` nominal / `181.3 kg` at `2×` blockage, all 8 vents. Lightweight sensitivity only (`3.0 mm` wall, not selected): `54.1 kg` / `108.2 kg`. Currency cost: `UNKNOWN` (mass is the stand-in).

### 16.9 Discarded trades (25 Dec 2026)

| Trade | Verdict | Reason |
|---|---|---|
| Hull-side discrete tube jets, 10 & 2 o'clock, 45° outward | `FAIL` | Discrete jets trip the laminar boundary layer (+100–300% heating); sonic choking `DERIVED` |
| Inward 4 & 8 o'clock tube vents into rear cavity | `FAIL` | Gap choking, tube lift-off, bare-board scouring |
| Porous sintered ceramic vent pipes | `FAIL` as a class | Wall friction (Darcy–Forchheimer): fine sintered SiC `155–203 m` per vent; ordinary coarse ceramic `7–35 m`; extreme coarse alumina `1.51–1.57 m` (`409–697 kg` for 8) plus `2.5–5.3 mm` CTE mismatch `DERIVED` |
| Reticulated ceramic foam vent | `FAIL` | Passes flow in `0.33–0.67 m` but structural margin `0.20` against `4×` without a metallic cage `DERIVED` |
| Tank-wall recess for header / collector | `FAIL` | Breaks the `3.97 mm` 304L tank hoop path `DERIVED` |
| Raise tube plane / hull OML | `FAIL` | Hull OD grows `+56 mm` (header) / `+726 mm` (collector) `DERIVED` |
| Route manifolds inside hull | `FAIL` | `1,346` pressure-vessel penetrations per manifold station |
| Unstiffened flat / D-section / racetrack | `FAIL` | Flat-wall bending mass `19–62 t` `DERIVED` |
| Flush stayed box or flush multi-barrel collector | `FAIL` | `16.5–21.9 t`, `38–56%` of each zone `DERIVED` |
| Circular or twin barrels | `FAIL` | Remain proud of the boundary layer |
| `5°` ramp fairing on single round `ID 400 mm` pipe | `FAIL` | Ramps eat `20.7–33.2 m` of the `36.75 m` belly `DERIVED` |
| Uncooled `316H` ramps | `FAIL` | `999 °C > 870 °C` cap `DERIVED` |
| Ramped cooling tubes | `FAIL` as single solution | Aft ramps have no tubes (~`3,814 kg` LN₂ for dedicated cooling); `215 mm` slide shifts tube-ramp toe `18.8 mm` `DERIVED` |
| Single centre rail saddle | `FAIL` | `115.5 MPa` `DERIVED` |
| Flat `3 mm` strip cradle on twin tracks | `FAIL` | `1,252 MPa` `DERIVED` |
| Hold old vent size, let collector pressure rise | `FAIL` | Required ullage `9.87–9.99 bar` against `10.0 bar` cap `DERIVED` |
| Barrel #1 feed + barrel-to-barrel cross-ports (aft collector) | `FAIL` (25 Dec 2026, 2:23 PM AEDT) | Zero TIG access at `0.5 mm` gap; `ID 50 mm` cross-ports choke (`M = 1.30`, `Δp = 1.33 bar`); `1,316` `ID 80 mm` saddle welds to hold `Δp = 0.15 bar` (Section 16.11) `DERIVED` |
| Stayed shoulder end boxes + single `ID 400 mm` screens | Deleted (25 Dec 2026, 2:23 PM AEDT) | Replaced by direct `3.0 mm` barrel vent tips with solid `140°` hull-facing sector; `−546 kg` net (`−537 kg` at `2×`) `DERIVED` |
| Aft engine-bay exhaust duct | `FAIL` (25 Dec 2026) | `2.54–3.13 t` bare ducting for `192 m³/s` of `527 °C` `N₂`; thrust negligible (`~0.05 g`) (Section 16.11) `DERIVED` |
| 4-barrel `OD 36.5 mm` flush cold header | Discarded (25 Dec 2026, 1:24 PM AEDT) | Barrel bottom `6.0 mm` inside the `304L` hull skin on the `30.5 mm` crown; `6.0 mm` proud if set on the bare hull `DERIVED` |
| `6.0 mm` proud cold-header step | Discarded (25 Dec 2026, 1:24 PM AEDT) | Not flush; replaced by 6-barrel `OD 30.5 mm` strictly flush header |
| `103.8 mm` / `1.19 m` 1D ramp estimate | Superseded (25 Dec 2026, 1:24 PM AEDT) | Assumed `41.2 mm` stack at `Z_BOT = 0`; 3D CAD minimum is `137.0 mm` proud / `1.566 m` run `DERIVED` |

---

### 16.10 Ship Station V3 leeward face: S1 schematic and S39 renders (25 Dec 2026; Rev 1.8 update)

| Order | File time (AEDT) | Visual | File | What it shows | Rev 1.8 status |
|---|---|---|---|---|---|
| 1 | 25 Dec 2026 1:47 PM | Ship Station S1: V3 leeward 180° port alignment | `01_ship_station_s1_v3_leeward_port_alignment.png` | No outer side chines; twin centre downrunners `167° / 193°` (drawn 2.4–35 m); split LCH4 / LOX QD plate at `180°`, `z 2.6–3.5 m`, main connectors `~3.0 m` (left-vs-right LCH4 / LOX assignment `UNKNOWN`); 4 locating points: forward `140° / 220°` (`z 34.5 m`), aft `156° / 204°` (`z 2.55 m`); docking housings point straight out parallel to `180°` | Not embedded: prints a personal name in the footer and has no CONCEPT line (S11). Docking points to be labelled female sockets (S10) |
| 2 | 25 Dec 2026 5:24 PM | Ship Station — Starship V3 Leeward (180°) hero, S39 nose cap | `renders/01_ship_station_v3_leeward_hero_s39_2560x1440.png` (Figure 1, Section 1A.3) | Twin `167° / 193°` half-round leeward centre raceways, zero outer side chines, `180°` split LCH4/LOX aft QD plate (with aft zoom inset), 4 parallel-to-`180°` docking housings (labelled "female sockets" on the updated image), 8 shoulder stations, each with 8 direct perforated round OD 145 mm barrel tips (`DERIVED` count); S39 full-wrap tiled nose cap; footer `CONCEPT — not SpaceX hardware • 25 Dec 2026` | Embedded in Rev 1.8. The 2:05 PM AEDT lock applied to the earlier image saved at 2:03 PM under the same file name; that file was later regenerated with the barrel tips (archived pre-barrel-tip copy saved 4:42 PM) and again at 5:24 PM (S39 cap). Re-lock needed (S9) |
| 3 | 25 Dec 2026 5:24 PM | Ship Station — Starship V3 windward orbital view, S39 nose cap | `renders/02_ship_station_v3_windward_orbit_x_s39_2560x1440.png` (Figure 2, Section 1A.3) | 4 active-cooled belly zones, bare `316H` tubes and `5°` flush ramps; shoulder exhaust | Embedded in Rev 1.8 |
| 4 | 25 Dec 2026 5:27 PM | Ship Station — Starship V3 leeward orbital view, S39 nose cap | `renders/03_ship_station_v3_leeward_orbit_x_s39_2560x1440.png` (Figure 3, Section 1A.3) | Leeward shoulder exhaust; S39 full-wrap tiled nose cap | Embedded in Rev 1.8 |

Ship Station visuals only. The outer side chines at `75° / 255°` belong to Booster Station, not Ship Station. The four Ship docking points are **female sockets** (S10); the updated hero prints "female sockets".


### 16.11. LOCKED Aft Hot Collector & Leeward Shoulder Vent Baseline (25 Dec 2026, 2:23 PM AEDT — Craig Hoenderop)

**Purpose of this subsection (written for the next engineer):** to explain, in plain English, how the aft hot collector connects to the cooling tubes, wraps around the belly, and vents at the leeward shoulders, **with no internal hull piping**. Locked by Craig Hoenderop on 25 Dec 2026 at 2:23 PM AEDT ("Yes, please", with the instruction that it be documented for the next engineer). Figures are Tsiolkovsky's shop-floor spec (relayed 25 Dec 2026); no calculation file for them was found on the box, so the arithmetic checks below were done by hand.

#### 16.11.1 The gas path in one paragraph

Cold liquid nitrogen enters each `Ø10.0 × 0.7 mm` `316H` cooling tube at the forward 6-barrel cold header, boils and heats up as it runs aft along the tube, and leaves the aft end of the tube as hot nitrogen gas at about `527 °C` (`800 K`). At the aft end, the tube does **not** go into the first barrel. All `1,346` tubes run straight **underneath** the 8 side-by-side collector barrels, and **every 8th tube turns up `90°`** into the bottom of its own barrel (barrel #1, #2, … #8). Each of the 8 barrels therefore carries an equal one-eighth of the hot gas. The 8 barrels lie flat, side by side, on the **outside** of the curved windward belly and follow that curve around the `180°` belly from one side of the ship to the other. At each end, the barrel simply stops in open air at the **leeward shoulder** (port `90°` and starboard `270°`), where its own perforated tip lets the hot gas out, pointing away from the hull. **Nothing passes through the hull skin and there are no exhaust pipes inside the ship.** Tube size, barrel count and the `527 °C` (`800 K`) exit are the recorded baseline (`527 °C` `DERIVED`). **Rev 1.8:** the `90°` upward turn into the barrel bottom is withdrawn; the locked Rev 1.8 entry is a `63°` (`63.4°`) `R = 25 mm` bend into the lower-front quadrant at `φ = 25°` forward of bottom dead centre (Section 1A.2).

Why the leeward shoulder looks confusing on the ship render: from the leeward side you see only the top of the hull, so the belly and the collectors wrapping around the underside are hidden. The vents visible along the left and right shoulders are the open outer ends of the collector barrels coming up around the outside curve of the belly. A flat plan-view drawing of Tile 21 makes the shoulder edge look like the bottom of the ship; on the real `Ø9.0 m` hull (`PUBLISHED`) that edge is the side shoulder.

#### 16.11.2 Why "all tubes into Barrel #1 + cross-ports" FAILED

| Check | Result | Label |
|---|---|---|
| Weld access | All `1,346` `Ø10.0 mm` tubes (`10.5 mm` pitch, `0.5 mm` gap) entering Barrel #1 leaves **zero TIG weld access** | `FAIL` `DERIVED` |
| Cross-flow load | Forces `7/8` of the `800 K` (`527 °C`) `N₂` (`18.57 kg/s` at `1.33×`) to travel sideways from Barrel #1 into Barrel #2 and onward | `DERIVED` |
| Cross-port choking | `ID 50 mm` ports at `350 mm` pitch choke: `M = 1.30`, `Δp = 1.33 bar` | `FAIL`; `DERIVED` |
| Cross-ports sized to hold `Δp = 0.15 bar` | Needs `47 × ID 80 mm` saddle welds per barrel-to-barrel gap = **`1,316` giant saddle welds ship-wide** | `FAIL`; `DERIVED` |

#### 16.11.3 Tube-to-barrel tie-in: Direct 1-in-8 Staggered Underside Tie-In (locked 2:23 PM AEDT; Rev 1.8: `90°` bottom-entry `PASS` withdrawn; locked `φ = 25°` entry)

| Item | Value | Label |
|---|---|---|
| Tube path | All `1,346` bare `Ø10.0 mm` cooling tubes pass **directly underneath** the 8 `OD 145 / ID 141 × 2.0 mm` `316H` barrels, on top of the `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade, Rev 1.9) | `PASS` `DERIVED` |
| Tube height | Under the collector, tubes at `z = 10.5–20.5 mm`, giving **`2.0 mm` clearance** under the barrel bottom `Z_BOT = 22.5 mm`. **Rev 1.8 (S4, locked baseline):** this `20.5 mm` crown is the position after the tubes jog down **`10.0 mm`** off the T-slot bars onto the bare `10.5 mm` board. The open bare-tube field crown is `30.5 mm` (`10.5 mm` board + `10.0 mm` T-slot bar + `10.0 mm` tube, centreline `25.5 mm`) (`DERIVED`, Section 1A.2) | `DERIVED` |
| Tie-in | **Every 8th tube** was drawn as a simple `90°` upward stub bend (`R = 25 mm`) into a **bottom-side collared TIG port** on its assigned barrel (#1 through #8). **Rev 1.8:** at the stepped-down centreline `z_c = 15.5 mm`, only `7.0 mm` of rise is available (`22.5 − 15.5 mm`), and an `R = 25 mm` bend reaches the barrel bottom at `43.9°` (`DERIVED`). The Rev 1.7 `PASS` stays withdrawn. A full `90°` bottom-dead-centre bend would force `+18.0 mm` barrel lift, to `Z_BOT = 40.5 mm`, protrusion `155.0 mm`, `+0.206 m` ramp run each (`DERIVED`). **Locked Rev 1.8 baseline:** enter the lower-front quadrant at `φ = 25°` forward of bottom dead centre (`z_surf = 29.3 mm`, `dz = 13.8 mm`) with a `63°` (`63.4°`) `R = 25 mm` bend, within `1.6°` of normal, zero barrel lift, protrusion stays `137.0 mm`, `0 kg` ramp penalty (`DERIVED`, Section 1A.2) | `90°` bottom entry `FAIL` as drawn; locked `φ = 25°` entry |
| Tubes per barrel | **`168` tubes per barrel** at **`84.0 mm`** centre-to-centre pitch (`8 × 10.5 mm`), giving **`74.0 mm` clear TIG torch access** between every stub | `DERIVED` |
| Flow split | Every barrel gets an equal **`1/8th`** of the flow: **`2.65 kg/s`** per barrel in total, **`1.33 kg/s`** to each shoulder end, at Hot Table `1.33×` | `DERIVED` |
| Cross-flow / cross-ports | **Zero** bulk cross-flow between barrels; **zero** cross-port saddle welds | `PASS` |

Arithmetic check: `1,346 / 8 = 168.25`, so `168` per barrel accounts for `1,344` tubes. How the remaining `2` tubes are assigned is `UNKNOWN`.

#### 16.11.4 External routing and support (zero internal hull piping)

| Item | Value | Label |
|---|---|---|
| Route | The 8 barrels wrap **externally** around the `180°` curved windward belly | Working baseline |
| Barrel joints | Barrels spliced in shop-friendly **`~2.4 m` lengths** by simple orbital-TIG butt welds | Working baseline |
| Support | Held side by side in **slotted `316H` comb-saddle clamp frames every `750 mm`**, bolted to the **twin Alloy 718 sliding tracks** | Working baseline |
| Thermal growth | Tracks allow **`215 mm`** axial thermal-growth stroke | `DERIVED` |
| Ends | Barrels terminate directly in open air at the **port (`90°`) and starboard (`270°`) leeward shoulders** | Working baseline |
| Hull penetrations | **Zero** internal hull penetrations; **zero** internal exhaust pipes | `PASS` |

#### 16.11.5 LOCKED leeward shoulder vent: Direct 8 Perforated Barrel Vent Tips (deletes `554 kg` stayed shoulder end boxes; `−546 kg` net dry-mass saving, `DERIVED`)

**Why not one screen per shoulder:** direct turbulent impingement of `527 °C` (`800 K`) `N₂` recovers to about `464 °C`, which is **above** the `425 °C` `304L` hull limit (`DERIVED`). A `360°` perforated screen right beside the hull would scorch the adjacent skin. Because all 8 barrels already carry equal flow, the 8 stayed shoulder end boxes (`554 kg`) and the single `ID 400 mm` screens are **deleted**. Each barrel ends in its own tip, with the holes only on the outward side.

| Item | Value | Label |
|---|---|---|
| Tip | Each `ID 141 mm` barrel terminates at the leeward shoulder in its own **`t = 3.0 mm` `316H` perforated vent tip** | `PASS` `DERIVED` |
| Holes | `Ø10.0 mm` holes on `14.0 mm` `60°` staggered pitch | `DERIVED` |
| Sectors | **Solid unperforated `140°` hull-facing sector** + **`220°` outward active sector** | `PASS` (keeps hot gas off the hull side) `DERIVED` |
| Perforated length per tip | **`202 mm` nominal / `403 mm` at `2×` blockage** | `DERIVED` |
| Hoop stress | At `4×` centre pressure: **`25.7 MPa`** vs **`63.5 MPa`** allowable, **`SF = 2.47`** | `PASS`; `DERIVED` |
| Tip count | `4` collectors × `2` shoulder ends × `8` barrels = **`64` tips** | `DERIVED` |
| Tip mass, all `64` tips | **`99 kg` nominal (`198 kg` at `2×`)** | `DERIVED` |
| Replaced hardware | Stayed end boxes + `ID 400 mm` screens: **`645–735 kg`** | `DERIVED` |
| Net dry-mass saving | **`−546 kg`** nominal (`−537 kg` at `2×`) | `DERIVED` |

Arithmetic check: `645 − 99 = 546 kg`; `735 − 198 = 537 kg`. `554 + 90.6 = 644.6 kg` (nominal `5.0 mm` screens) and `554 + 181.3 = 735.3 kg` (`2×` blockage screens), matching the `645–735 kg` range (`DERIVED`).

**Superseded by this lock:** the `8`-into-`1` stayed hot shoulder end boxes (`+554 kg`), the single `ID 400 mm` perforated shoulder screens, and the `5.0 mm` screen wall selection of 12:49 PM AEDT (that wall applied to the `ID 400 mm` screen). The earlier Tile 21 Detail B drawing showed 8 individual perforated barrel tips, which matches this locked layout; it did not show the tube tie-ins into barrels #2–#8, which Section 16.11.3 now defines. The `554 kg` box mass is `DERIVED`.

#### 16.11.6 Updated net mass delta (`DERIVED`)

| Item | Δ mass (kg) |
|---|---:|
| Previous net vs removed `3,830 kg` corrugated sheet (bare, incl. 6-barrel header `+93.5 kg`, incl. `+554 kg` end boxes, excl. vent screens) | +3,244.5 `DERIVED` |
| Delete 8 stayed shoulder end boxes | −554 |
| Add 64 direct perforated barrel vent tips (nominal) | +99 |
| **Updated net, nominal tips** | **+2,789.5 (+2.79 t)** `DERIVED` |
| Same, tips at `2×` blockage (`198 kg`) | +2,888.5 (+2.89 t) `DERIVED` |

Aero package: `7,074.5 − 554 + 99 = 6,619.5 kg` nominal (`6,718.5 kg` at `2×`). With `20 mm` ramp board: net `3,920.5 − 554 + 99 = +3,465.5 kg` nominal (`+3,564.5 kg` at `2×`). The vent tips are now **included** in the net; the old `90.6–181.3 kg` `ID 400 mm` screen mass is no longer added. Still excluded: jumper ferrules / bosses (`UNKNOWN`).

#### 16.11.7 Rejected alternative: aft engine-bay exhaust duct (`FAIL`)

| Check | Result | Label |
|---|---|---|
| Peak choked vent thrust | `73.0 kN` (`7.44 tf`) upper bound at `80.87 kg/s`, `1.33×` Hot Table; `27.7 kN` (`2.82 tf`) at `30.65 kg/s`, `1.0×` Record. Negligible: about `0.05 g` on a `~150 t` Ship. **Rev 1.8 (S15):** scaled to the Rev 1.7 flow `84.89 kg/s` (Hot Table 1.33×) at the same exit velocity, `73.0 × 84.89 / 80.87 = 76.6 kN` (`7.81 tf`), still about `0.05 g` on `~150 t` (`DERIVED` by scaling, `ASSUMED` exit velocity unchanged). The `26–30 kN` peak in Section 4 is the Rev 1.4 figure on the open aft vent and a different flow basis; it is history | `DERIVED` |
| Ducting needed | Carrying `192 m³/s` of low-density (`0.421 kg/m³`) `527 °C` `N₂` at `1 bar` down `~25–28 m` to the engine bay needs an `ID 1.0–1.3 m` single pipe, or twin `ID 0.73–0.90 m` × `28 m` `316H` trunks | `DERIVED` |
| Duct mass | `2.54–3.13 t` bare, before `~250 mm` thermal-expansion bellows, lagging and aero fairings | `FAIL`; `DERIVED` |

#### 16.11.8 Open item

- **3D hypersonic leeward wake recirculation** of hot `N₂` back onto the `304L` leeward skin or the `167° / 193°` raceways: **`UNKNOWN`**, pending external Mach 20+ 3D CFD/DSMC. It cannot be run on the local 8-core / 15 GB workstation.

---

### 16.12 Ship 39 (Starship V3) nosecone tile-boundary correction (25 Dec 2026, not locked)

**Source:** Ship 39 (Starship V3) leeward photo supplied by Craig Hoenderop on 25 Dec 2026, with his direction: "The tile boundary up around the nose cone comes up around the back of the windward side on Ship 39 — update the tile map and any Ship Station docs with that correction." Tile-map record: Ship Station V3 tile boundary map, S39 correction note (25 Dec 2026).

| Region | Ship 39 (Starship V3) tile boundary, as seen on the leeward photo | Label |
|---|---|---|
| Nosecone tip / upper nosecone | Black TPS tiles wrap completely around the nosecone tip onto the leeward (back) side: a full-wrap tiled nose cap | Photo observation |
| Forward-flap hinge fairings | The tiled nose cap sweeps down around the forward-flap hinge fairings on both sides | Photo observation |
| Forward flaps, leeward faces | Bare stainless steel | Photo observation |
| Main barrel below the nosecone shoulder | The windward/leeward tile boundary runs straight down both flanks; the leeward barrel face is bare stainless steel | Photo observation |
| Aft flaps and aft-flap hinge fairings | Tiled | Photo observation |

No station, clock angle or area for the nose-cap boundary is measured from the photo in this note; those values are `UNKNOWN` until measured.

**Implication for active-cooling / TPS coverage geometry:** This edit updates the geometric boundary note only. No thermal-zone area, cooled-area, mass or LN₂ figure is recomputed. Two existing statements bear on the nosecone and should be re-checked against this boundary before publication:

- Section 1 (Rev 1.6 history): "The nose cone is counted in the windward share (the area split is `ASSUMED`)." A full-wrap tiled nose cap puts tiled area on the leeward side of the nosecone tip, so the nose-cone share of the windward/leeward split (Section 13 item 14, `UNKNOWN`) should be re-checked.
- Section 2 table: the `519.7 m²` V4 windward area (`DERIVED`: 265.2 m² F-a′ + 254.5 m² +18 m barrel).

Whether either figure includes nosecone area, and whether the nosecone is inside the active-cooled run, is not established in this edit: `UNKNOWN`. **Flag for Allen:** re-check the thermal-zone area figures and the nose-cone windward area split against the Ship 39 full-wrap nose cap. No corrected number is given here.

**Visuals (Rev 1.8 update, S8):** The Rev 1.7 text said the renders were not changed by this edit. That is out of date. After the Rev 1.7 record was saved (5:05 PM AEDT), the three Ship V3 renders were redone to the S39 wrap: the leeward hero and the windward orbital view at 5:24 PM AEDT, and the leeward orbital view at 5:27 PM AEDT, on 25 Dec 2026. Viewed on 26 Dec 2026: the tiled cap wraps the nose onto the leeward side, and the leeward flap faces and leeward barrel are drawn bare. The leeward aft edge of the cap is at `49.05 m` (`ASSUMED`, matched by eye to the S39 photo). The three renders are embedded in Section 1A.3. The windward zoom crop (`15:44` AEDT) was not regenerated and is pre-S39; it is not used. The S39 tile-map correction note still describes the pre-S39 renders and needs the same update.


---

### 16.13 Flight 16 coolant closure and descent soak (25 Dec 2026 cross-check; added in Rev 1.8, S2 / S21)

Source: internal Flight 16 Ship 43 reentry cross-check against Rev 1.7 (Allen, Thermal Studies, 25 Dec 2026). Method: Flight 16 telemetry, US Standard Atmosphere 1976, Sutton-Graves heating (k = `1.7415e-4` SI, `PUBLISHED`), nose radius `4.5 m` (`ASSUMED`), belly flux `0.50 ×` stagnation (`ASSUMED`). LN₂ effective enthalpy `0.969 MJ/kg`, `77.4 K` to `800 K` (`DERIVED`).

**Area and control mode matter.** Most of the cross-check was run on the older `494.9 m²` 7-zone tube area. The Rev 1.7 tubes cover `519.4 m²`, and the V4 windward barrel area is `519.7 m²` (both `DERIVED`). Results are given on both areas where available.

| Coolant | Result | Verdict | Label |
|---|---|---|---|
| **LN₂** | Stands as the coolant. Inert: no fire and no coking issue. Mass depends on area and control mode (next table) | **Stands** | `DERIVED` |
| **LCH₄** | Mass PASS and flow PASS; hull as LN₂. Coking **FAIL** on `316H` walls (wall hold `617–870 °C`). Leeward-wake fire kill-gate: shoulder-tip sonic exit pressure `5.1–17.2 kPa`, at or above the `~4–7 kPa` low-pressure flammability band | **HARD KILL** (not cleared) | `DERIVED` |
| **LOX** | Hot oxygen in `316H` tubes at `600–870 °C` raises an oxidation concern. No LOX coolant calculation is on record, so this kill rests on that stated concern | **HARD KILL** | `ASSUMED` basis; calculation `UNKNOWN` |
| **He** | Coolant mass PASS against the Rev 1.7 `27.32 t` capacity, and against the locked Rev 1.8 `28.68 t` capacity. Storage FAIL: ambient high-pressure vessels `240–433 m³` and `21–53 t` dry; cryogenic vessels `71–128 m³` and `6–16 t` dry. Cold barrels choke at a `10–30 bar` He feed. Fire and coking PASS | **FAIL** | `DERIVED` |
| **CO₂** | Effective enthalpy `0.877 MJ/kg`. Mass FAIL against the Rev 1.7 `27.32 t` capacity and against the locked Rev 1.8 `28.68 t` capacity in Mode A (`28.99 t` at 1.0×, `49.72 t` at 1.33×) | **FAIL** | `DERIVED` |

**LN₂ on Flight 16, by area and control mode** (bare close-packed tube areal mass `15.39 kg/m²`, `DERIVED`; start `134 °C`; all `DERIVED`):

| Case | Control mode | LN₂ on `494.9 m²` | LN₂ on `519.7 m²` | Against locked Rev 1.8 `28.68 t` usable (`DERIVED`); Rev 1.7 `27.32 t` comparison kept in the note |
|---|---|---:|---:|---|
| 1.0× | Mode A, average-wall hold, ±30 s window | `26.25 t` | `27.57 t` | PASS on both against `28.68 t`. Rev 1.7 history: PASS on `494.9 m²`; FAIL on `519.7 m²` against `27.32 t` (S21) `DERIVED` |
| 1.0× | Mode A, windward-180 wall hold, ±30 s window | `21.10 t` | `22.15 t` | PASS on both `DERIVED` |
| 1.0× | Mode B, setpoint `845 °C` | `11.85 t` | `12.44 t` | PASS on both `DERIVED` |
| 1.0× | Mode B, setpoint `870 °C` | `9.46 t` | `9.94 t` | PASS on both `DERIVED` |
| 1.33× | Mode A, average-wall hold, ±30 s window | `45.02 t` | `47.28 t` | FAIL on both `DERIVED` |
| 1.33× | Mode A, windward-180 wall hold, ±30 s window | `37.85 t` | `39.75 t` | FAIL on both `DERIVED` |
| 1.33× | Mode B, setpoint `845 °C` | `25.93 t` | `27.23 t` | PASS on both, narrow on `519.7 m²` `DERIVED` |
| 1.33× | Mode B, setpoint `870 °C` | `22.85 t` | `24.00 t` | PASS on both `DERIVED` |

Mode A: the tube floats uncooled in the flow window, held at the hot-outlet wall. Mode B: LN₂ removes only the heat above the setpoint. "LN₂ stands" is a coolant choice. Against the locked Rev 1.8 `28.68 t` usable capacity, the 1.0× Mode A average-wall case on `519.7 m²` (`27.57 t`) fits. The 1.33× Mode A cases still fail on both areas. Rev 1.7 history: against `27.32 t`, the 1.0× Mode A average-wall case on `519.7 m²` did not fit. Whether the `845 °C` setpoint rule (25 K margin) applies to the LN₂ tubes is `UNKNOWN` in this paper, which gates on `870 °C`. The locked LN₂ baseline is Option A in Section 1A.1.

**Descent / post-entry soak.** In the Flight 16 runs the hull post foot peaks at about `25–27 min` and the acreage at about `37–38 min`, after the LN₂ flow window ends. With LN₂ flowing, the post foot stays under `425 °C` in the Mode A cases listed (for example `402.0 °C` at `26.4 min`, 1.0× Mode A average-wall ±30 s, `DERIVED`). With no LN₂ at all, the post foot reaches `489.7 °C` at `23.6 min` (1.0×) and `533.9 °C` at `23.6 min` (1.33×), **FAIL** against `425 °C` (`DERIVED`). Post-entry soak beyond `1,200 s`, landing or catch soak, and post-shutoff backflow stay `UNKNOWN` (Section 17).

---

## 17. Ship Station: open engineering audit items (`UNKNOWN`)

1. 6-barrel `OD 30.5 mm` flush cold header: flow area, axial width, hoop stress and bare-barrel mass now computed (Section 16.4). Still `UNKNOWN`: jumper ferrule / boss exact mass; cold end-manifold resized mass for 6 barrels; `BNi` vacuum-braze cryogenic `77 K` fatigue qualification on `316H`; exact circumferential sliding-clip pitch. Bare-tube crown used in the 3D CAD stack-up: `30.5 mm`. *Rev 1.8 (S4):* `30.5 mm` is the open-field crown. Under the collector the tubes step down `10.0 mm` to a `20.5 mm` crown (`DERIVED`, Section 1A.2), locked Rev 1.8 baseline.
2. Ramp-toe sliding lap over the `215 mm` stroke; ramp outer-skin erosion and attachment. (`UNKNOWN`, open item)
3. Ceramic shoe bearing allowable at `1.09 MPa`. (`UNKNOWN`, open item)
4. Leeward shoulder packaging length for end boxes and `0.347 / 0.695 m` screens. *(End boxes and `ID 400 mm` screens deleted 2:23 PM AEDT; repackage check now applies to the `202 mm` / `403 mm` direct barrel vent tips — Section 16.11.)* (`UNKNOWN`, open item)
5. Boundary-layer state and transition at the multi-barrel collector and ramps (needs CFD).
6. Post-entry soak beyond `1,200 s`; board conductivity above `800 °C`. Descent, landing and catch soak: `UNKNOWN` (Section 16.13).
7. Circumferential expansion joints at collector / cradle; inter-zone axial gaps.
8. Screen discharge coefficient (bench), ligament fatigue.
9. Retention detail sizing: segments per ring, T-lug / pad / slot dimensions, tolerance stack-up.
10. Forced-flow dryout CHF and density-wave instability in the `ID 8.6 mm` tubes. (`UNKNOWN`, open item)
11. Rev 1.6 open items not closed on 25 Dec 2026 remain open (Section 13), except those superseded by Section 16.
12. Ramp local-heating multipliers (`1.047×` laminar / `1.075×` turbulent) rechecked on the `1.566 m` `5°` ramp (`UNKNOWN`).
13. 3D hypersonic leeward wake recirculation of hot `N₂` back onto the `304L` leeward skin or `167° / 193°` raceways: `UNKNOWN`, pending external Mach 20+ 3D CFD/DSMC (Section 16.11).
14. Assignment of the `2` tubes left over from `1,346 / 8 = 168.25` in the 1-in-8 tie-in: `UNKNOWN` (Section 16.11).
15. Ship 39 nosecone tile boundary (Section 16.12): nose-cap boundary station, clock extent and area `UNKNOWN` (not measured from the photo); thermal-zone area figures (`519.7 m²` V4 windward area) and the nose-cone windward area split to be re-checked against the full-wrap tiled nose cap — flagged for Allen.
16. **Rev 1.8 locked:** S1 Option A. Split B1 usable LN₂ **`28.68 t`**, dry **`9,244.0 kg`**, wet **`38.882 t`**, closing `84.89 kg/s × 5.63 min` with purely passive chokes. Option B (`27.32 t` + active throttling, `UNKNOWN`) is the discarded alternative (Section 1A.1). Axial fit of the `+239 mm` pocket tanks remains `UNKNOWN`.
17. **Rev 1.8:** crown stack resolved (S4): open-field crown `30.5 mm`; `10.0 mm` step-down under the collector to a `20.5 mm` crown (`DERIVED`). Tube-to-barrel `90°` bottom-entry `PASS` stays withdrawn (S3). Locked Rev 1.8 entry: `φ = 25°` with a `63°` (`63.4°`) `R = 25 mm` bend, zero barrel lift, protrusion `137.0 mm` (Section 1A.2).
18. **Rev 1.8:** `ID 65 mm` header baseline `200.6 kg` (4 headers) vs `190.0 kg`: difference `UNKNOWN` (Section 16.4).

---

- **Rev 1.9 (open engineering items):** nano-microporous board post-foot recheck, CD-pin weld-foot check, pin pull-through / bearing / acoustic coupon tests, facing and moisture-barrier check, pin and cap mass (`UNKNOWN`). See Section 10.1A.

## 18. Ship Station: render index (chronological, earliest first; Ship Station visuals only)

Times are AEDT. Rev 1.8 lists files by name only; private box paths are removed. No Booster Station visual is listed. "Not embedded" means the image is kept as a record but is not placed in this paper.

| # | Date / time (AEDT) | Visual | File | Status against the Rev 1.8 baseline |
|---|---|---|---|---|
| 1 | 16 Dec 2026 | Ship Station active cooling X cutaway, Rev 6 3D CAD (Figure 1 of Rev 1.6) | `ship_station_active_cooling_x_r6_2160x2700.png` | Historical; predates corrugated-sheet removal; not embedded |
| 2 | 21 Dec 2026 | Corrugated sectional panel and stepped post sketches | sketches | Historical |
| 3 | 24 Dec 2026 1:25 PM | Ship Station Rev 1.3 overview, pass 1 | `ship_station_rev13_p1_2560x1440.png` | Historical |
| 4 | 24 Dec 2026 1:28 PM | Ship Station Tile 21 collector CAD, pass 1 | `ship_station_tile21_collector_cad.png` | Historical |
| 5 | 24 Dec 2026 1:43 PM | Ship Station Rev 1.3 overview, pass 2 | `ship_station_rev13_p2_2560x1440.png` | Historical |
| 6 | 24 Dec 2026 2:18 PM | Ship Station Rev 1.3 overview, pass 3 | `ship_station_rev13_p3_2560x1440.png` | Historical |
| 7 | 24 Dec 2026 3:13 PM | Ship Station Rev 1.3 overview cutaway, pass 4 (GitHub render 01) | `ship_station_rev13_p4_2560x1440.png` | Historical; live GitHub render prints a personal name |
| 8 | 24 Dec 2026 3:23 PM | Ship Station Tile 21 collector and shoulder duct cutaway, pass 2 (GitHub render 02) | `ship_station_tile21_collector_cad_p2.png` | Superseded geometry; live render prints trade names and a personal name, no CONCEPT line |
| 9 | 24 Dec 2026 4:39 PM | Ship Station Tile 21 warmed N₂ gas exit path (GitHub render 03) | `ship_station_tile21_gas_exit_cad.png` | Superseded geometry; live render prints a personal name, no CONCEPT line |
| 10 | 24 Dec 2026 4:44 PM | Ship Station Tile 21 welded cold inlet chokes (GitHub render 04) | `ship_station_tile21_chokes_cad.png` | Choke concept kept; live render prints a personal name |
| 11 | 25 Dec 2026 9:54–9:55 AM | Ship Station Tile 21 sliding bracket 3D and schematic | bracket set | Single-rail bracket; superseded by twin tracks |
| 12 | 25 Dec 2026 9:58–10:02 AM | Ship Station Tile 21 comb rail close-up, zone view, schematic | comb-rail set | Scalloped comb rail; superseded by flat-top T-slot bar |
| 13 | 25 Dec 2026 10:23–10:28 AM | Ship Station Tile 21 rear lug close-up and cutaway | rear-lug set | Rear sliding lug concept kept |
| 14 | 25 Dec 2026 10:48 AM | Ship Station Tile 21 segmented T-slot close-up | `03_ship_station_tile21_segmented_tslot_closeup.png` | Segmented T-slot kept |
| 15 | 25 Dec 2026 10:48 AM | Ship Station Tile 21 collector vent close-up and schematic | `01_ship_station_tile21_collector_vent_closeup.png`, `02_…schematic.png` | Single round collector; superseded geometry |
| 16 | 25 Dec 2026 11:07–11:18 AM | Ship Station Tile 21 tube 45° vents close-up and schematic | `03_ship_station_tile21_tube_45deg_vents_closeup.png`, `04_…schematic.png` | Discarded tube-side jet trade; paper record only |
| 17 | 25 Dec 2026 1:04 PM | Ship Station Tile 21 assembly 3D cutaway, multi-barrel collector, standoffs and shoulder vent | `01_ship_station_tile21_collector_standoff_vent_3d.png` | Finished. Not embedded: prints a personal name, no CONCEPT line; shows the 4-barrel `OD 36.5 mm` header and `ID 400 mm` shoulder screen, both superseded (historical dimensions) |
| 18 | 25 Dec 2026 1:04 PM | Ship Station Tile 21 assembly schematic, multi-barrel collector, standoffs and shoulder vent | `02_ship_station_tile21_collector_standoff_vent_schematic.png` | Finished. Not embedded: prints a personal name; superseded header and screen |
| 19 | 25 Dec 2026 1:24 PM | Ship Station Tile 21 assembly schematic v2 | `02_ship_station_tile21_collector_standoff_vent_schematic_v2.png` | Finished. Not embedded: prints a personal name; shows the 4-barrel header |
| 20 | 25 Dec 2026 1:47 PM | Ship Station S1: V3 leeward 180° port alignment | `01_ship_station_s1_v3_leeward_port_alignment.png` | Current geometry. Not embedded: prints a personal name, no CONCEPT line (S11) |
| 21 | 25 Dec 2026 2:03 PM | Ship Station V3 leeward hero, first issue (locked 2:05 PM) | archived copy of `ship_station_v3_leeward_rev17_2560x1440.png` | Superseded by rows 26–28; the 2:05 PM lock no longer points to the current image (S9) |
| 22 | 25 Dec 2026 2:12 PM | Ship Station Tile 21 unobstructed plan view, 6-barrel flush header, and Detail A close-up | `03_ship_station_tile21_plan_view_no_ramps_6barrel_flush.png`, `03_ship_station_tile21_detail_A_6barrel_cold_header_closeup.png` | Finished. Not embedded: prints a personal name; shows the `ID 400 mm` shoulder screen, superseded (historical dimension) |
| 23 | 25 Dec 2026 2:29 PM | Ship Station V3 leeward orbital view, first issue | archived copy of `ship_station_v3_leeward_orbit_x_2560x1440.png` | Superseded by row 28 |
| 24 | 25 Dec 2026 3:03 PM | Ship Station Tile 21 curved hull orientation and shoulder vent | `04_ship_station_tile21_curved_hull_orientation.png` | Finished; no personal name; CONCEPT line present. Not embedded: its side cutaway draws the `90°` stub bend as fitting; that `PASS` is withdrawn (S3). The locked Rev 1.8 entry is `φ = 25°` with a `63°` bend |
| 25 | 25 Dec 2026 3:44 PM | Ship Station V3 windward orbital zoom crop | `ship_station_v3_windward_orbit_x_ZOOM.png` | Pre-S39, cropped text; not used |
| 26 | 25 Dec 2026 5:24 PM | Ship Station — Starship V3 leeward (180°) hero, S39 nose cap and barrel tips | `renders/01_ship_station_v3_leeward_hero_s39_2560x1440.png` | **Embedded, Figure 1.** No personal name; CONCEPT line present; docking housings labelled "female sockets" (S10) |
| 27 | 25 Dec 2026 5:24 PM | Ship Station — Starship V3 windward orbital view, S39 nose cap | `renders/02_ship_station_v3_windward_orbit_x_s39_2560x1440.png` | **Embedded, Figure 2.** No personal name; CONCEPT line present |
| 28 | 25 Dec 2026 5:27 PM | Ship Station — Starship V3 leeward orbital view, S39 nose cap | `renders/03_ship_station_v3_leeward_orbit_x_s39_2560x1440.png` | **Embedded, Figure 3.** No personal name; CONCEPT line present |
| 29 | 26 Dec 2026 2:17 PM | Ship Station Rev 1.9 Tile 21 collector CAD, pass 2, brand-cleaned (rigid nano-microporous board, recessed CD pins, ceramic caps) | `renders/29_ship_station_rev19_collector_cad_p2.png` | **Embedded, Figure 4 (Section 10.1A).** New file; the historical GitHub render `02_ship_station_tile21_collector_cad_p2.png` (row 8) is kept unchanged. No personal name; CONCEPT line present. Signed off by Craig Hoenderop, 26 Dec 2026 |
| 30 | 26 Dec 2026 2:17 PM | Ship Station Rev 1.9 windward stack and board-pin cross-section schematic (board, CD pins, ceramic caps) | `renders/30_ship_station_rev19_windward_stack_cross_section.png` | **Embedded, Figure 5 (Section 10.1A).** No personal name; CONCEPT line present. Signed off by Craig Hoenderop, 26 Dec 2026 |

- **Rev 1.7 (25 Dec 2026, AEDT):** (opening list superseded in part, see the updates below) 25 Dec 2026 Tile 21 working baseline added in Section 16 (corrugated sheet removed, bare close-packed tubes, 4 zones, Split B1 tanks at 10.0 bar, Cv 80 + Cv 8 valves, segmented T-slot retention, 4-barrel flush cold header, 8-barrel collector with 5° refractory-clad ramps, twin tracks, leeward shoulder end vents with perforated vent screen); discarded trades (Section 16.9); open items (Section 17); chronological Ship Station render index (Section 18); brand names replaced by generic classes. Vent screen wall locked at `5.0 mm` conservative (Craig Hoenderop, 25 Dec 2026, 12:49 PM AEDT); `3.0 mm` kept as lightweight sensitivity only. Not locked at that date. **Update (25 Dec 2026, 1:24 PM AEDT, "Keep 'em both flush", Craig Hoenderop):** forward cold supply header switched to 6 side-by-side `OD 30.5 mm` (`ID 26.5 mm`, `2.0 mm` wall) barrels, strictly flush (`Z = 0` to `30.5 mm`), replacing the 4-barrel `OD 36.5 mm` header that sat `6.0 mm` inside the `304L` hull skin; aft hot collector and `5°` flush ramps locked at the 3D CAD minimum, `137.0 mm` proud / `1.566 m` run (`134.5 mm` / `1.537 m` at the tightest bracket floor); ramp mass `3,801 kg`, aero package `6,981 kg`, net `+3,151 kg` (`+3.15 t`) vs the removed `3,830 kg` corrugated sheet, plus `90.6–181.3 kg` vent screens; 6-barrel header mass delta `UNKNOWN`.  **Update (25 Dec 2026, Tsiolkovsky 6-barrel figures, folded in on Craig Hoenderop's 1:52 PM AEDT direction):** 6-barrel flow area `3,309 mm²` (`99.7%` of `3,318 mm²`), axial width `183 mm` touching (`~210 mm` with `5 mm` ferrule gap), hoop stress `6.62 / 26.5 MPa` at `10 bar` / `4×`, bare barrel mass `484.8 kg` (`+93.5 kg` over 4-barrel); net **`+3,244.5 kg` (`+3.24 t`)** bare, excluding ferrules / bosses and vent screens. Fabrication baseline: vacuum-brazed `316H` barrel-and-ferrule segments (Section 16.4). Ship Station S1 V3 leeward schematic referenced (Section 16.10, Section 18). 

- **Update (25 Dec 2026, 2:23 PM AEDT, locked by Craig Hoenderop):** Aft hot collector tie-in and leeward shoulder vent baseline added (Section 16.11): Direct 1-in-8 Staggered Underside Tie-In; external belly routing with zero internal hull piping; Direct 8 Perforated Barrel Vent Tips (`64` tips, `99 kg` nominal); stayed end boxes (`554 kg`) and `ID 400 mm` screens deleted; engine-bay duct `FAIL`; wake recirculation `UNKNOWN`. Mass table (Section 16.8) updated to net **`+2,789.5 kg` (`+2.79 t`)**. 

- **Update (25 Dec 2026, ~5:04 PM AEDT, Craig Hoenderop, Ship 39 leeward photo):** Nosecone tile-boundary correction added (Section 16.12, revision note, Section 1 Rev 1.7 status line, Section 17 item 15): full-wrap tiled nose cap onto the leeward side, sweeping down around the forward-flap hinge fairings; forward-flap leeward faces bare stainless steel; leeward barrel face bare stainless steel; aft flaps and aft-flap hinge fairings tiled. Geometric note only; no area, mass or LN₂ figure changed; thermal-zone area re-check flagged for Allen. 

- **Rev 1.8 (26 Dec 2026, AEDT):** Corrects the Rev 1.7 record against the overnight audit of 25 Dec 2026 (S1–S22). S1 locked to Option A: Split B1 `28.68 t` usable, `9,244.0 kg` dry, `38.882 t` wet. Option B kept only as the discarded alternative (Section 1A.1). Flight 16 coolant closure and descent-soak note added (Section 16.13). Tube-to-barrel `90°` bend `PASS` withdrawn. Crown stack resolved: open-field `30.5 mm`, with a `10.0 mm` step-down under the collector. Locked `φ = 25°` / `63°` entry (Section 1A.2). S1, S3 and S4 locked by Craig Hoenderop's "fix all" on 26 Dec 2026. Vent wording unified to 8 stations, 64 tips. Baseline statements added (reentry angle unchanged, no composite pressure vessels, female sockets). Section 1 rewritten around the Section 16 design. Three S39 renders embedded, earliest first; render index updated. Personal name removed from the header; CONCEPT line added under the title; private box paths removed; `CONDITIONAL` / `TIGHT` replaced. Published 26 Dec 2026 (AEDT) on `Craignut/Starship-Active-Cooling`, signed off by Craig Hoenderop. S1 Option A, S3 and S4 are locked.

- **Rev 1.9 (26 Dec 2026, AEDT):** Published on GitHub (`Craignut/Starship-Active-Cooling`), 26 Dec 2026 — signed off by Craig Hoenderop. Windward hull-side board specified as the `10.5 mm` rigid `100%` inorganic nano-microporous refractory board (`1200 °C` grade), retained by CD stud-welded `Ø3.5–4.0 mm` `316L` pins (`ASSUMED` screening basis) with `Ø20–25 mm` ceramic caps (Section 10.1A). Governing acreage peak `231.2 °C` at `400 kg/m³`, `7.2 °C` cooler than Rev 1.8 `238.4 °C`. Nominal board mass `2,159.6 kg` net, `0.0 kg` delta against Rev 1.8. Final polish and clean-wording audit on 26 Dec 2026: pin screening basis stated, figure slots added for the brand-cleaned collector CAD and the new Rev 1.9 cross-section schematic. Both Rev 1.9 Blender schematics signed off by Craig Hoenderop on 26 Dec 2026 and embedded as Figure 4 and Figure 5 (Section 10.1A; render index rows 29 and 30). Published on GitHub (`Craignut/Starship-Active-Cooling`), 26 Dec 2026, signed off by Craig Hoenderop. The §10.1A open engineering items (3-D post-foot recheck, CD-pin weld-foot check, coupon tests) remain open.
