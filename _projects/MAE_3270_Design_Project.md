---
layout: page
title: "MAE 3270 Last HW: Torque Wrench Design Portfolio"
permalink: /projects/torque-wrench/
---

# MAE 3270 Last HW: Torque Wrench Design Portfolio

Olivia Polsky, Constance Argenson

## 5.1.1 Results

| Result | Hand Calculation | FEM |
|---|---|---|
| Maximum principal stress, anywhere | σ1 = (σx + σy)/2 + √[((σx - σy)/2)² + τ²] = σx = 35.56 ksi | 101,040 psi (101 ksi) |
| Deflection | δ = FL³/3EI = (37.5)(16)³/[3(32X10⁶)(0.003797)] = 0.421 in | 0.462 in |
| Force reaction | F = M/L = 600/16 = 37.5 lbf | 37.5 lbf |
| Max normal stress, bar (away from the corner) | σx = Mc/I = (600)(0.225)/0.003797 = 35,556 psi = 35.56 ksi | 35.1 ksi |

The drive and clamp region adds some flexibility that the hand calc's ideal cantilever doesn't have, so the FEM deflection is higher.

## 5.1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare?**

The FEM calculated a maximum principal stress of 101 ksi, significantly higher than the hand calculation of 35.56 ksi. This is because the peak stress is at the corner where the drive meets the bar. The hand calc treats the bar as a plain beam with no corner in it, which explains why the results are much lower than the FEM that analyzes a sharp inside corner, which gives a stress that depends on the mesh and isn't a true stress. The bar stress away from the corner (35.1 ksi) matches the hand calc almost exactly, which shows the model is set up correctly, but not for corner peaks.

**2. How do the FEM and hand calculated displacements compare?**

The FEM calculated a displacement of 0.462 in, while the hand calculation estimated 0.421 in, resulting in approximately a 9.7% difference. The FEM displacement is slightly higher because the hand calculation assumes an ideal cantilever beam with a perfectly rigid support, whereas the FEM model accounts for the actual drive and clamp geometry, which introduces additional flexibility. Overall, the two values are relatively close, indicating that the FEM model provides a reasonable prediction of the overall displacement.

## 5.2 Your Design

### 5.2.1 Results

**1. CAD model with key dimensions**

- Bar length from drive center to load point: L = 21 in (bar starts 0.1875 in behind the drive center, so total length is 21.1875 in)
- Width in the bending direction, h = 0.375 in (the y direction), the same as the drive, so the drive sits flush
- Thickness, b = 0.625 in (the z direction)
- Drive: 3/8 in by 3/8 in square, 0.5 in tall as in Figure 3, upper 0.4 in is the clamped region
- Load point: 21 in from the drive center, force applied in the y direction

![CAD model, front view](/fa25-portfolio-constanceargenson/assets/images/cad_front.png)

![CAD model, top view with dimensions](/fa25-portfolio-constanceargenson/assets/images/cad_top.png)

**2. Material and properties:**

**Material:** AISI 6150 steel, oil quenched and tempered at 540 °C **(Granta EduPack 2026 R1, Level 3)**

| Property | Value |
|---|---|
| Young's modulus, E | 29.95 Msi |
| Poisson's ratio, ν | 0.29 |
| Density, ρ | 0.2835 lb/in³ |
| Yield strength | 139–171 ksi (139 ksi used, conservative) |
| Tensile strength | 151 ksi conservative |
| Fatigue strength, 10^7 cycles, R = -1 | 63.7 ksi conservative |
| Fracture toughness | 33.7 ksi√in |
| Price | 0.476 to 0.726 USD/lb |

Why this material: it passes every requirement, it is among the cheapest options, and it machines better than titanium. I also compared AISI 4340 at 540 C (same weight, about 20% more expensive), 4340 at 650 C (lower strength, heavier), and Ti-6Al-4V annealed (about half the weight at 0.86 lb, but about $9 of material and harder to machine).

**3. Loads and boundary conditions diagram (draw this in ANSYS or by hand and insert)**

![ANSYS model with displacement support and force](/fa25-portfolio-constanceargenson/assets/images/bc_overview.png)

Boundary condition (shown below): fixed support (Ux = Uy = Uz = 0) on the nodes of the top 0.4 in of the 3/8 in square drive, shown in magenta. This represents the socket holding the drive.

![Fixed support on the top of the drive](/fa25-portfolio-constanceargenson/assets/images/bc_clamp.png)

Load (shown below): force of 28.571 lbf in the +Y direction on the free end face of the bar, at L = 21 in from the drive axis. This produces the rated torque, T = F·L = 600 in-lbf.

![Force on the free end face of the bar](/fa25-portfolio-constanceargenson/assets/images/bc_force.png)

**4. Contour plot of maximum normal stress from FEM (insert ANSYS screenshot)**

Maximum principal stress near the drive. The peak value of 143,960 psi occurs at the sharp inside corner where the drive meets the bar. The stress there depends on mesh size, so it's a singularity, not a true design stress. Away from the corner, the bar carries about 40 ksi.

![Maximum principal stress near the drive](/fa25-portfolio-constanceargenson/assets/images/stress_corner.png)

![Maximum principal stress along the bar](/fa25-portfolio-constanceargenson/assets/images/stress_full.png)

**5. FEM results summary**

| Result | FEM value |
|---|---|
| Maximum normal (principal) stress, anywhere | **143,960 psi (about 144 ksi)**, at the sharp inside corner where the drive meets the bar |
| Normal stress along the bar, away from the corner | about 39.8 ksi |
| Load-point deflection (Y) | 1.151 in |
| Reaction force | 28.571 lbf |
| Reaction moment | 599.99 in-lbf |

The peak is at the corner and depends on mesh size, so it's a singularity and not the real design stress. The deflection of 1.15 in meets the 1 in requirement, and the bar stress agrees with the hand calc.

**6. Weight, cost, and environmental summary**

| Property | Value |
|---|---|
| Weight | 1.43 lb |
| Cost | $0.86 |
| Recyclability | Recyclable steel, with a recycled fraction of about 40% |
| Machinability | Machining speed is about 46 sfm. It's an alloy steel, so it is best annealed and is harder to machine after quenching and tempering. |
| Corrosion resistance | Acceptable in fresh water, limited use in salt water. Slightly susceptible to stress corrosion cracking, so a coating or plating would be needed in service. |

### 5.2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider?**

For environmental factors, I would consider the manufacturing process and how much heat and energy it would take. I would also look into the recycling process of the material after its use, and whether or not the material is compostable. For economic factors, I would consider the cost of the materials, the cost of manufacturing, the heat treatment costs, and the cost of entering a competitive market place. For safety factors, I would consider testing the wrench to see if it can withstand repeat loading without fatigue failure or permanent deformation. Lastly, for aesthetic factors I would consider overall proportions of the wrench, the design and the grip, and the surface finish to ensure an aesthetic product.

**2. What additional information, knowledge, and skills would you need?**

I would need real fatigue data at the actual surface finish and stress ratio, not just handbook values, plus standards for torque wrench accuracy and calibration. I would also need knowledge of heat treatment and residual stress, how to design the indicator bar and scale, tolerance and manufacturing process planning, supply chain costs, and how to run physical tests to validate the FEM.

**3. Beyond Google and AI, how would you acquire that knowledge?**

To acquire deeper knowledge of material properties, I would learn from experienced mechanical engineers, machinists, and materials specialists who have worked with similar tools and manufacturing processes. I would also consult engineering standards and technical references, such as ASTM and ISO standards for torque tools, ASM materials handbooks, and resources available through the Cornell library and ASME. Lastly, I could build and physically test a prototype, measuring its deflection and torque accuracy under different loading conditions.

**4. Why is lifelong learning essential for engineers?**

Engineering requires continuously adapting to new materials, manufacturing processes, technologies, and industry standards. This is why it's important for engineers to constantly be exposed to new technologies and materials. But understanding the calculations alone is not enough, engineers also need to also recognize the limitations of their assumptions and validate their designs in real-world conditions. This was exactly what this project showed, straightforward mechanical design involves several interconnected considerations, and new considerations must be considered constantly.

<style>
table {
  border-collapse: collapse;
  width: 100%;
  margin: 18px 0;
}
th, td {
  border: 1px solid #ccc;
  padding: 8px 10px;
  text-align: left;
  vertical-align: top;
}
th {
  background: #f0f0f0;
}
img {
  max-width: 100%;
  height: auto;
  display: block;
  margin: 16px 0;
  border-radius: 8px;
}
</style>
