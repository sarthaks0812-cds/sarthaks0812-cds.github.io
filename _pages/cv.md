---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<p><a class="btn" href="{{ base_path }}/files/Sarthak-Sahoo-CV.pdf"><i class="fa-solid fa-download" aria-hidden="true"></i> Download CV (PDF)</a></p>

## Education

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">University of Michigan, Ann Arbor, USA</h3><span class="entry__date">August 2026 – May 2028</span></div>
<p class="entry__sub">Master of Science, Robotics</p>

**Coursework:** Mathematics for Robotics, Vehicle Control Systems, Automatic Control
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">National Institute of Technology Rourkela, India</h3><span class="entry__date">November 2020 – June 2024</span></div>
<p class="entry__sub">Bachelor of Technology, Mechanical Engineering &middot; GPA: 3.81/4.00</p>

**Coursework:** System dynamics and control, Mechatronics, Mechanical vibrations, Dynamics of machinery, Mathematical methods, Machine drawing and solid modeling
</div>

## Work Experience

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">Precision Systems Design Lab, University of Michigan</h3><span class="entry__date">October 2026 – Present</span></div>
<p class="entry__sub">Graduate Research Student &middot; Ann Arbor, USA &middot; Supervisor: Prof. Shorya Awtar</p>

- Developing ZVD input-shaping-based feedforward control strategies for precise x-y motion at the nanometer scale.
- Performing system identification and control design for a 2-axis flexure-based nano-positioning stage, using experimental frequency response function (FRF) analysis (Bode plots) to characterize structural vibrations and cross-axis coupling.
- Developing MATLAB/Simulink models and using dSPACE hardware to drive electromagnetic voice-coil actuators and record stage responses through capacitive displacement probes.
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">Indian Institute of Technology Bombay (Continuum Dynamics and Control Lab)</h3><span class="entry__date">February 2025 – July 2026</span></div>
<p class="entry__sub">Junior Research Fellow &middot; Mumbai, India &middot; Supervisor: Prof. Vivek Natarajan</p>

- Developed a MATLAB-based FEM model of 1D Euler–Bernoulli beams using the Galerkin method and Hermite elements, predicting natural frequencies within 0.1% of analytical values and estimating simulation-based modal participation factors.
- Integrated Micro-Epsilon laser displacement sensors with NI CompactRIO and LabVIEW for real-time vibration monitoring; identified elastic and damping properties through FFT-based frequency estimation on time-domain sensor data.
- Selected a 100:1 harmonic-drive reducer to resolve motor-load inertia mismatch, achieving an inertia ratio below 20, improving holding stiffness, and reducing costs by 67%.
- Characterized PWM and motor-control pulse signals using digital oscilloscopes, measuring switching frequency, duty cycle, pulse width, and timing consistency to troubleshoot actuator interfaces and verify control signal integrity.
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">Bajaj Auto Limited</h3><span class="entry__date">August 2024 – December 2024</span></div>
<p class="entry__sub">Graduate Trainee Engineer &middot; Pune, India &middot; Manager: Mr. Rajesh Mangrule</p>

- Extended the tool life of a spring-plunger inductive proximity sensor poka-yoke for Woodruff key detection from 1 to 4 days by reducing spring stiffness and optimizing plunger geometry.
- Improved inspection reliability of a valve collet press system by 20% through systematic root-cause analysis, functional GD&T drawing studies, SPC on 200 samples, and laser sensor recalibration, applying TPM and quality tools throughout.
- Optimized fuel leak testing rigs by refining pneumatic control logic and pressure settling time, reducing cycle time from 21 s to 17 s and enhancing line productivity.
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">National Institute of Technology Rourkela (Machine Intelligence and Robotics Lab)</h3><span class="entry__date">November 2023 – June 2024</span></div>
<p class="entry__sub">Undergraduate Research Assistant &middot; Remote &middot; Supervisor: Prof. Anup Nandy</p>

- Designed and prototyped a wheeled dual-arm mobile social robot, considering user height and bot stability; integrated wheel motors for omnidirectional movement and arm motors for 2-DOF manipulation via UART protocol.
- Modeled the 2-DOF arm in MATLAB Simscape Multibody; derived kinematics using the geometric method and dynamics using the Euler–Lagrange method, and validated the model.
- The novelty of this approach for children with autism spectrum disorder led to a granted Indian patent (2026).
</div>

## Internship Experience

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">Indian Institute of Technology Bombay (Continuum Dynamics and Control Lab)</h3><span class="entry__date">January 2024 – June 2024</span></div>
<p class="entry__sub">Research Project Intern &middot; Mumbai, India &middot; Supervisor: Prof. Vivek Natarajan</p>

- Designed the actuator layout of an underactuated cable-driven parallel robot; performed motor sizing based on peak cable tension and 1 m/s payload speed, and procured closed-loop stepper motors and shaft-compatible flexible couplings through market surveys.
- Designed, 3D-printed, assembled, and tested custom winch drums with Dyneema cables for precise cable-length actuation with minimal slip and backlash, achieving ±5 mm trajectory-tracking repeatability.
- Developed LabVIEW FPGA-based pulse-frequency modulated control for synchronized operation of 3 stepper actuators; experimentally validated motor velocity responses using incremental encoder feedback and Arduino/Python-based DAQ.
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">Bajaj Auto Limited</h3><span class="entry__date">May 2023 – July 2023</span></div>
<p class="entry__sub">Summer Intern &middot; Pune, India &middot; Manager: Mr. Rajesh Mangrule</p>

- Evaluated 20+ poka-yoke mechanisms and performed material and information flow mapping across 2 Pulsar assembly conveyors, and documented inspection logic, to improve error-proofing traceability on the MES (Manufacturing Execution System) platform.
- Standardized 15+ UI dashboards for digital production boards and line-stage displays, enabling real-time quality monitoring and reducing manual inspection delays by 10 seconds.
- Received a pre-placement offer (PPO).
</div>

## Projects

Details, pictures and videos for each project are on the [Projects]({{ base_path }}/projects/) page.

{% for category in site.project_categories %}
{% assign items = site.projects | where: "category", category.key | sort: "order" %}
{% if items.size > 0 %}
<h3>{{ category.title }}</h3>
<ul>
{% for project in items %}
  <li><a href="{{ base_path }}{{ project.url }}">{{ project.title }}</a> &mdash; {{ project.context }}{% if project.supervisor != "" %} ({{ project.supervisor }}){% endif %}, <em>{{ project.dates }}</em></li>
{% endfor %}
</ul>
{% endif %}
{% endfor %}

## Patents &amp; Publications

- Sorathiya, D., **Sahoo, S.**, &amp; Natarajan, V. (2025). Design, Fabrication and Control of a Cable-Driven Parallel Robot. Experimental abstract published in the *Proceedings of the 10th Indian Control Conference (ICC)*, IISER Bhopal, India, December 9–11, 2024.
- Anup Nandy, Sougatamoy Biswas, Asim Kumar Naskar, and **Sarthak Sahoo**. *Assistive Robotic System and Method for Enhancing Social Skills in User with Autism Spectrum Disorder*. Indian Patent No. 579221, Indian Patent Office. Granted on January 29, 2026.

## Scientific and Technical Presentations

- **Poster presentation:** Presented the modeling and fabrication of an underactuated cable-driven robot at the IRCC Research Symposium / Poster Exhibition, IIT Bombay, India (May 31, 2024).
- **Research demonstrations:** Presented experimental demonstrations of a cable-driven parallel robot at TechConnect 2024 and 2025, IIT Bombay, India (December 2024 and December 2025).
- **Critical Design Report presentation:** Presented the vehicle's engineering design to the ASME judging panel for the ASME e-Human Powered Vehicle Challenge (e-HPVC 2022), conducted virtually.

## Skills

- **Hardware:** NI CompactRIO / myRIO, Arduino, AC servo drives, Linear motion guides, Stepper motor control
- **CAD and Analysis:** SolidWorks (Certified Professional), CATIA, AutoCAD, ANSYS Structural, Siemens NX
- **Programming:** MATLAB/Simulink, LabVIEW, Python (NumPy, SciPy, Matplotlib)
- **Manufacturing:** DFMA, GD&T, Engineering drawings, 3D printing, Laser cutting, Arc welding, Soldering
- **Productivity Tools:** LaTeX, Microsoft PowerPoint, Word, Excel

## Volunteering and Leadership Experience

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">ASME NIT Rourkela Student Chapter (Team BlueStreak)</h3><span class="entry__date">May 2022 – April 2023</span></div>
<p class="entry__sub">Team Captain &amp; Powertrain subsystem &middot; Rourkela, India</p>

- Led and managed a 25-member interdisciplinary team for ASME e-HPVC India 2023, overseeing vehicle design, manufacturing, and parts procurement, while conducting training sessions for 30+ new recruits to ensure effective knowledge transfer and timely competition delivery.
- Trained junior and sophomore students in fabrication techniques, including manual grinding, electric arc welding, and tube profiling for angled joints using SolidWorks sheet-metal tools, 1:1 scale templates, and precision grinding.
</div>

<div class="entry" markdown="1">
<div class="entry__head"><h3 class="entry__title">National Institute of Technology Rourkela</h3></div>

- Training coordinator for 250+ students and mentor to 10 first-year students.
</div>

## Awards and Honors

- **March 2024:** Secured National Runners Up and Campus Winner position in the OHM Challenge 2024, organized by Bajaj Auto &amp; Chetak Technology Limited among 1500+ teams, for proposing a "Battery parallelism strategy for swappable battery packs".
- **April 2023:** Team BlueStreak 10.0 (under my leadership) secured National Runners Up in the Critical Design Presentation at the ASME e-HPVC India.
- **September 2022:** Secured National Runners Up among 100+ teams at the DecodEV Hackathon 2022, organized by WUElev8 and IIIT Delhi, for an AI-based solution to prevent EV thermal runaway.
- **April 2022:** Team BlueStreak 9.0 secured 2nd in overall design and 3rd in innovation globally in the e-HPVC competition organized by the American Society of Mechanical Engineers (ASME).
- **August 2020:** Awarded an Excellent Grade in the National Anveshika Experimental Skill Test 2020 (national-level experimental physics contest), conducted by CCE IIT Kanpur and the Indian Association of Physics Teachers (IAPT).

## Extra-curricular Activities

- Hindustani classical violinist; Sangeet Bhushan with distinction in practical.
