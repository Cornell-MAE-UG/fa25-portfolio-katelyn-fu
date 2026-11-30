---
layout: project
title: MAE 3270 Design Project
description: The goal of this project is to design a non-ratcheting, 3/8 inch drive horrizontally indicating torque wrench rated for 600 in-lbf.
image: /assets/images/3270-final-project-photo.png
---

### The Baseline Design:

5.1.1 Results:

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


5.1.2 Questions:
1. The hand calculation yields a nominal mximum normal stress of 35.56 ksi whereas the FEM analysis shows a higher peack normal stress of 96.93 ksi. They differ significantly because simple beam theory assumes a smooth, uniform cross-section all the way to a rigid support and ignores local geometry. In constrast, the 3D FEM model captures the severe geometric discontinuity (stress concentration factor) at the 90 degree sharp corner where the 3/8 in square drive trasitions into the flat surface of the handle which causes a localized stress spike.
2. The hand calculation predicts a tip deflection of 0.421 in, while the FEM analysis predicts a slightly higher deflection of 0.5701 in. This difference occurs because hand calculations assume an infinitely rigid built-in support exactly at the drive centerline. The 3D FEM model incorporates the actual boundary conditions (clamping only the upper 0.4 in of the drive) and allows for compliance and slight rotation in the lower portion of the drive block and transverse shear deformation that Euler-Bernoulli beam theory neglects.


### My Design: