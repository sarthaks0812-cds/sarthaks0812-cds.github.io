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

## Mechanical design and assembly

The experimental setup is an under-constrained cable-driven parallel robot (CDPR). Its main components are winch drums that change the cable lengths, high-precision closed-loop stepper motors, newly designed 360° pulleys, and a lightweight modular frame that defines the workspace.

<figure class="figure-single"><a href="{{ '/images/projects/cable-driven-parallel-robot/hardware-design-cad-and-components.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/hardware-design-cad-and-components.png' | relative_url }}" alt="CAD model of the experimental setup, with the winch drum, closed-loop stepper motor, 360° pulley and modular frame." loading="lazy"></a><figcaption>CAD model of the experimental setup, with the winch drum, closed-loop stepper motor, 360° pulley and modular frame.</figcaption></figure>

## Mathematical modelling

A 2 kg cylindrical end-effector is attached symmetrically to three cables and hangs under gravity. Using the cables, it is pulled up from the floor ($$x = 1$$ m) to a height of $$x = 0.5$$ m in two different ways:

- **Case 1:** the motors turn at a constant angular velocity and stop abruptly at $$x = 0.5$$ m (final state). The motor input is a step.
- **Case 2:** the motors are driven so that the end-effector's velocity, acceleration and jerk are all zero at the start ($$x = 1.0$$ m) and at the end ($$x = 0.5$$ m).

The model includes the elasticity of the cables and air drag on the end-effector. The cables are treated as massless and linear-elastic, and they can only pull. Because the three cables are arranged symmetrically, the end-effector moves only vertically.

<figure class="figure-single"><a href="{{ '/images/projects/cable-driven-parallel-robot/end-effector-free-body-diagram.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/end-effector-free-body-diagram.png' | relative_url }}" alt="Free-body diagram of the end-effector." loading="lazy"></a><figcaption>Free-body diagram of the end-effector.</figcaption></figure>

### Equations of motion

The vertical distance $$x$$ of the end-effector is measured downward from the reference line through the pulleys. Each cable spans a horizontal distance $$L - r_0$$, so its stretched length and its angle $$\theta$$ with the horizontal are

$$
d(x) = \sqrt{x^2 + (L - r_0)^2}, \qquad \sin\theta = \frac{x}{\sqrt{x^2 + (L - r_0)^2}}
$$

The winch sets each cable's natural (unstretched) length $$l$$. A cable is in tension only when it is stretched, $$l < d = x/\sin\theta$$. Its tension is then $$T = \frac{EA}{l}\,(d - l)$$, and its vertical pull on the end-effector is $$T\sin\theta = \frac{EA}{l}\,(x - l\sin\theta)$$.

**Cables taut** $$\left(l < \dfrac{x}{\sin\theta}\right)$$:

$$
\ddot{x} = g \;-\; \frac{3\,EA}{m\,l}\,\big(x - l\sin\theta\big) \;-\; \frac{\rho_a C_d A_p}{2m}\,\dot{x}\,\lvert\dot{x}\rvert
$$

**Cables slack** $$\left(l \ge \dfrac{x}{\sin\theta}\right)$$: only gravity and drag act,

$$
\ddot{x} = g \;-\; \frac{\rho_a C_d A_p}{2m}\,\dot{x}\,\lvert\dot{x}\rvert
$$

Gravity acts fully along $$x$$, which points downward. The drag term always opposes the velocity.

### Angular velocity of the actuators

The drum winds in cable to raise the end-effector, and the motor's angular velocity is the rate of change of cable length divided by the drum radius $$r_{act}$$. Here $$t_f$$ is the duration of the motion.

**Case 1 (constant speed):** the cable has to shorten from its length at $$x = 1$$ m to its length at $$x = 0.5$$ m in time $$t_f$$:

$$
\omega = \frac{\sqrt{1^2 + (L - r_0)^2} - \sqrt{0.5^2 + (L - r_0)^2}}{r_{act}\,t_f}
$$

**Case 2 (smooth start and stop):** let $$s(t) = 1 - x(t)$$ be the height gained, with upward positive, and prescribe its acceleration as

$$
\ddot{s}(t) = a(t) =
\begin{cases}
a_0\left(1 - \cos\dfrac{4\pi t}{t_f}\right), & 0 \le t \le \dfrac{t_f}{2} \\[2ex]
-\,a_0\left(1 - \cos\dfrac{4\pi t}{t_f}\right), & \dfrac{t_f}{2} < t \le t_f
\end{cases}
$$

This profile gives zero acceleration and zero jerk at $$t = 0$$, $$t_f/2$$ and $$t_f$$, and zero velocity at both ends. The height gained is $$s(t_f) = a_0 t_f^2/4$$, so a 0.5 m lift needs $$a_0 = 2/t_f^2$$ (in m/s², with $$t_f$$ in seconds). The required cable length and motor speed follow from the trajectory:

$$
l(t) = \sqrt{x(t)^2 + (L - r_0)^2}, \qquad \omega(t) = -\frac{1}{r_{act}}\,\frac{dl}{dt}
$$

where $$\omega$$ is positive while the drum winds cable in.

<details markdown="block">
<summary><strong>Notation</strong></summary>

| Symbol | Meaning |
|---|---|
| $$x$$ | vertical distance of the end-effector below the reference line (top of the platform) |
| $$l,\ l(t)$$ | natural (unstretched) length of a cable, set by the winch |
| $$d$$ | stretched length of a cable |
| $$\theta$$ | angle between a cable and the horizontal |
| $$L$$ | horizontal distance from a pulley to the end-effector's axis |
| $$r_0$$ | radius of the cylindrical end-effector |
| $$m$$ | mass of the end-effector (2 kg) |
| $$T$$ | cable tension |
| $$EA$$ | axial stiffness of a cable (Young's modulus × cross-section area) |
| $$g$$ | acceleration due to gravity |
| $$\rho_a$$ | density of air |
| $$C_d$$ | drag coefficient of the end-effector |
| $$A_p$$ | projected area of the end-effector in the direction of motion |
| $$\omega$$ | angular velocity of the motor |
| $$r_{act}$$ | radius of the winch drum |
| $$t_f$$ | duration of the motion |
| $$s(t),\ a(t)$$ | height gained by the end-effector, and its acceleration (upward positive) |
| $$a_0$$ | amplitude of the acceleration profile in Case 2 |

</details>

### Simulation results

The plots show the end-effector's vertical distance $$x$$ from the top of the platform over time, from numerical simulation of the model above. In Case 2 the actual trajectory deviates less from the desired one than in Case 1.

<div class="gallery-grid">
<figure><a href="{{ '/images/projects/cable-driven-parallel-robot/simulation-case-1-x-vs-time.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/simulation-case-1-x-vs-time.png' | relative_url }}" alt="Case 1: x vs. time (constant motor speed, abrupt stop)" loading="lazy"></a><figcaption>Case 1: x vs. time (constant motor speed, abrupt stop)</figcaption></figure>
<figure><a href="{{ '/images/projects/cable-driven-parallel-robot/simulation-case-2-x-vs-time.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/simulation-case-2-x-vs-time.png' | relative_url }}" alt="Case 2: x vs. time (zero velocity, acceleration and jerk at start and end)" loading="lazy"></a><figcaption>Case 2: x vs. time (zero velocity, acceleration and jerk at start and end)</figcaption></figure>
</div>

## Testing and validation of the stepper motor's response

To verify the accuracy and precision of the motor at both high and low speeds, the motor's speed was recorded over time with an encoder. The test setup consisted of:

- a closed-loop stepper motor and a T60 closed-loop stepper driver
- a Raspberry Pi 4
- a magnetic incremental encoder, connected to the motor through a flexible coupling
- an Arduino UNO
- a PC data logger

The Raspberry Pi sent the desired angular speed to the driver as step/direction pulse signals, whose frequency sets the speed. The duty cycle was kept at 50%, and the number of pulses sent in every 20 ms interval was changed. The motor was tested with two types of command: a step input and a sine input.

<figure class="figure-single"><a href="{{ '/images/projects/cable-driven-parallel-robot/motor-testing-circuit.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/motor-testing-circuit.png' | relative_url }}" alt="Motor testing circuit: Raspberry Pi 4, T60 closed-loop driver, stepper motor, flexible coupling, encoder, Arduino UNO and data logger." loading="lazy"></a><figcaption>Motor testing circuit: Raspberry Pi 4, T60 closed-loop driver, stepper motor, flexible coupling, encoder, Arduino UNO and data logger.</figcaption></figure>

The plots show the motor's angular speed over time for the step and sine inputs. The measured speed stays mostly within about ±5% of the commanded speed. The occasional spikes in RPM come from encoder errors and the discrete measurements.

<div class="gallery-grid">
<figure><a href="{{ '/images/projects/cable-driven-parallel-robot/motor-speed-step-input.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/motor-speed-step-input.png' | relative_url }}" alt="Angular speed vs. time: step input" loading="lazy"></a><figcaption>Angular speed vs. time: step input</figcaption></figure>
<figure><a href="{{ '/images/projects/cable-driven-parallel-robot/motor-speed-sine-input.png' | relative_url }}"><img src="{{ '/images/projects/cable-driven-parallel-robot/motor-speed-sine-input.png' | relative_url }}" alt="Angular speed vs. time: sine input" loading="lazy"></a><figcaption>Angular speed vs. time: sine input</figcaption></figure>
</div>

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
