# TR-1um DRC Antenna Ratio Rules (`05_Antenna.drc`)

## Overview
`05_Antenna.drc` implements plasma-induced damage (antenna ratio) verification for the OpenSUSI TR-1um 1µm CMOS technology in KLayout. The deck follows the **GF180MCU antenna methodology** (GF180MCU DRM Section 08) adapting rules **ANT.1**, **ANT.2**, **ANT.3**, **ANT.8**, **ANT.9**, and **ANT.16 (Thin Gate Formula, MF=2)**.

The deck can be executed standalone or automatically included via `# %include 05_Antenna.drc` in `run.drc`.

---

## 1. Rule Specifications & Thresholds

Antenna criteria and thicknesses are defined using configurable variables that can be overridden at runtime via `-rd <key>=<value>`:

| Rule ID | Parameter | Threshold | Conductor Metric | Description |
| :--- | :--- | :---: | :---: | :--- |
| **ANT.1** | `ant1_limit` | $\le 200$ | Perimeter $\times$ Thickness | Poly(Salicide) perimeter area to effective gate area ratio |
| **ANT.8** | `ant8_limit` | $\le 10$ | Area | Contact area to effective gate area ratio |
| **ANT.2** | `ant2_limit` | $\le 400$ | Perimeter $\times$ Thickness | Metal1 perimeter area to effective gate area ratio |
| **ANT.9** | `ant9_limit` | $\le 20$ | Area | Via1 (TC) area to effective gate area ratio |
| **ANT.3** | `ant3_limit` | $\le 400$ | Perimeter $\times$ Thickness | Metal2 perimeter area to effective gate area ratio (optional top M2 label exclusion per Note 5) |
| **ANT.16** | `ant16_mf` | $\text{MF} = 2$ | Factor | Thin gate diode/diffusion protection multiplying factor |

### Thickness Parameters (for Perimeter Area Calculation)
- `ant_poly_thickness`: default `0.2` µm
- `ant_m1_thickness`: default `0.54` µm
- `ant_m2_thickness`: default `0.54` µm

---

## 2. ANT.16 Thin Gate Protection Formula

In accordance with rule ANT.16 and GF180MCU DRM 08:
$$\text{Effective Gate Area} = \text{MOS Gate Area} + (\text{MF} \times \text{Connected Diffusion Area})$$
where $\text{MF} = 2.0$.

- **For Perimeter-based Rules (ANT.1, ANT.2, ANT.3):**
  $$\text{Extracted Ratio} = \frac{\text{Perimeter}(\text{Conductor}) \times \text{Thickness}}{\text{Gate Area} + 2 \times \text{Connected Diffusion Area}} \le \text{Threshold}$$

- **For Area-based Rules (ANT.8, ANT.9):**
  $$\text{Extracted Ratio} = \frac{\text{Area}(\text{Conductor})}{\text{Gate Area} + 2 \times \text{Connected Diffusion Area}} \le \text{Threshold}$$

- **Connected Diffusion Area (`DIFFUSION_AREA` / `DIODES_AREA`):**
  Includes all LOCOS active diffusion regions (`(AP + AN) - Poly`: P-tap substrate taps, N-tap well taps, protection diodes, and source/drain junctions) plus connected N-well taps directly tied to the node:
  $$\text{Connected Diffusion Area} = \text{Area}(\text{LOCOS Active Diffusion}) + \text{Area}(\text{N-well})$$

---

## 3. Input Layer Definitions (GDSII)

Input layers are re-defined directly from GDSII layer and datatype numbers rather than reusing `00_Layers.drc` objects:

| Script Variable | Layer / Datatype | Description |
| :--- | :---: | :--- |
| `ant_mask` | `63 / 0` | DRC check waiver area (subtracted if present) |
| `ant_ap` | `3 / 1` | Active P+ (PMOS channel / P-diode anode) |
| `ant_an` | `3 / 2` | Active N+ (NMOS channel / N-diode cathode) |
| `ant_ac` | `3 / 4` | Active Capacitor (CSIO) |
| `ant_gc` | `8 / 1` | Gate Polysilicon (Salicide) |
| `ant_gr` | `8 / 2` | Resistor Polysilicon (Salicide) |
| `ant_co` | `11 / 0` | Contact |
| `ant_m1` | `13 / 0` | Metal-1 |
| `ant_v1` | `19 / 0` | Via-1 (Through-hole Contact / TC) |
| `ant_m2` | `20 / 0` | Metal-2 |
| `ant_pad` | `14 / 0` | PAD opening for Note (5) exclusion |
| `ant_wn` | `140 / 0` | N-well |

---

## 4. Device & Region Derivations

- **CSIO Capacitor Exclusion (Note 2):**  
  `ant_poly = (ant_gc + ant_gr).merged - ant_ac`  
  Polysilicon over CSIO capacitor active diffusion (`AC`) is excluded from gate formation and antenna conductor calculations.
- **MOS Gate:**  
  `ant_gate = ant_poly & (ant_ap + ant_an)`
- **Metal1–Poly Contact:**  
  `ant_co_poly = ant_co.interacting(ant_poly)`
- **Diode & Diffusion Recognition:**  
  - **N-diode:** `n_diode = (ant_an - ant_poly) - ant_wn` (N+ diffusion in P-substrate)
  - **P-diode:** `p_diode = (ant_ap - ant_poly) & ant_wn` (P+ diffusion in N-well)
  - **N-well Tap:** `ntap = (ant_an - ant_poly) & ant_wn` (N+ diffusion in N-well tied to N-well)

---

## 5. Process Step Execution

1. **Step 1: Poly(Salicide) Pattern (`ANT.1`):**
   - Connects: `ant_gate`, `ant_poly`
   - Evaluates: `ANT.1` ($\text{Perimeter Area} / \text{Eff Gate Area} \le 200$)
2. **Step 2: Contact Pattern (`ANT.8`):**
   - Adds: `ant_co_poly`, contacts on diodes (`co_ndiode`, `co_pdiode`, `co_ntap`, `ntap-nwell`)
   - Evaluates: `ANT.8` ($\text{Contact Area} / \text{Eff Gate Area} \le 10$)
3. **Step 3: Metal1 Pattern (`ANT.2`):**
   - Adds: `ant_m1` (interconnects gate contacts and diffusion diodes)
   - Evaluates: `ANT.2` ($\text{M1 Perimeter Area} / \text{Eff Gate Area} \le 400$)
4. **Step 4: Via1 Pattern (`ANT.9`):**
   - Adds: `ant_v1`
   - Evaluates: `ANT.9` ($\text{Via1 Area} / \text{Eff Gate Area} \le 20$)
5. **Step 5: Metal2 Pattern (`ANT.3`):**
   - Adds: `ant_m2`
   - **Note (5) Condition:** If option switch `-rd exclude_m2_top_lbl=true` is enabled, nets attached by M2 label (`49/0`) at the `top_cell` level (following `03_Electrical.drc` lines 45–59) are excluded.
   - Evaluates: `ANT.3` ($\text{M2 Perimeter Area} / \text{Eff Gate Area} \le 400$)

---

## 6. Dual Reporting Architecture

### 1. KLayout Layout Report Database (`.lyrdb`)
- Violations highlight the **exact MOS gate polygons** (unmerged, preserving multi-finger gate shapes).
- Attached properties viewable in KLayout's **Marker Browser**:
  - `[#RATIO]`: Extracted antenna ratio
  - `[#GATE_AREA]`: Total connected MOS gate area ($\mu\text{m}^2$)
  - `[#DIODES_AREA]`: Connected diffusion/diode area ($\mu\text{m}^2$)
  - `[#ANT_PERIMETER]` / `[#ANT_AREA]`: Input layer perimeter area or area ($\mu\text{m}^2$)
  - `[#MF]`: Thin gate multiplying factor ($2.0$)
  - `[#LIMIT]`: Antenna rule limit

### 2. Information Text Report (`<report_basename>_antenna.txt`)
Outputs a comprehensive human-readable summary for each violating gate shape:
- Rule ID, description, and threshold
- MOS Gate classification (`PMOS` vs. `NMOS`)
- Coordinates: Bounding Box, Center Point, and Polygon vertices
- Individual MOS Gate Shape Area vs. Net Total Gate Area
- Connected Diffusion Area (`DIODES_AREA`)
- Effective Gate Area ($\text{Gate Area} + 2 \times \text{Diffusion Area}$)
- Input Layer Perimeter Area / Area
- Extracted Antenna Ratio
