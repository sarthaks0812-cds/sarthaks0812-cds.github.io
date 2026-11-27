---
title: "Modelling and control of a single-DOF satellite testbench with flexible appendages"
category: research   # self | academic | research | industrial | student-teams
order: 2   # position within its category
dates: "February 2025 – July 2026"
context: "Junior Research Fellow, Continuum Dynamics and Control Lab, IIT Bombay"
supervisor: "Supervisor: Prof. Vivek Natarajan"
tools:
  - "MATLAB"
  - "Simscape Multibody"
  - "LabVIEW FPGA"
  - "NI CompactRIO"
  - "System identification"
  - "FFT"
thumbnail: "/images/projects/satellite-testbench.png"   # card picture / GIF; blank shows a placeholder
excerpt: "Experimental testbench for single-DOF satellite manoeuvres that accounts for vibration of flexible appendages."

# ---------------------------------------------------------------------------
# MEDIA - fill these in later. Put files in images/projects/satellite-testbench-flexible-appendages/ and
# files/projects/satellite-testbench-flexible-appendages/. Delete the [] and uncomment/copy the example lines.
# Until then the page shows a "coming soon" box for each section.
# ---------------------------------------------------------------------------
gallery: []
#  - image: /images/projects/satellite-testbench-flexible-appendages/photo-1.jpg     # .jpg / .png / .gif
#    caption: "Short caption"
videos: []
#  - youtube: VIDEO_ID                              # from https://youtu.be/VIDEO_ID
#    title: "Experiment run"
#  - url: https://drive.google.com/...              # any other video link
#    title: "Simulation video"
#  - file: /files/projects/satellite-testbench-flexible-appendages/clip.mp4          # small files only (<100 MB)
documents: []
#  - title: "Final report"
#    url: /files/projects/satellite-testbench-flexible-appendages/report.pdf         # or a full https:// link
#    type: PDF                                      # PDF, PPT, ...
---

## Overview

Part of the project "Trajectory Control of 1D flexible structures" at the Centre for Systems and Control, IIT Bombay.

The experimental setup consists of a Panasonic servo motor and driver, a Laifual harmonic drive, an aluminium-extrusion satellite hub with an acrylic sheet adaptor, flexible appendages, and a laser displacement sensor. Position commands from an NI myRIO controller are sent to the servo driver, which actuates the rigid hub about the vertical axis through the harmonic drive, providing precise and rigid rotational motion. The laser displacement sensor simultaneously measures the deflection of the flexible appendage. The setup is designed to experimentally test and validate motion-planning algorithms for single-degree-of-freedom satellite manoeuvres while accounting for the vibration of the flexible appendages.

## Modelling and identification

- The model accounts for rigid-body motion and elastic deformation using Hamilton's variational principle.
- Developed a MATLAB-based FEM model of 1D Euler–Bernoulli beams using the Galerkin method and Hermite elements, predicting natural frequencies within 0.1% of analytical values and estimating experimental modal participation factors.

## Experimental work

- Integrated Micro-Epsilon laser displacement sensors with NI CompactRIO and LabVIEW for real-time vibration monitoring; identified elastic and damping properties through FFT-based frequency estimation on time-domain sensor data.
- Selected a 100:1 harmonic-drive reducer to resolve the motor-load inertia mismatch, achieving an inertia ratio below 20, improving holding stiffness, and reducing costs by 67%.
- Characterized PWM and motor-control pulse signals using digital oscilloscopes, measuring switching frequency, duty cycle, pulse width and timing consistency to troubleshoot actuator interfaces and verify control-signal integrity.
