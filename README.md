# Neues Fliegen 2027 — Detachable CFRP Wing Joint (+9.0g FEA) & UAV Structures

![Aerospace Structures](https://img.shields.io/badge/Domain-Aerospace%20Structures-0EA5E9?style=for-the-badge)
![ANSYS Mechanical](https://img.shields.io/badge/FEA-ANSYS%20Mechanical%20%26%20ACP-FFB71B?style=for-the-badge)
![Fusion 360](https://img.shields.io/badge/CAD-Autodesk%20Fusion%20360-F97316?style=for-the-badge)
![Safety Factor](https://img.shields.io/badge/Primary%20CFRP-SF%20%E2%89%A5%203.40%20(%2B9.0g)-10B981?style=for-the-badge)

> **Executive Summary** — As **Structures Lead** for [**Neues Fliegen e.V.**](https://neuesfliegen.de/) (HAW Hamburg), I led a **9-engineer structures team** designing a **3.5 m wingspan** competition & humanitarian aid UAV airframe (**NFC 27**). This repository documents the **+9.0g ultimate nonlinear static structural FEA** of the 18-body detachable CFRP wing root joint (`Joint_D1`, `662.31 g`, `SF ≥ 3.40`, `0.003%` equilibrium error), the full-airframe **ANSYS ACP** composite study, and the **two-stage Fowler flap & aileron** parametric CAD architecture.

---

## 1. Detachable CFRP Wing Joint (`Joint_D1`) — +9.0g Nonlinear FEA

### Engineering Challenge & CAD Audit (Fusion 360)
- **Design Problem:** Engineer a lightweight, repeatable, detachable root joint for a `17°` swept CFRP wing spar carrying combined ultimate flight shear, bending, and torsion.
- **Zero-Interference Watertight Assembly:** Audited and repaired all 18 single-shell manifold solids in Autodesk Fusion 360 to **`0.000 mm³`** unintended overlap (`662.31 g` total: `623.44 g` primary structure + `38.87 g` seated hardware).
- **Structural Web & Spotface Repairs:** Restored a `30.8 mm` solid PA12 rib web ligament around the forward Ø16 mm alignment pin boss and machined a flat `Z = 39.50 mm` spotface on the upper CFRP spar cap (`Extrude14`) for flush M5 washer seating.

### Nonlinear Finite Element Specification (ANSYS 2026 R1)

| Parameter | Engineering Specification |
| :--- | :--- |
| **Analysis Type** | 2-Step Nonlinear Static Structural (ANSYS MAPDL `2026 R1`, Direct Sparse, Unsymmetric NR) |
| **Step 1 — Bolt Preload** | `2500 N` Bolt Pretension applied to `Bolt_M5` shank |
| **Step 2 — +9.0g Ultimate Load** | Pretension locked; Rigid Remote Point at outboard cut plane carrying `Fz = +291.0 N` shear + `Mb = 150 N·m` bending + `T = 30 N·m` torsion (`‖M‖ = 152.97 N·m`) |
| **Contacts (32 Total)** | 24 Bonded (composite pockets, spar caps, ribs, seated bushings/pins) + 8 Frictional (`μ = 0.18`, asymmetric, adjust-to-touch) |
| **Mesh** | Quadratic 10-node tetrahedra (`SOLID187`), curved midside nodes ON — `68,698` solid nodes / `35,314` elements |
| **Materials** | CFRP UD Joiner (`E = 120 GPa`, `UTS = 600 MPa`), CFRP QI Pockets/Caps (`E = 70 GPa`, `UTS = 500 MPa`), PA12/ASA Ribs (`48 MPa` yield), 316 SS Hardware (`205 MPa` yield), SAE 841 Bronze Bushings (`140 MPa` yield) |

### Quantitative Results & v2 Design Decisions

| Subsystem / Metric | Allowable / Target | Simulated Value | Safety Factor / Margin | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **Inboard CFRP Pocket (Governing)** | `500 MPa` UTS (`SF ≥ 1.50`) | `146.91 MPa` | **`SF = 3.40`** (`+127%` margin) | **PASS** |
| **CFRP UD Joiner Bar** | `600 MPa` UTS (`SF ≥ 1.50`) | `127.41 MPa` | **`SF = 4.71`** | **PASS** |
| **Outboard CFRP Pocket** | `500 MPa` UTS (`SF ≥ 1.50`) | `118.96 MPa` | **`SF = 4.20`** | **PASS** |
| **CFRP Spar Caps (4×)** | `500 MPa` UTS (`SF ≥ 1.50`) | `48.52 – 98.98 MPa` | **`SF = 5.05 – 10.31`** | **PASS** |
| **3D-Printed PA12/ASA Ribs (4×)** | `48 MPa` Yield (`SF ≥ 1.50`) | `0.59 – 7.05 MPa` | **`SF = 6.81 – 81.06`** | **PASS** |
| **Alignment Pins & Bronze Bushings** | `205 / 140 MPa` | `2.75 – 7.41 MPa` | **`SF = 27.65 – 74.51`** | **PASS** |
| **M5 Retention Bolt (316 SS)** | `205 MPa` Yield (`SF ≥ 1.50`) | `156.62 MPa` | `SF = 1.31` | **v2 Upgrade → ISO 10.9/12.9** |
| **Max Total Deformation** | Small-strain regime | `2.013 mm` (spar tip `1.06–1.10 mm`) | Verified stiff | **PASS** |
| **Static Equilibrium (`ΣFz`)** | `-291.00 N` | `-290.99 N` | **`0.003%` error** | **PASS** |

---

## 2. Visual Engineering Gallery (`Joint_D1` — 13 Standardized Figures)

### CAD Geometry & Watertight Repairs
<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig01_CAD_Joint_D1_Isometric_Overview.png" alt="Joint D1 Isometric Overview" /><br/>
      <sub><b>Fig. 01</b> — Repaired watertight 18-body Joint_D1 assembly (<code>662.31 g</code>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig02_CAD_Joint_D1_Top_Plan_View.png" alt="Joint D1 Top Plan View" /><br/>
      <sub><b>Fig. 02</b> — Top plan view showing <code>17°</code> swept spar axis, split plane & pin bosses.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig03_CAD_Fwd_PinBoss_WebRepair_Detail.png" alt="Pin Boss Web Repair" /><br/>
      <sub><b>Fig. 03</b> — Restored <code>30.8 mm</code> PA12 rib web ligament & seated Ø6 mm pin / bronze bushing.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig04_CAD_M5_Bolt_Spotface_Stack_Detail.png" alt="M5 Bolt Spotface Stack" /><br/>
      <sub><b>Fig. 04</b> — Repaired <code>Z = 39.50 mm</code> flat spar-cap spotface with seated M5 stack.</sub>
    </td>
  </tr>
</table>

### Mesh, +9.0g Boundary Conditions & Full-Assembly Response
<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig05_FEA_Mesh_Quadratic_68k_Nodes.png" alt="Quadratic Mesh 68k Nodes" /><br/>
      <sub><b>Fig. 05</b> — Quadratic <code>SOLID187</code> mesh (<code>68,698</code> nodes, <code>35,314</code> elements).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig06_FEA_Boundary_Conditions_and_Loads.png" alt="Boundary Conditions and Loads" /><br/>
      <sub><b>Fig. 06</b> — Fixed root, <code>2500 N</code> M5 preload, <code>Fz = +291 N</code>, <code>‖M‖ = 152.97 N·m</code>.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig07_FEA_Total_Deformation_2p01mm.png" alt="Total Deformation" /><br/>
      <sub><b>Fig. 07</b> — Total deformation at +9.0g ultimate: <code>2.013 mm</code> max (spar tip <code>1.06–1.10 mm</code>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig08_FEA_VonMises_Stress_Full_Assembly.png" alt="Full Assembly Von Mises" /><br/>
      <sub><b>Fig. 08</b> — Full-assembly Equivalent (von Mises) stress contour.</sub>
    </td>
  </tr>
</table>

### Isolated Governing Component Stress Contours
<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig09_FEA_VonMises_D1_Joiner_Bar_127MPa.png" alt="Joiner Bar Stress" /><br/>
      <sub><b>Fig. 09</b> — CFRP UD Joiner Bar: <code>127.41 MPa</code> peak (<b>SF = 4.71</b>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig10_FEA_VonMises_D1_Pocket_Inboard_147MPa.png" alt="Inboard Pocket Stress" /><br/>
      <sub><b>Fig. 10</b> — Governing Inboard CFRP Pocket: <code>146.91 MPa</code> peak (<b>SF = 3.40</b>).</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Fig11_FEA_VonMises_D1_Pocket_Outboard_119MPa.png" alt="Outboard Pocket Stress" /><br/>
      <sub><b>Fig. 11</b> — Outboard CFRP Pocket: <code>118.96 MPa</code> peak (<b>SF = 4.20</b>).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Fig12_FEA_VonMises_Rib_Root_Outboard_7MPa.png" alt="Rib Root Stress" /><br/>
      <sub><b>Fig. 12</b> — PA12/ASA Root Rib: <code>7.05 MPa</code> peak (<b>SF = 6.81</b>).</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/Fig13_FEA_VonMises_Bolt_M5_157MPa.png" alt="M5 Bolt Stress" width="60%" /><br/>
  <sub><b>Fig. 13</b> — M5 Retention Bolt (316 SS): <code>156.62 MPa</code> peak (<code>SF = 1.31</code>), motivating the v2 ISO Class 10.9/12.9 upgrade.</sub>
</p>

---

## 3. Humanitarian Aid Prototype UAV (NFC 27) — Full-Airframe Structures

### Program Scope & Engineering Leadership
- **Role:** **Lead Structural Engineer** (Team of **9** engineers, Neues Fliegen e.V., HAW Hamburg)
- **Schedule:** **1.5-month sprint** delivering production-ready CAD, drawings, and verified FEA on schedule for the **June 10, 2026 manufacturing kickoff**.
- **CAD Governance:** Managed the cloud-synced **Autodesk Fusion 360** master assembly (**`Assembly v118`**) and live BOM across all 9 engineers, integrating avionics & propulsion packaging (**Cube Orange**, **Here4 GPS**, **TBS Lucid ESC**).
- **Monocoque Foam-Shell Architecture:** Replaced conventional internal fuselage ribs with a **15 mm high-density foam monocoque shell** skinned in custom fiberglass layups to maximize payload volume, cut part count, and accelerate composite manufacturing.

### Full-Airframe Composite FEA Specification (ANSYS 2026 R1 Static + ACP)

| Subsystem / Parameter | Engineering Specification |
| :--- | :--- |
| **Analysis Workflow** | **ANSYS Mechanical 2026 R1 Static Structural** + **ANSYS ACP** (Composite Pre/Post) |
| **Shell Construction** | `15 mm` high-density foam core + custom fiberglass composite skins (monocoque shell) |
| **Main Wing Load** | `130 N` per main wing |
| **Horizontal Stabilizer Load** | `60 N` per horizontal stabilizer half |
| **Vertical Tail Side Load** | `20 N` side load |
| **Composite Failure Criteria** | **ACP Inverse Reserve Factor (IRF)** & **Layer-0 stress** evaluation |
| **Master CAD & Subsystems** | `Assembly v118` (Fusion 360) — Horizontal stabilizer, vertical stabilizer, wing Prot-2 structure, heat-insert hinge brackets |

### Subsystem Documentation Checklist
| Subsystem / Artifact | Status |
| :--- | :--- |
| **Full Airframe Cutaway & Master Assembly (`v118`)** | Documented in Notion portfolio (`UAV_13`, `UAV_14`) — *pending manual export from Notion signed-in file blocks* |
| **Empennage & Wing CAD (`H-Stab`, `V-Stab`, `Wing Prot-2`, Heat-Insert Hinge Brackets)** | Documented in Notion portfolio (`UAV_15`–`UAV_18`) — *pending manual export from Notion* |
| **ANSYS 15 mm Foam Loads, ACP IRF & Layer-0 Stress Contours** | Documented in Notion portfolio (`UAV_19`–`UAV_21`) — *pending manual export from Notion* |

---

## 4. Two-Stage Fowler Flap & Aileron Architecture

- **Parametric CAD Evolution:** Led wing and control-surface CAD evolution from early single-track Fowler flap prototypes (`Step 02`) through track fairings, revolute drive, COTS rollers, and mirrored port/starboard assemblies to the current **two-stage Fowler flap & aileron** layout (`Step 06`) with underside roller brackets tuned for low drag and field maintainability.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/01_Wing_Aileron_Isometric.png" alt="Wing and Aileron Isometric" /><br/>
      <sub><b>Wing & Aileron Isometric Assembly</b> — Parametric rib/spar & control-surface layout.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/04_Brackets_Rollers_Underside_Detail.png" alt="Brackets and Rollers Underside Detail" /><br/>
      <sub><b>Underside Roller Brackets</b> — Low-drag flap track & roller packaging detail.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/Step02_Early_FowlerFlap_Tracks_Prototype.png" alt="Early Fowler Flap Prototype" /><br/>
      <sub><b>Step 02</b> — Early single-track Fowler flap prototype.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/Step06_Final_TwoStageFlap_Aileron_Current.png" alt="Final Two-Stage Flap and Aileron" /><br/>
      <sub><b>Step 06</b> — Current two-stage Fowler flap & aileron architecture.</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>
