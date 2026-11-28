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

## Mathematical modelling of the flexible appendage

The full testbench model uses Hamilton's variational principle to capture both the rigid-body motion of the hub and the elastic deformation of the appendages. This section covers the appendage alone. It is modelled as an Euler–Bernoulli beam clamped at the hub, and solved with a MATLAB-based finite element (FEM) model that uses the Galerkin method and Hermite elements.

The formulation is shown in general form, for a beam **without** and **with** a concentrated mass $$M$$ at its free end. At each step, the box **"With a tip mass"** says exactly what changes.

### 1. Governing equation

The transverse deflection $$y(x,t)$$ of a beam of length $$L$$ obeys

$$
\rho A(x)\,\frac{\partial^2 y}{\partial t^2} + \frac{\partial^2}{\partial x^2}\!\left(EI(x)\,\frac{\partial^2 y}{\partial x^2}\right) = f(x,t)
$$

Here $$\rho A(x)$$ is the mass per unit length, $$EI(x)$$ is the bending stiffness, and $$f(x,t)$$ is the distributed external load. For free vibration of a uniform beam ($$f = 0$$):

$$
\frac{\partial^2}{\partial x^2}\!\left(EI\,\frac{\partial^2 y}{\partial x^2}\right) + \rho A\,\frac{\partial^2 y}{\partial t^2} = 0
$$

The clamped end at $$x = 0$$ has zero deflection and zero slope: $$y(0,t) = 0$$, $$\partial y/\partial x\,(0,t) = 0$$. Without a tip mass, the free end at $$x = L$$ carries no bending moment and no shear force:

$$
EI\,\frac{\partial^2 y}{\partial x^2}\bigg|_{x=L} = 0, \qquad \frac{\partial}{\partial x}\!\left(EI\,\frac{\partial^2 y}{\partial x^2}\right)\bigg|_{x=L} = 0
$$

> **With a tip mass:** the moment condition stays the same, but the shear force at the free end now has to accelerate the mass. The point mass is assumed to have no rotary inertia.
>
> $$
> \frac{\partial}{\partial x}\!\left(EI\,\frac{\partial^2 y}{\partial x^2}\right)\bigg|_{x=L} = M\,\frac{\partial^2 y}{\partial t^2}(L,t)
> $$

### 2. Natural frequencies

Separating variables, $$y(x,t) = Y(x)\,e^{i\omega t}$$, turns the free-vibration equation into an eigenvalue problem for the mode shapes $$Y(x)$$ and natural frequencies $$\omega$$. For a uniform beam, define

$$
\beta^4 = \frac{\rho A\,\omega^2}{EI}, \qquad \omega_r = (\beta_r L)^2 \sqrt{\frac{EI}{\rho A\,L^4}}
$$

Applying the boundary conditions gives the **frequency equation** of the cantilever (fixed–free) beam, with roots $$\beta_r L \approx 1.8751,\ 4.6941,\ 7.8548,\ \dots$$

$$
\cos(\beta L)\cosh(\beta L) + 1 = 0
$$

> **With a tip mass:** the shear condition adds one term, with $$m = \rho A$$ the mass per unit length (so $$mL$$ is the beam's mass):
>
> $$
> \cos(\beta L)\cosh(\beta L) + 1 + \frac{M\,(\beta L)}{mL}\Big(\cos(\beta L)\sinh(\beta L) - \sin(\beta L)\cosh(\beta L)\Big) = 0
> $$
>
> Setting $$M = 0$$ recovers the plain cantilever equation. A heavier tip mass lowers every root $$\beta_r L$$.

### 3. Galerkin finite element formulation

**Weak form.** Multiply the eigenvalue equation by a test function $$W(x)$$ that satisfies the clamped conditions $$W(0) = W'(0) = 0$$, and integrate by parts twice. The free-end boundary terms vanish, leaving

$$
\int_0^L \frac{d^2 W}{dx^2}\,EI\,\frac{d^2 Y}{dx^2}\,dx = \omega^2 \int_0^L \rho A\,W(x)\,Y(x)\,dx
$$

The left side represents the beam's stiffness and the right side its inertia.

> **With a tip mass:** the shear boundary term no longer vanishes and adds the tip mass's inertia to the right side:
>
> $$
> \int_0^L \frac{d^2 W}{dx^2}\,EI\,\frac{d^2 Y}{dx^2}\,dx = \omega^2 \left[\int_0^L \rho A\,W\,Y\,dx + M\,W(L)\,Y(L)\right]
> $$

**Discretisation.** The beam is divided into $$n_e$$ elements of length $$h$$. Each node has two degrees of freedom, deflection and slope. Within an element, $$Y(x) \approx \mathbf{N}^e(x)\,\mathbf{Y}^e$$, where $$\mathbf{N}^e$$ is the row of four cubic Hermite shape functions and $$\mathbf{Y}^e$$ holds the element's nodal deflections and slopes. Using the same functions for $$W$$ (Galerkin), the weak form becomes

$$
\sum_{e=1}^{n_e} \mathbf{W}^{eT}\,\mathbf{K}^e\,\mathbf{Y}^e = \omega^2 \sum_{e=1}^{n_e} \mathbf{W}^{eT}\,\mathbf{M}^e\,\mathbf{Y}^e
$$

with the element stiffness and mass matrices

$$
\mathbf{K}^e = \int_0^h EI\,\big(\mathbf{N}^{e\,\prime\prime}\big)^{T}\,\mathbf{N}^{e\,\prime\prime}\,dx, \qquad
\mathbf{M}^e = \int_0^h \rho A(x)\,\big(\mathbf{N}^{e}\big)^{T}\,\mathbf{N}^{e}\,dx
$$

Assembling all elements and removing the two clamped degrees of freedom gives the generalised eigenvalue problem

$$
[K]\{Y\} = \omega^2\,[M]\{Y\}
$$

Its eigenvalues are the squared natural frequencies $$\omega_r^2$$, and its eigenvectors $$\boldsymbol{\phi}_r$$ are the discretised mode shapes.

> **With a tip mass:** $$[K]$$ is unchanged. The only change is that $$M$$ is added to the diagonal entry of $$[M]$$ for the free-end deflection.

**Mode shapes.** The eigenvectors give the shape in which the beam vibrates at each natural frequency. The plots below show three of the mode shapes computed by the FEM model, each scaled so that its largest deflection is 1. Mode $$r$$ crosses zero $$r-1$$ times along the beam, so higher modes are increasingly wavy.

<div class="gallery-grid">
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-1.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-1.png' | relative_url }}" alt="Mode 1" loading="lazy"></a><figcaption>Mode 1</figcaption></figure>
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-2.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-2.png' | relative_url }}" alt="Mode 2" loading="lazy"></a><figcaption>Mode 2</figcaption></figure>
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-5.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/mode-shape-5.png' | relative_url }}" alt="Mode 5" loading="lazy"></a><figcaption>Mode 5</figcaption></figure>
</div>

### 4. Validation against the analytical solution

The values of $$\beta L$$ were computed with the analytical frequency equation and with the FEM model for $$n$$ elements, and compared with the reference values of Laura et al. [1]. In this test case the tip mass $$M_0$$ is 2.6 times the total mass of the beam. The first five modes:

| Mode | Laura et al. [1] | Analytical | FEM ($$n=5$$) | FEM ($$n=100$$) | FEM ($$n=500$$) |
|---|---|---|---|---|---|
| $$(\beta L)_1$$ | 1.01412844 | 1.01412841 | 1.01412849 | 1.01412843 | 1.01414171 |
| $$(\beta L)_2$$ | 3.97037033 | 3.97037030 | 3.97088716 | 3.97037032 | 3.97037388 |
| $$(\beta L)_3$$ | 7.09502787 | 7.09502786 | 7.10435852 | 7.09502793 | 7.09502752 |
| $$(\beta L)_4$$ | 10.22862612 | 10.22862612 | 10.28303142 | 10.22862651 | 10.22862594 |
| $$(\beta L)_5$$ | 13.36595169 | 13.36595167 | 13.53506118 | 13.36595317 | 13.36595198 |

With only 5 elements, the error grows with mode number, to about 1.3% for the fifth mode. With 100 elements, all five modes agree with the analytical values to better than 0.0001%.

[1] P. A. A. Laura, J. L. Pombo and E. A. Susemihl, "A note on the vibrations of a clamped-free beam with a mass at the free end," *Journal of Sound and Vibration*, vol. 37, no. 2, pp. 161–168, 1974.

### 5. Modal participation factors and ranking of modes

**Modal expansion.** Any deflection profile of the beam at an instant $$t = t_0$$ can be written as a combination of its mode shapes $$\phi_i(x)$$:

$$
y(x,t_0) = \sum_i A_i\,\phi_i(x)
$$

The **modal participation factor** $$A_i$$ measures how much mode $$i$$ contributes. The mode shapes are orthogonal with respect to the mass, which in discrete form is

$$
\boldsymbol{\phi}_i^{T}\,[M]\,\boldsymbol{\phi}_j = 0, \qquad i \neq j
$$

So each factor can be found with a mass-weighted inner product:

$$
A_i = \frac{\langle y(x,t_0),\, \phi_i(x)\rangle_m}{\langle \phi_i(x),\, \phi_i(x)\rangle_m}, \qquad
\langle f, g\rangle_m = \int_0^L f(x)\,m(x)\,g(x)\,dx
$$

> **With a tip mass:** the inner product gains a term for the tip mass. Only with this term are the mode shapes orthogonal.
>
> $$
> \langle f, g\rangle_m = \int_0^L f(x)\,m(x)\,g(x)\,dx + M\,f(L)\,g(L)
> $$
>
> The discrete formulas below need no change, because $$[M]$$ already contains the tip mass.

**Over time.** In the FEM model, let $$\mathbf{y}(t)$$ be the vector of nodal deflections and slopes at time $$t$$, taken from the simulated vibration response of the beam to planned or unplanned cart inputs. The participation of mode $$i$$ is

$$
a_i(t) = \frac{\boldsymbol{\phi}_i^{T}\,[M]\,\mathbf{y}(t)}{\boldsymbol{\phi}_i^{T}\,[M]\,\boldsymbol{\phi}_i}
$$

Repeating this for every retained mode $$i = 1, \dots, n_{\text{modes}}$$ and every time step $$t_1, \dots, t_T$$ fills the matrix

$$
\mathbf{A} =
\begin{bmatrix}
a_1(t_1) & a_1(t_2) & \cdots & a_1(t_T) \\
a_2(t_1) & a_2(t_2) & \cdots & a_2(t_T) \\
\vdots & \vdots & \ddots & \vdots \\
a_{n_{\text{modes}}}(t_1) & a_{n_{\text{modes}}}(t_2) & \cdots & a_{n_{\text{modes}}}(t_T)
\end{bmatrix}
\in \mathbb{R}^{\,n_{\text{modes}} \times T}
$$

**Ranking the modes.** Each row of $$\mathbf{A}$$ is the time history of one mode. Its L2 norm gives a single **modal contribution** value per mode:

$$
c_i = \lVert \mathbf{a}_i \rVert_2 = \sqrt{\sum_{t=t_1}^{t_T} a_i(t)^2}
$$

Sorting the modes by $$c_i$$ shows which ones dominate the response, and therefore how many need to be kept in a reduced-order model. For the comparison to be fair, the mode shapes are mass-normalised ($$\boldsymbol{\phi}_i^{T}[M]\boldsymbol{\phi}_i = 1$$). Otherwise, rescaling a mode shape would change its $$c_i$$.

**Reconstruction test.** To check the participation-factor calculation, the factors $$A_i$$ were computed for an arbitrary deflection profile

$$
y(x,t_0) = \sin\!\left(0.5\pi\,\frac{x}{L}\right) + 0.5\,\sin\!\left(3\pi\,\frac{x}{L}\right)
$$

using the mass-weighted inner product above. The profile was then rebuilt from the first $$N$$ modes,

$$
y_N(x) = \sum_{i=1}^{N} A_i\,\phi_i(x),
$$

for $$N$$ = 1, 2, 3, 4, 10 and 20, and compared with the original. The first two modes capture only the overall bending, four modes reproduce the main waves, and twenty modes match the profile almost everywhere. A small mismatch remains near the clamp. The test profile has a non-zero slope at $$x = 0$$, but every mode shape has zero slope there, so no finite sum of modes can match it exactly at the clamp.

<div class="gallery-grid">
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-2-modes.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-2-modes.png' | relative_url }}" alt="Sum of the first 2 modes" loading="lazy"></a><figcaption>Sum of the first 2 modes</figcaption></figure>
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-4-modes.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-4-modes.png' | relative_url }}" alt="Sum of the first 4 modes" loading="lazy"></a><figcaption>Sum of the first 4 modes</figcaption></figure>
<figure><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-20-modes.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/reconstruction-first-20-modes.png' | relative_url }}" alt="Sum of the first 20 modes" loading="lazy"></a><figcaption>Sum of the first 20 modes</figcaption></figure>
</div>

## Experimental system identification

### Young's modulus

Young's modulus was determined experimentally from the fundamental natural frequency of the beam, tested as a plain cantilever without a tip mass. The free end was displaced by hand and released, and the free-vibration response was recorded with a laser displacement sensor. A Fast Fourier Transform (FFT) of the time-domain signal gives the fundamental frequency $$f_1$$, and $$\omega_1 = 2\pi f_1$$.

For a uniform cantilever, the fundamental natural frequency is

$$
\omega_1 = \lambda_1^2 \sqrt{\frac{EI}{\rho A L^4}}, \qquad \lambda_1 = 1.8751
$$

where $$\lambda_1 = \beta_1 L$$ is the first root of the cantilever frequency equation in Section 2. Rearranging gives

$$
E = \left(\frac{\rho A}{I}\right)\left(\frac{\omega_1^2 L^4}{\lambda_1^4}\right)
$$

The cross-section properties $$A = bt$$ and $$I = bt^3/12$$ come from the measured width $$b$$ and thickness $$t$$. The density $$\rho$$ was found from the measured mass of the beam and its volume, which was estimated from the thickness measurement and the CAD model used to manufacture the beam.

<figure class="figure-single"><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/fft-measured-displacement.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/fft-measured-displacement.png' | relative_url }}" alt="FFT of the measured free-vibration displacement. The peak gives the fundamental frequency." loading="lazy"></a><figcaption>FFT of the measured free-vibration displacement. The peak gives the fundamental frequency.</figcaption></figure>

### Damping ratio by logarithmic decrement

After the initial excitation, the beam oscillates with an exponentially decaying amplitude. The logarithmic decrement $$\delta$$ is the natural log of the ratio of two peak amplitudes $$k$$ cycles apart:

$$
\delta = \frac{1}{k}\,\ln\!\left(\frac{X_i}{X_{i+k}}\right)
$$

where $$X_i$$ and $$X_{i+k}$$ are the peak amplitudes at cycles $$i$$ and $$i+k$$. The damping ratio follows as

$$
\zeta = \frac{\delta}{\sqrt{(2\pi)^2 + \delta^2}}
$$

The recorded signal was not filtered into individual modes, so this gives the damping ratio of the **fundamental mode**, which dominates the free response.

### Simulation vs. measurement

The measured tip displacement of the beam was compared with the response of the Simscape model. The input was a step in the hub speed from a constant 1 RPM to 0 RPM, applied at about 40 s. The lower plot shows the difference between each measured and simulated peak, $$pk_{Exp} - pk_{Sim}$$. It stays within about 1.3 mm.

<figure class="figure-single"><a href="{{ '/images/projects/satellite-testbench-flexible-appendages/tip-displacement-measured-vs-simscape.png' | relative_url }}"><img src="{{ '/images/projects/satellite-testbench-flexible-appendages/tip-displacement-measured-vs-simscape.png' | relative_url }}" alt="Top: measured and simulated (Simscape) tip displacement after the hub speed steps from 1 RPM to 0 RPM. Bottom: deviation between measured and simulated peaks." loading="lazy"></a><figcaption>Top: measured and simulated (Simscape) tip displacement after the hub speed steps from 1 RPM to 0 RPM. Bottom: deviation between measured and simulated peaks.</figcaption></figure>

## Experimental work

- Integrated Micro-Epsilon laser displacement sensors with NI CompactRIO and LabVIEW for real-time vibration monitoring; identified elastic and damping properties through FFT-based frequency estimation on time-domain sensor data.
- Selected a 100:1 harmonic-drive reducer to resolve the motor-load inertia mismatch, achieving an inertia ratio below 20, improving holding stiffness, and reducing costs by 67%.
- Characterized PWM and motor-control pulse signals using digital oscilloscopes, measuring switching frequency, duty cycle, pulse width and timing consistency to troubleshoot actuator interfaces and verify control-signal integrity.
