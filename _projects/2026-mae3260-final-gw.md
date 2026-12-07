---
layout: project
title: MAE 3260 Final Groupwork
description: This project focuses on aircraft pitch control with the goal of understanding how a pitch controller maintains straight, level flight even when there are disturbances. 
image: /assets/images/airplane.png
---


### Topic of Interest: Aircraft Pitch Control

### Abstract: 

This project focuses on aircraft pitch control. The goal of this project is to understand how a pitch controller maintains straight, level flight even when there are disturbances. We decided on this project because of an interest in aircraft design and control. We have decided to study this system by creating a nonlinear model of the aircraft (linearizing around a trim condition), developing a state-space model of the system with disturbance and sensor noise inputs, and modeling actuators and sensors for the aircraft.

### Students/Roles:

Labhya- Nonlinear model of aircraft (pg 2-4)

Katelyn- State-space model with disturbance and sensor noise inputs (pg 5-7)

Tim- Modeling actuators and sensors for the aircraft, Livescript simulation (pg 8-9)

### My Contribution:

My contribution focused on developing a reduced-order state-space model of the aircraft's longitudinal pitch dynamics. Using the nonlinear equations of motion and aerodynamic parameters of the North American Navion, I derived the linearized state equations governing angle of attack, pitch rate, and pitch angle.

I incorporated vertical wind gusts into the state equations and sensor measurement noise into the output equations. I also analyzed the eigenvalues of the system to evaluate open-loop stability and demonstrate the need for active feedback control.

### MAE 3260 Concepts Applied:

- Ordinary differential equations

- Linearization about a trim condition

- State-space modeling

- Eigenvalue and stability analysis

- Block diagrams

- Steady-state behavior

- Feedback control

- Command following

- Disturbance rejection

### Report:

<iframe
  src="{{ '/assets/pdfs/MAE3260_FinalReport.pdf' | relative_url }}"
  width="100%"
  height="850px"
  style="border: 1px solid #ccc;">
</iframe>

[Download Full Report (PDF)]({{ '/assets/pdfs/MAE3260_FinalReport.pdf' | relative_url }})

