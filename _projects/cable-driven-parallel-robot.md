---
title: "Modelling and control of an underactuated cable-driven parallel robot"
category: research   # self | academic | research | industrial | student-teams
order: 3   # position within its category
dates: "January 2024 – June 2024"
context: "Research Project Intern, Continuum Dynamics and Control Lab, IIT Bombay"
supervisor: "Supervisor: Prof. Vivek Natarajan"
tools:
  - "SolidWorks"
  - "3D printing"
  - "LabVIEW FPGA"
  - "NI myRIO"
  - "Stepper motor control"
  - "Arduino"
  - "Python"
thumbnail: "/images/projects/cable-driven-robot.png"   # card picture / GIF; blank shows a placeholder
excerpt: "Design, fabrication and control of an underactuated cable-driven parallel robot."
links:
  - title: "Publication: arXiv abstract"
    url: "https://arxiv.org/abs/2506.18526"
  - title: "Publication: Indian Control Conference 2024 PDF"
    url: "https://controlsociety.org/ICC24/files/0194.pdf"

# ---------------------------------------------------------------------------
# MEDIA - fill these in later. Put files in images/projects/cable-driven-parallel-robot/ and
# files/projects/cable-driven-parallel-robot/. Delete the [] and uncomment/copy the example lines.
# Until then the page shows a "coming soon" box for each section.
# ---------------------------------------------------------------------------
gallery: []
#  - image: /images/projects/cable-driven-parallel-robot/photo-1.jpg     # .jpg / .png / .gif
#    caption: "Short caption"
videos: []
#  - youtube: VIDEO_ID                              # from https://youtu.be/VIDEO_ID
#    title: "Experiment run"
#  - url: https://drive.google.com/...              # any other video link
#    title: "Simulation video"
#  - file: /files/projects/cable-driven-parallel-robot/clip.mp4          # small files only (<100 MB)
documents: []
#  - title: "Final report"
#    url: /files/projects/cable-driven-parallel-robot/report.pdf         # or a full https:// link
#    type: PDF                                      # PDF, PPT, ...
---

## Overview

The experimental platform consists of an aluminium-frame cubic structure with an acrylic top plate, three closed-loop stepper motors, Dyneema cables, an NI myRIO controller and a cylindrical end effector. Commands from the NI myRIO drive the three stepper motors, each of which rotates a spool mounted on its shaft to vary the length of the cable attached to the end effector. Coordinated changes in the three cable lengths control the position and motion of the end effector within the workspace. The setup is designed to experimentally test and validate stabilization and motion-planning algorithms developed for cable-driven robotic systems.

## Design and actuation

- Designed the actuator layout of the underactuated cable-driven parallel robot; performed motor sizing based on peak cable tension and 1 m/s payload speed, and procured closed-loop stepper motors and shaft-compatible flexible couplings through market surveys.
- Designed, 3D-printed, assembled and tested custom winch drums with Dyneema cables for precise cable-length actuation with minimal slip and backlash, achieving ±5 mm trajectory-tracking repeatability.

## Control and validation

- Developed LabVIEW FPGA-based pulse-frequency-modulated control for synchronized operation of the 3 stepper actuators.
- Experimentally validated motor velocity responses using incremental encoder feedback and Arduino/Python-based data acquisition.

## Dissemination

- Experimental abstract in the Proceedings of the 10th Indian Control Conference (ICC), IISER Bhopal, December 9–11, 2024 (with D. Sorathiya and V. Natarajan).
- Poster presentation at the IRCC Research Symposium / Poster Exhibition, IIT Bombay (May 31, 2024).
- Research demonstrations at TechConnect, IIT Bombay (December 2024 and December 2025).
