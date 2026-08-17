# 3D Electrostatic Simulation of a High-Voltage Dielectric Insulator

## 📌 Project Overview

This project presents a **3D electrostatic simulation of a 132 kV porcelain disc/string insulator** using **COMSOL Multiphysics 6.x**, with the insulator geometry generated parametrically in **MATLAB R2023b**.

The workflow combines MATLAB-based profile generation, PCHIP interpolation, CSV export, COMSOL geometry construction, 3D electrostatic analysis, targeted mesh refinement, electric-field post-processing, and a parametric study of shed geometry.

---

## 🎯 Objectives

- Generate a smooth analytical insulator profile using `(X, R)` coordinate data.
- Clean and smooth the raw profile using PCHIP interpolation.
- Export the profile as a CSV file from MATLAB.
- Import the CSV into COMSOL as an interpolation curve.
- Close and revolve the 2D profile through 360° to create a 3D insulator.
- Solve the 3D electrostatic problem using COMSOL Electrostatics.
- Evaluate electric-field magnitude, equipotential distribution, surface field and internal field.
- Identify high-electric-stress regions and assess corona risk.
- Perform a parametric study of shed radius, shed spacing and number of sheds.
- Identify an improved geometry with a higher corona safety margin.

---

## 🧰 Software and Tools

| Tool | Version / Specification |
|---|---|
| MATLAB | R2023b |
| COMSOL Multiphysics | 6.x |
| Physics | Electrostatics (ES) |
| Analysis | 3D Electrostatics |
| Geometry input | CSV profile |
| Interpolation | PCHIP |
| Geometry operation | 360° Revolution |
| Numerical method | Finite Element Method (FEM) |

---

## ⚡ Main Simulation Parameters

| Parameter | Value |
|---|---:|
| Voltage rating | 132 kV |
| Applied HV potential | 132,000 V |
| Ground potential | 0 V |
| Insulator material | Glazed porcelain |
| Porcelain relative permittivity | εr = 5.8 |
| Porcelain conductivity | σ = 10⁻¹² S/m |
| Porcelain density | 2400 kg/m³ |
| Porcelain tensile strength | 50–70 MPa |
| Porcelain dielectric strength | 10–12 kV/mm |
| Surrounding medium | Air |
| Air relative permittivity | εr ≈ 1.0 |
| Air conductivity | 0 S/m |
| Corona inception field | 3.0 × 10⁶ V/m |
| Analysis type | 3D Electrostatics |

---

## 📐 Governing Equations

### Laplace's Equation

For a charge-free electrostatic region:

```text
∇²V = 0
```

For spatially varying permittivity:

```text
∇ · (ε∇V) = 0
```

where:

```text
ε = ε₀ εr
ε₀ = 8.854 × 10⁻¹² F/m
```

### Electric Field

```text
E = −∇V
```

Electric-field magnitude:

```text
|E| = magnitude(E)
```

### Electrostatic Energy

```text
W = 1/2 ∫Ω ε|E|² dV
```

### Equivalent Capacitance

```text
C = 2W / V₀²
```

The report notes a typical self-capacitance range of approximately **40–50 pF** for a standard 132 kV disc insulator.

### Corona Criterion

The practical corona inception threshold used in the study is:

```text
Eci ≈ 3 × 10⁶ V/m
```

Corona safety margin:

```text
Mc = Eci / Emax
```

Design target:

```text
Mc ≥ 1.2
```

---

## 📊 MATLAB Geometry Parameters

The geometry is represented by axial coordinate `X` and radial coordinate `R`.

### Coordinate Definition

```text
X → axial / longitudinal position
R → radial position
```

The raw profile normally contains approximately **30–80 key points**, with greater point density around shed edges and other regions where the electric-field gradient is high.

### Representative Profile Data

| Row | X (mm) | R (mm) | Description |
|---:|---:|---:|---|
| 1 | 0.00 | 6.35 | Pin top / HV terminal |
| 2 | 12.50 | 6.35 | Pin shaft |
| 3 | 25.00 | 18.40 | First shed root |
| 4 | 31.50 | 72.50 | First shed tip / maximum radius |
| 5 | 38.00 | 18.40 | First shed return |
| 6 | 50.00 | 8.20 | Inter-shed section |

### Profile Processing

The raw data undergoes:

1. Duplicate-X removal.
2. X-axis sorting and monotonicity enforcement.
3. Outlier rejection.
4. Physical constraint check `R ≥ 0`.
5. PCHIP interpolation.
6. Uniform resampling.
7. CSV export.

Recommended interpolation points:

```text
Ns = 500–1000
```

---

## 💻 MATLAB Geometry Generation

The basic MATLAB workflow is:

```matlab
clc;
clear;
close all;

% ---------------------------------------------------------
% 3D High-Voltage Insulator Geometry Generation
% MATLAB R2023b
% ---------------------------------------------------------

% X-R key-point data in mm
X = [0 12.5 25 31.5 38 50];
R = [6.35 6.35 18.4 72.5 18.4 8.2];

% Remove duplicate X values
[X, idx] = unique(X, 'stable');
R = R(idx);

% Sort X values
[X, idx] = sort(X);
R = R(idx);

% Physical constraint
R(R < 0) = 0;

% Uniform resampling
Ns = 1000;
Xs = linspace(min(X), max(X), Ns);

% PCHIP interpolation
Rs = pchip(X, R, Xs);

% Plot profile
figure;
plot(X, R, 'ro', 'LineWidth', 1.5);
hold on;
plot(Xs, Rs, 'b-', 'LineWidth', 2);
grid on;

xlabel('X (mm)');
ylabel('Radius R (mm)');
title('Clean Smooth Insulator Profile');
legend('Key Points', 'PCHIP Profile');

% Export CSV
T = table(Xs', Rs', ...
    'VariableNames', {'X_mm','R_mm'});

writetable(T, 'insulator_profile.csv');

disp('Insulator profile exported to insulator_profile.csv');
```

> The repository script can be expanded with the complete profile point set used for the final COMSOL model.

---

## 🧩 COMSOL Geometry Workflow

### 1. Import CSV

In COMSOL:

```text
Geometry
→ Import
→ Interpolation Curve
```

Load:

```text
insulator_profile.csv
```

Assign:

```text
Column 1 → X
Column 2 → R
```

Coordinate conversion:

```text
mm → m
Scale factor = 1 × 10⁻³
```

### 2. Close the 2D Profile

Add:

```text
Vertical line at X = Xmin
Vertical line at X = Xmax
Horizontal line along R = 0
```

Convert the closed boundary into a solid 2D face.

### 3. Revolve

Use:

```text
Revolve
Axis = X-axis
Axis vector = (1, 0, 0)
Angle = 360°
```

This creates the complete rotationally symmetric 3D insulator.

### 4. Air Domain

The insulator is enclosed inside a spherical air domain.

Sizing rule:

```text
Rair ≥ 5 × Lins
```

For approximately 0.35 m insulator length:

```text
Air sphere radius ≈ 2.0 m
```

Use Boolean Difference to subtract the insulator from the air volume.

---

## 🧱 Material Parameters

### Porcelain

```text
Relative permittivity = 5.8
Electrical conductivity = 1 × 10⁻¹² S/m
Density = 2400 kg/m³
Tensile strength = 50–70 MPa
Dielectric strength = 10–12 kV/mm
```

### Air

```text
Relative permittivity ≈ 1.0
Electrical conductivity = 0 S/m
Corona inception field = 3.0 × 10⁶ V/m
DC dielectric strength = 3.0 × 10⁶ V/m
```

---

## 🔌 Boundary Conditions

### High-Voltage Terminal

```text
V = 132,000 V
```

Applied to all faces of the metallic HV pin.

### Ground Terminal

```text
V = 0 V
```

Applied to the metallic cap / tower connection.

### Outer Air Boundary

Homogeneous Neumann / zero-charge condition:

```text
n · D = 0
```

### Porcelain-Air Interface

COMSOL automatically enforces:

```text
Tangential E-field continuity
Normal D-field continuity
```

with:

```text
ε₁En₁ = ε₂En₂
```

---

## 🕸️ Meshing Strategy

The model uses a **physics-controlled Fine mesh** with additional manual refinement.

### Global Mesh

```text
Mesh level = Fine
COMSOL predefined size = 4
```

### Critical Regions

| Region | Element type | Approx. elements | Minimum size |
|---|---|---:|---:|
| Insulator body | Tet4 | ~85,000 | 0.5 mm |
| Shed-edge refinement | Tet4 | ~35,000 | 0.2 mm |
| Triple-junction region | Tet4 | ~20,000 | 0.1 mm |
| Bulk air domain | Tet4 | ~120,000 | 20 mm |
| Air near insulator | Tet4 | ~45,000 | 1.0 mm |

Special refinement:

```text
Shed edges/tips → max element size ≈ 0.5 mm
Triple junction → max element size ≈ 0.2 mm
Fillet regions → curvature factor ≈ 0.2
```

---

## 📈 Post-Processing

The following quantities are evaluated:

- Electric field magnitude `|E|`.
- Electric potential `V`.
- Equipotential surfaces.
- Surface electric field.
- Cut-plane electric field.
- Internal dielectric field.
- Peak surface electric field.
- Corona safety margin.
- Creepage distance.
- Electric stress concentration locations.

Important high-field regions:

```text
1. HV pin / conductor fitting
2. Shed tips and shed periphery
3. Triple-junction regions
4. Metal-dielectric interfaces
```

---

## 📊 Baseline Simulation Result

For the baseline configuration:

```text
Shed radius      = 72.5 mm
Shed spacing     = 37.5 mm
Number of sheds  = 4
```

The reported results are:

```text
Maximum surface field ≈ 2.80 MV/m
Corona inception field = 3.00 MV/m
Corona safety margin ≈ 1.07
Creepage distance ≈ 365 mm
```

The baseline field is therefore close to the conservative corona inception threshold.

---

## 🔬 Parametric Study

Three main geometric variables are swept.

| Parameter | Symbol | Range | Baseline |
|---|---|---:|---:|
| Shed radius | `R_shed` | 60–90 mm | 72.5 mm |
| Shed axial spacing | `p_shed` | 25–50 mm | 37.5 mm |
| Number of sheds | `N_shed` | 2–6 | 4 |

### Effect of Shed Radius

Increasing shed radius from **60 mm to 90 mm** reduces the peak surface field approximately from:

```text
2.95 MV/m → 1.85 MV/m
```

This corresponds to approximately a **37% reduction**.

Creepage distance changes approximately:

```text
285 mm → 410 mm
```

### Effect of Shed Spacing

The relationship is non-monotonic.

```text
25 mm → higher field due to strong inter-shed coupling
38–40 mm → approximately optimum region
50 mm → field increases again due to higher axial potential gradient
```

### Effect of Number of Sheds

At fixed total height:

```text
2 sheds → 3.20 MV/m
4 sheds → 2.80 MV/m
6 sheds → 2.88 MV/m
```

Increasing beyond four sheds gives diminishing electrical benefit despite increased creepage distance.

---

## 🏆 Parametric Study Results

| Case | R_shed (mm) | p_shed (mm) | N_shed | E_peak (MV/m) | Creepage (mm) | Corona Margin |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 72.5 | 37.5 | 4 | 2.80 | 365 | 1.07 |
| Large shed | 90.0 | 37.5 | 4 | 1.85 | 410 | 1.62 |
| Small shed | 60.0 | 37.5 | 4 | 2.95 | 285 | 1.02 |
| Tight spacing | 72.5 | 25.0 | 4 | 3.10 | 295 | 0.97 |
| Wide spacing | 72.5 | 50.0 | 4 | 3.05 | 420 | 0.98 |
| 2 sheds | 72.5 | 37.5 | 2 | 3.20 | 220 | 0.94 |
| 6 sheds | 72.5 | 37.5 | 6 | 2.88 | 455 | 1.04 |
| **Optimised** | **82.0** | **39.0** | **4** | **2.25** | **395** | **1.33** |

---

## ⭐ Optimised Configuration

The report identifies the following configuration as the preferred design:

```text
Shed radius      = 82 mm
Shed spacing     = 39 mm
Number of sheds  = 4
Peak surface E   = 2.25 MV/m
Creepage distance = 395 mm
Corona margin    = 1.33
```

Compared with the baseline:

```text
Peak field reduction ≈ 19.6%
Corona margin        = 1.33
Design target        = Mc ≥ 1.2
Disc diameter increase ≈ 8.2%
Total height increase ≈ 7.9%
```

The optimised design therefore satisfies the specified corona-margin target.

---

## 📌 Key Engineering Findings

- The **triple junction** and **shed tips** are the primary electric-stress concentration regions.
- The baseline 132 kV design has a peak surface field of approximately **2.8 MV/m**.
- The baseline corona margin is approximately **1.07**, below the desired **1.2** target.
- **Shed radius** is the most influential of the investigated geometric parameters for reducing surface electric field.
- A shed spacing of approximately **38–40 mm** gives favourable electric-field performance.
- Increasing the number of sheds beyond four provides diminishing electrical benefits.
- The optimised geometry reduces peak field to approximately **2.25 MV/m**.
- The optimised corona safety margin reaches **1.33**.
- Internal dielectric field remains well below porcelain dielectric breakdown strength, with a reported safety factor of approximately **8–10×** under clean conditions.

---

## 📁 Suggested Repository Structure

```text
HV-Insulator-COMSOL-MATLAB/
│
├── README.md
│
├── MATLAB/
│   ├── generate_insulator_profile.m
│   ├── clean_profile.m
│   └── insulator_profile.csv
│
├── COMSOL/
│   ├── baseline_model.mph
│   ├── optimised_model.mph
│   └── parametric_sweep/
│
├── Results/
│   ├── electric_field/
│   ├── equipotential/
│   ├── surface_field/
│   └── parametric_study/
│
├── Figures/
│   ├── geometry_profile.png
│   ├── 3d_insulator_model.png
│   ├── electric_field.png
│   ├── equipotential_plot.png
│   └── parametric_results.png
│
└── Report/
    └── Ansh_Verma_230159_SEPIC_Insulator_Report.pdf
```

---

## 🔄 Complete Workflow

```text
Raw X-R Geometry Data
        ↓
Data Cleaning
        ↓
Duplicate Removal
        ↓
Monotonicity Check
        ↓
Outlier Rejection
        ↓
R ≥ 0 Constraint
        ↓
PCHIP Interpolation
        ↓
500–1000 Point Resampling
        ↓
CSV Export
        ↓
COMSOL CSV Import
        ↓
2D Profile Closure
        ↓
360° Revolution
        ↓
3D Insulator Geometry
        ↓
Air Domain Creation
        ↓
Material Assignment
        ↓
Boundary Conditions
        ↓
Fine FEM Mesh
        ↓
Electrostatic Solver
        ↓
Electric Field / Potential
        ↓
Corona Assessment
        ↓
Parametric Sweep
        ↓
Geometry Optimisation
```

---

## 🔮 Future Work

Possible extensions identified in the report include:

- Pollution and contamination modelling.
- Wet-insulator and flashover analysis.
- Full 10-disc string simulation for 132 kV.
- Corona grading-ring optimisation.
- Lightning impulse simulation: **1.2/50 μs**.
- Switching surge simulation: **250/2500 μs**.
- Coupled thermal analysis.
- Polymer/composite insulator comparison.
- Experimental validation using D-dot sensors or electro-optic field probes.

---

## 👨‍💻 Author

**Ansh Verma**  
Roll No: **230159**  
Department of Electrical Engineering  
Indian Institute of Technology Kanpur

**Course:** High Voltage Power Transmission Engineering (EE698S)  
**Instructor:** Prof. Alok Ranjan Verma  
**Academic Year:** 2026–2027

---

## 📚 Project Summary

This project demonstrates an integrated **MATLAB → CSV → COMSOL** workflow for the electrostatic design and optimisation of a high-voltage porcelain disc insulator. The study combines analytical geometry generation, numerical finite-element simulation and parametric optimisation to reduce electric-field concentration and improve corona performance.

### Keywords

`High Voltage Engineering` `132 kV` `Insulator` `Porcelain` `COMSOL` `MATLAB` `Electrostatics` `FEM` `PCHIP` `Electric Field` `Corona` `Parametric Study` `Insulator Design` `High Voltage Power Transmission`
