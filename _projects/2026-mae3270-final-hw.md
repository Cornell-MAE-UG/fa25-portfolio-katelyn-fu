---
layout: project
title: MAE 3270 Design Project
description: The goal of this project is to design a non-ratcheting, 3/8 inch drive horizontally indicating torque wrench rated for 600 in-lbf.
image: /assets/images/3270-final-project-photo.png
---

### The Baseline Design:

**5.1.1 Results:**

Hand calculation results:

Maximum normal stress: 32.56 ksi (calculated using simple Euler-Bernoulli beam bending theory σ max = Mc/I)

 Load Point Deflection: 0.421 in (calculated using cantilever tip-deflection formula δ = PL^3/3EI)


FEM Calculation Results (ANSYS):

Maximum normal stress: 96.93 ksi (local peak stress occurring at the sharp fillet where the drive meets the handle)

Load Point Deflection: 0.5701 in (measured where the 37.5 lbf load is applied)

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-total-deformation.png"
     alt="Ansys total deformation"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-normal-stress.png"
     alt="Ansys normal stress"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-normal-stress-zoomed.png"
     alt="Closer view of ansys normal stress"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">


**5.1.2 Questions:**

**1.** The hand calculation yields a nominal maximum normal stress of 35.56 ksi whereas the FEM analysis shows a higher peak normal stress of 96.93 ksi. They differ significantly because simple beam theory assumes a smooth, uniform cross-section all the way to a rigid support and ignores local geometry. In contrast, the 3D FEM model captures the severe geometric discontinuity (stress concentration factor) at the 90 degree sharp corner where the 3/8 in square drive transitions into the flat surface of the handle which causes a localized stress spike.

**2.** The hand calculation predicts a tip deflection of 0.421 in, while the FEM analysis predicts a slightly higher deflection of 0.5701 in. This difference occurs because hand calculations assume an infinitely rigid built-in support exactly at the drive centerline. The 3D FEM model incorporates the actual boundary conditions (clamping only the upper 0.4 in of the drive) and allows for compliance and slight rotation in the lower portion of the drive block and transverse shear deformation that Euler-Bernoulli beam theory neglects.


### My Design:

**5.2.1 Results:**

**1.** Key dimensions: L = 20 in (distance from drive center to load application point)

Total physical handle length = 21 in (provides grip extension beyond load point)

h = 0.425 in

b = 0.45 in

Drive dimensions: 3/8 in square drive, 0.5 in height above handle

Drive-to-Handle Fillet Radius: 0.06 in (to eliminate the 90 degree inside-corner stress concentration)

CAD images:
<img src="/fa25-portfolio-katelyn-fu/assets/images/full-view.png"
     alt="full view"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/top-view.png"
     alt="top view"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/angled-view.png"
     alt="angled view"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/filet-radius.png"
     alt="filet radius"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/filet-radius2.png"
     alt="filet radius 2"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

**2.** The final design uses Ti-6Al-4V (Aged), selected over M42 tool steel, aluminum alloys (2024-T3, 7075-T6), and annealed alloy steels (AISI 4140, 6150).

Properties:

E = 16.8e6 psi

v = 0.36

Yield strength = 152 ksi

Fracture Toughness = 80 ksi in^0.5

Fatigue Strength (10^7 cycles, R = -1) = 90 ksi

Density = 0.16 lb/in^3

Raw Material Price = $3200/ft^3

Machinability = 39 sfm

Weldability: Good

Durability: Excellent (fresh and salt water)

Sustainability = 100% recyclable

**3.** Loads and Boundary Conditions:

Fixed support applied to the upper 0.4 in of the 3/8 square drive

Lateral force of P = M/L = 600 in-lbf/20 in = 30 lbf applied across the handle thickness at L = 20 in

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-force.png"
     alt="Ansys force"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-fixed-support.png"
     alt="Ansys fixed support"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

**4.** ANSYS Normal Stress Plot

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-normal-stress-my-design.png"
     alt="Ansys normal stress"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

**5.** Maximum Normal Stress: 60200 psi localized at the drive to handle fillet transition.

Load Point Deflection: 2.006 in measured at the free end of the handle under the 30 lbf load at L = 20 in

<img src="/fa25-portfolio-katelyn-fu/assets/images/ansys-total-deformation-my-design.png"
     alt="Ansys total deformation"
     style="max-width: 100%; height: auto; display: block; margin: 0 auto;">

**6.** Total component weight: 0.64 lb

Raw Material Cost: $7.40 USD

Recyclability: 100% recyclable (Ti-6Al-4V is fully reclaimable and recyclable as scrap metal)

Machinability: 39 sfm

Corrosion Resistance: Excellent in both fresh water and salt water environments due to a stable protective titanium oxide passivation layer

**5.2.2 Reflection:**

**1.** If I were actually going to manufacture and sell this torque wrench, I would have to think beyond basic stress and deflection. Environmentally, titanium requires a lot of energy to mine and machine, so I would need to consider scrap recycling and safe disposal of cutting fluids. Economically, machining titanium is slow and wears out cutting tools quickly, which drives up manufacturing costs unless we produce the wrenches in large batches. For safety and aesthetics, a smooth rectangular metal bar would be slippery in a greasy shop, so adding a textured rubber grip, clear engraved torque markings, and a clean brushed finish would make the tool safer, easier to read, and much more appealing to customers.

**2.** Right now, this design is just a simple solid bar, so turning it into a real product would require learning more about how commercial wrenches actually work and get built. On the design side, I would need to learn how to design internal ratcheting gears and comfortable handles. On the manufacturing side, I would need a better understanding of CNC machining tolerances, how to cut clean internal square drive sockets, and how to test and calibrate every wrench so that it reads accurately out of the box. I would also need to learn how to estimate full production costs—including labor, tooling, and packaging—rather than just raw material prices.

**3.** I would use reliable, real-world engineering sources rather than relying on quick internet searches. I would start by looking up official industry standards (like ASME or ISO guidelines for hand tools) and engineering reference books. Just as importantly, I would talk directly with experienced machinists, manufacturing engineers, and senior coworkers on the shop floor, since they know firsthand what designs are easy or difficult to actually build. I could also reach out to material and tooling suppliers for technical advice, or take hands-on machine shop and CAD/CAM training workshops to build practical skills.

**4.** Lifelong learning is essential in engineering because software, materials, manufacturing methods, and industry standards are constantly changing. What is learned in college is a foundation and not everything we will ever need to know. Throughout my career, I plan to keep learning by staying curious on the job, asking questions to more experienced engineers and machinists, and staying involved in professional engineering groups. Whenever I run into a new design problem or manufacturing challenge, I want to treat it as an opportunity to pick up new technical skills rather than sticking only to what I already know.