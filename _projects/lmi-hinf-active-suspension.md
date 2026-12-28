---
title: "Robust Constrained H∞ Control of an Active Quarter-Car Suspension under Parametric Uncertainty"
category: academic   # self | academic | research | industrial | student-teams
order: 2   # position within its category
dates: "September 2026 – December 2026"
context: "ME 568 (Vehicle Control Systems) project, University of Michigan"
supervisor: "Supervisor: Prof. Tulga Ersal"
tools:
  - "MATLAB"
  - "YALMIP"
  - "MOSEK"
  - "LMI"
  - "H-infinity control"
thumbnail: "/images/projects/lmi-hinf-active-suspension/passive-vs-active-response.png"   # card picture / GIF; blank shows a placeholder
thumbnail_fit: contain   # contain = show the whole picture on the card; leave blank to fill/crop the card
excerpt: "Constrained H∞ state feedback for a quarter-car active suspension, made robust to ±25% uncertainty in sprung mass, spring and tire stiffness with a polytopic LMI design."

# ---------------------------------------------------------------------------
# MEDIA - fill these in later. Put files in images/projects/lmi-hinf-active-suspension/ and
# files/projects/lmi-hinf-active-suspension/. Delete the [] and uncomment/copy the example lines.
# Until then the page shows a "coming soon" box for each section.
# ---------------------------------------------------------------------------
gallery: []
#  - image: /images/projects/lmi-hinf-active-suspension/photo-1.jpg     # .jpg / .png / .gif
#    caption: "Short caption"
videos: []
#  - youtube: VIDEO_ID                              # from https://youtu.be/VIDEO_ID
#    title: "Experiment run"
#  - url: https://drive.google.com/...              # any other video link
#    title: "Simulation video"
#  - file: /files/projects/lmi-hinf-active-suspension/clip.mp4          # small files only (<100 MB)
documents:
  - title: "Project report: Robust Constrained H∞ Control of an Active Quarter-Car Suspension under Parametric Uncertainty"
    url: /files/projects/lmi-hinf-active-suspension/Sahoo-ME568-robust-constrained-Hinf-active-suspension.pdf
    type: PDF
#  - title: "Final report"
#    url: /files/projects/lmi-hinf-active-suspension/report.pdf         # or a full https:// link
#    type: PDF                                      # PDF, PPT, ...
---

## Overview

An **active suspension** puts a force actuator between the car body and the wheel. Its controller has to balance three things that pull against each other:

- **Ride comfort:** keep the body's vertical acceleration small.
- **Suspension travel:** the stroke between body and wheel is mechanically limited.
- **Road holding:** the tire must stay pressed on the road, so its dynamic load must stay below the static load.

The actuator force is limited too. This project designs a **constrained H∞ state-feedback controller** that minimises the worst-case effect of road disturbances on comfort, while guaranteeing all three limits. It then makes the design **robust** to ±25% uncertainty in the sprung mass, suspension stiffness and tire stiffness.

**Main contributions**

- Derived the constrained H∞ synthesis conditions as linear matrix inequalities (LMIs), with complete proofs: a bounded-real-lemma LMI for comfort, and invariant-ellipsoid LMIs for stroke, tire load and force.
- Showed that the nominal design reaches the **invariant point**, a lower bound on body acceleration that no suspension controller can beat, so its H∞ performance is the best possible.
- Tested the nominal controller on a 125-plant grid covering the ±25% uncertainty: it stays stable but **violates the stroke limit on 7 plants**.
- Developed a **robust polytopic (vertex) design**. Rewriting the model in terms of 1/mₛ makes it multilinear in the uncertain parameters, so LMIs imposed at the 8 corners of the parameter box certify every plant inside it.
- Verified the robust gain at the corners, at 5000 random plants and on the 125-plant grid: **no stroke violations**, with a 13.8% margin.
- Stated clearly what the guarantees cover, and where the results rest on simulation instead.

The model, synthesis and simulations were done in MATLAB, and the LMIs were solved with YALMIP and MOSEK. The full report is linked under **Technical documents** at the bottom of the page.

<details markdown="block">
<summary><strong>Background for beginners: H∞ norm, Lyapunov functions and LMIs</strong></summary>

- **H∞ norm.** For a stable system with input $$w$$ and output $$z$$, the H∞ norm $$\lVert T_{wz}\rVert_\infty$$ is the highest point of its frequency-response magnitude $$\lvert T_{wz}(j\omega)\rvert$$. It is also the largest possible ratio of output energy to input energy, $$\lVert z\rVert_2 / \lVert w\rVert_2$$, over every disturbance. Making it small protects against the worst road input, not just one particular input.
- **Lyapunov function.** A function $$V(x) = x^T P x$$ with $$P \succ 0$$ is like an energy. If it always decreases along the system's motion, the state goes to zero, so the system is stable.
- **LMI.** A linear matrix inequality is a condition "matrix $$\prec 0$$" (negative definite) in which the unknowns appear only linearly. Sets of LMIs are convex, so a semidefinite-programming (SDP) solver finds a solution reliably whenever one exists. The main trick in controller design is rewriting a nonlinear condition as an LMI.
- **Notation.** $$M \succ 0$$ ($$M \prec 0$$) means a symmetric matrix is positive (negative) definite. $$\operatorname{He}(M) = M + M^T$$. A $$\star$$ in a symmetric block matrix stands for the block given by symmetry. $$\lVert w\rVert_2^2 = \int_0^\infty w^T w\,dt$$.

</details>

## 1. Quarter-car model

### Equations of motion

The quarter-car model has two masses that move only vertically. The **sprung mass** $$m_s$$ is one quarter of the car body, and the **unsprung mass** $$m_u$$ is the wheel, hub and brake. They are connected by a spring $$k_s$$, a damper $$c_s$$ and the actuator force $$u$$. The tire is a spring $$k_t$$, and its damping is neglected. With $$z_s$$, $$z_u$$ and $$z_r$$ the body, wheel and road displacements measured from static equilibrium, Newton's second law gives

$$
\begin{aligned}
m_s \ddot{z}_s &= -k_s (z_s - z_u) - c_s (\dot{z}_s - \dot{z}_u) + u \\
m_u \ddot{z}_u &= k_s (z_s - z_u) + c_s (\dot{z}_s - \dot{z}_u) - k_t (z_u - z_r) - u
\end{aligned}
$$

The actuator pushes the two masses apart, so $$u$$ appears with opposite signs. Gravity does not appear because displacements are measured from static equilibrium.

| Symbol | Description | Value |
|---|---|---|
| $$m_s$$ | sprung mass | 320 kg |
| $$m_u$$ | unsprung mass | 40 kg |
| $$k_s$$ | suspension stiffness | 18 000 N/m |
| $$c_s$$ | suspension damping | 1 000 N s/m |
| $$k_t$$ | tire stiffness | 200 000 N/m |
| $$x_{1,\max}$$ | suspension stroke limit | 0.08 m |
| $$x_{2,\max}$$ | tire deflection limit | 0.0177 m |
| $$u_{\max}$$ | actuator force limit | 1 500 N |

The nominal values and limits are taken from Ma et al. [6].

### State-space form

Choose the states as the suspension stroke, the tire deflection and the two absolute velocities [11]:

$$
x = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix}
= \begin{bmatrix} z_s - z_u \\ z_u - z_r \\ \dot{z}_s \\ \dot{z}_u \end{bmatrix}
$$

Then $$\dot{x}_1 = x_3 - x_4$$ and $$\dot{x}_2 = x_4 - \dot{z}_r$$. The road enters only through its **velocity**, so the disturbance is $$w(t) = \dot{z}_r(t)$$, and

$$
\dot{x} = A x + B_u u + B_w w, \qquad
A = \begin{bmatrix}
0 & 0 & 1 & -1 \\
0 & 0 & 0 & 1 \\
-\frac{k_s}{m_s} & 0 & -\frac{c_s}{m_s} & \frac{c_s}{m_s} \\
\frac{k_s}{m_u} & -\frac{k_t}{m_u} & \frac{c_s}{m_u} & -\frac{c_s}{m_u}
\end{bmatrix}, \quad
B_u = \begin{bmatrix} 0 \\ 0 \\ \frac{1}{m_s} \\ -\frac{1}{m_u} \end{bmatrix}, \quad
B_w = \begin{bmatrix} 0 \\ -1 \\ 0 \\ 0 \end{bmatrix}
$$

### Performance output and constraints

Ride comfort is measured by the body acceleration, which from the first equation of motion is

$$
z_1 = \ddot{z}_s = C_1 x + D_1 u, \qquad
C_1 = \begin{bmatrix} -\frac{k_s}{m_s} & 0 & -\frac{c_s}{m_s} & \frac{c_s}{m_s} \end{bmatrix}, \quad
D_1 = \frac{1}{m_s}
$$

The time-domain limits are

$$
\lvert x_1(t)\rvert \le x_{1,\max}, \qquad \lvert x_2(t)\rvert \le x_{2,\max}, \qquad \lvert u(t)\rvert \le u_{\max}
$$

**Where the tire limit comes from.** The dynamic tire force is $$k_t x_2$$, so the total force between tire and road is $$(m_s + m_u) g - k_t x_2$$. The tire stays on the road as long as this is positive. As in [1] and [6], the bound is imposed symmetrically:

$$
\lvert k_t x_2\rvert \le (m_s + m_u) g
\quad\Longleftrightarrow\quad
\lvert x_2\rvert \le x_{2,\max} = \frac{(m_s + m_u) g}{k_t} = 0.01766 \text{ m (nominal)}
$$

The two state limits are written as normalised outputs, $$C_{21} = \begin{bmatrix} 1/x_{1,\max} & 0 & 0 & 0 \end{bmatrix}$$ and $$C_{22} = \begin{bmatrix} 0 & 1/x_{2,\max} & 0 & 0 \end{bmatrix}$$, so that the constraints read $$\lvert C_{21} x\rvert \le 1$$ and $$\lvert C_{22} x\rvert \le 1$$.

## 2. The passive suspension

**Modes.** With $$u = 0$$, the open-loop poles are $$-12.736 \pm 72.279j$$ and $$-1.327 \pm 7.103j$$. All lie in the left half-plane, so the passive suspension is stable. The first pair is the **wheel-hop mode**, at 11.68 Hz with damping ratio 0.174, where the wheel bounces on the tire spring. The second pair is the **body-bounce mode**, at 1.15 Hz with damping ratio 0.184, where the body moves on the suspension spring.

**Frequency response.** The transfer function from road velocity to body acceleration is $$T_{wz_1}(s) = C_1 (sI - A)^{-1} B_w$$. It has a large peak at the body mode and a smaller one at wheel hop. The passive H∞ norm is $$\lVert T_{wz_1}\rVert_\infty = 21.40\ \text{s}^{-1}$$, at 1.156 Hz. For example, a sinusoidal road velocity of amplitude 0.1 m/s at that frequency gives about 2.14 m/s² of body acceleration.

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/passive-frequency-response.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/passive-frequency-response.png' | relative_url }}" alt="Passive frequency response from road velocity to body acceleration" loading="lazy"></a><figcaption>Passive frequency response from road velocity to body acceleration, with the body-bounce and wheel-hop frequencies marked.</figcaption></figure>

### The invariant point: a limit no controller can beat

Adding the two equations of motion cancels the spring, damper and actuator forces, because they act between the masses:

$$
m_s \ddot{z}_s + m_u \ddot{z}_u = k_t (z_r - z_u)
$$

In the Laplace domain this is $$m_s s^2 Z_s = k_t Z_r - (m_u s^2 + k_t) Z_u$$. At the frequency $$\omega_1 = \sqrt{k_t/m_u}$$ the bracket vanishes, so the wheel motion drops out and $$m_s \ddot{Z}_s = k_t Z_r$$. Using $$W = j\omega_1 Z_r$$:

$$
\lvert T_{wz_1}(j\omega_1)\rvert = \frac{k_t}{m_s \omega_1} = \frac{\sqrt{k_t m_u}}{m_s}
$$

This holds for **any** force acting between the two masses. So no controller of this kind can make $$\lVert T_{wz_1}\rVert_\infty$$ smaller than $$\sqrt{k_t m_u}/m_s$$, which is $$8.84\ \text{s}^{-1}$$ at 11.25 Hz for the nominal car. Every frequency response on this page passes through this point.

**Controllability.** The controllability matrix $$\begin{bmatrix} B_u & AB_u & A^2B_u & A^3B_u \end{bmatrix}$$ has full rank 4, so the actuator can steer every state. Its condition number, $$7.61 \times 10^6$$, comes from the very different scales of the states (metres vs. metres per second). That is why the LMIs are solved in scaled coordinates.

### Road input and performance measures

The test road is the isolated half-cosine bump of [6], of height $$A_b = 0.1$$ m and length $$L = 5$$ m, driven over at $$V = 40$$ km/h, which takes $$T_b = L/V = 0.45$$ s:

$$
z_r(t) = \frac{A_b}{2}\left[1 - \cos\left(\frac{2\pi V}{L}t\right)\right], \qquad
w(t) = \frac{A_b \pi V}{L}\,\sin\left(\frac{2\pi V}{L}t\right), \qquad 0 \le t \le T_b
$$

and zero otherwise. The peak road velocity is 0.698 m/s, and the disturbance energy is $$\lVert w\rVert_2^2 = (A_b\pi V/L)^2\,T_b/2 = 0.1097\ \text{m}^2/\text{s}$$.

The controllers are compared over $$0 \le t \le 3$$ s by the peak stroke $$x_{1,pk}$$, the peak and RMS body acceleration $$a_{s,pk}$$ and $$a_{s,rms}$$, the peak force $$u_{pk}$$, and the **relative dynamic tire load**

$$
\eta_t(t) = \frac{k_t x_2(t)}{(m_s + m_u) g} = \frac{x_2(t)}{x_{2,\max}}
$$

which is signed: $$\eta_t > 0$$ means the tire is unloaded, and it leaves the road at $$\eta_t = +1$$.

On the bump, the passive suspension reaches a peak stroke of **9.84 cm, 23% over the 8 cm limit**. The tire load stays within its limit ($$\eta_{t,pk} = 0.560$$). Peak and RMS body acceleration are 6.59 and 1.98 m/s².

## 3. Constrained H∞ state feedback

With full-state feedback $$u = Kx$$, the closed loop is

$$
\dot{x} = A_{cl}\,x + B_w w, \quad z_1 = C_{cl}\,x, \qquad A_{cl} = A + B_u K, \quad C_{cl} = C_1 + D_1 K
$$

**Goal.** For a level $$\gamma > 0$$, the closed loop should be stable and, starting from rest, satisfy

$$
\lVert z_1\rVert_2 < \gamma\,\lVert w\rVert_2 \quad \text{for every disturbance } w \ne 0
\qquad\Longleftrightarrow\qquad \lVert T_{wz_1}\rVert_\infty < \gamma
$$

while all three limits hold along the response. The synthesis is built from four lemmas.

**Lemma 1 (Schur complement [10]).** For symmetric $$M_{11}$$ and $$M_{22}$$,

$$
\begin{bmatrix} M_{11} & M_{12} \\ M_{12}^T & M_{22} \end{bmatrix} \prec 0
\quad\Longleftrightarrow\quad
M_{22} \prec 0 \ \text{ and } \ M_{11} - M_{12} M_{22}^{-1} M_{12}^T \prec 0
$$

This is the main tool for turning nonlinear (quadratic) terms into larger but linear matrix inequalities.

<details markdown="block">
<summary><strong>Proof</strong></summary>

If $$M_{22} \prec 0$$, the matrix is congruent, via $$\begin{bmatrix} I & -M_{12}M_{22}^{-1} \\ 0 & I \end{bmatrix}$$, to $$\operatorname{diag}(M_{11} - M_{12}M_{22}^{-1}M_{12}^T,\ M_{22})$$, and congruence preserves definiteness. Conversely, $$M_{22} \prec 0$$ is necessary because it is a principal submatrix.

</details>

### H∞ performance as an LMI

**Lemma 2 (Bounded real lemma, state feedback).** Suppose there exist $$Q = Q^T \succ 0$$, $$Y \in \mathbb{R}^{1\times 4}$$ and $$\mu > 0$$ such that

$$
\Phi := \begin{bmatrix}
\operatorname{He}(AQ + B_u Y) & B_w & QC_1^T + Y^T D_1^T \\
\star & -\mu I & 0 \\
\star & \star & -I
\end{bmatrix} \prec 0
$$

Then the gain $$K = YQ^{-1}$$ makes the closed loop stable with $$\lVert T_{wz_1}\rVert_\infty < \gamma = \sqrt{\mu}$$. Moreover, with $$P = Q^{-1}$$ and $$V(x) = x^T P x$$,

$$
\dot{V} + z_1^T z_1 - \gamma^2 w^T w < 0 \quad \text{for all } (x, w) \ne 0
$$

**In plain words:** the "energy" $$V$$ can only grow by the disturbance energy put in, minus the comfort cost paid out. The unknowns $$Q$$, $$Y$$ and $$\mu$$ appear linearly, so this is an LMI.

<details markdown="block">
<summary><strong>Proof</strong></summary>

**Step 1 (dissipation inequality as a matrix inequality).** Along the closed loop, $$\dot{V} = 2x^T P (A_{cl}x + B_w w)$$ and $$z_1^T z_1 = x^T C_{cl}^T C_{cl} x$$. Hence

$$
\dot{V} + z_1^T z_1 - \gamma^2 w^T w =
\begin{bmatrix} x \\ w \end{bmatrix}^T M \begin{bmatrix} x \\ w \end{bmatrix},
\qquad
M = \begin{bmatrix} A_{cl}^T P + P A_{cl} + C_{cl}^T C_{cl} & P B_w \\ B_w^T P & -\gamma^2 I \end{bmatrix}
$$

so the dissipation inequality is equivalent to $$M \prec 0$$.

**Step 2 (convexification).** $$M \prec 0$$ is bilinear in $$(P, K)$$. By Lemma 1, applied to the $$C_{cl}^T C_{cl}$$ term, it is equivalent to

$$
\begin{bmatrix} A_{cl}^T P + P A_{cl} & P B_w & C_{cl}^T \\ \star & -\gamma^2 I & 0 \\ \star & \star & -I \end{bmatrix} \prec 0
$$

Multiply on both sides by $$\operatorname{diag}(Q, I, I)$$ with $$Q = P^{-1}$$ (a congruence, so definiteness is kept). The (1,1) block becomes $$QA_{cl}^T + A_{cl}Q = \operatorname{He}(AQ + B_u KQ)$$, the (1,2) block becomes $$B_w$$, and the (1,3) block becomes $$QC_1^T + QK^T D_1^T$$. Substituting $$Y = KQ$$ and $$\mu = \gamma^2$$ gives $$\Phi$$, which is affine in $$(Q, Y, \mu)$$. Every step is an equivalence.

**Step 3 (stability).** The (1,1) block of $$M$$ gives $$A_{cl}^T P + P A_{cl} \prec -C_{cl}^T C_{cl} \preceq 0$$. With $$P \succ 0$$, $$V$$ is a Lyapunov function for $$\dot{x} = A_{cl}x$$, so $$A_{cl}$$ is Hurwitz.

**Step 4 (L2 gain).** Since $$M \prec 0$$, there is $$\varepsilon > 0$$ with $$M \preceq -\varepsilon I$$, so $$\dot{V} + z_1^T z_1 - \gamma^2 w^T w \le -\varepsilon w^T w$$. Integrating from 0 to $$T$$ with $$x(0) = 0$$:

$$
V(x(T)) + \int_0^T z_1^T z_1\,dt \le (\gamma^2 - \varepsilon) \int_0^T w^T w\,dt
$$

Because $$V \ge 0$$, letting $$T \to \infty$$ gives $$\lVert z_1\rVert_2^2 \le (\gamma^2 - \varepsilon)\lVert w\rVert_2^2 < \gamma^2 \lVert w\rVert_2^2$$ for $$w \ne 0$$.

</details>

### Peak constraints through invariant ellipsoids

The H∞ condition limits **energy**, but the stroke, tire and force limits are on **peak values**. The bridge between the two is a level set of the Lyapunov function, an ellipsoid in the state space:

$$
\Omega(P, \rho) = \{\, x \in \mathbb{R}^4 : x^T P x \le \rho \,\}
$$

The idea: (i) make sure the state never leaves this ellipsoid, and (ii) make sure the limits hold everywhere inside it.

**Lemma 3 (Output peak over an ellipsoid).** For any row vector $$c$$ and $$P = Q^{-1} \succ 0$$,

$$
\max_{x \in \Omega(P,\rho)} \lvert c\,x\rvert^2 = \rho\, c\,Q\,c^T
$$

<details markdown="block">
<summary><strong>Proof</strong></summary>

Write $$cx = (P^{-1/2}c^T)^T (P^{1/2}x)$$. By the Cauchy–Schwarz inequality, $$\lvert cx\rvert^2 \le (cP^{-1}c^T)(x^T P x) \le \rho\,cQc^T$$. Equality holds at $$x^\star = \sqrt{\rho/(cQc^T)}\;Qc^T$$, which satisfies $$x^{\star T} P x^\star = \rho$$ and so lies in $$\Omega(P, \rho)$$.

</details>

**Lemma 4 (Constraint LMIs).** Let $$Q \succ 0$$ and $$Y = KQ$$. Then $$\lvert C_{21}x\rvert < 1$$, $$\lvert C_{22}x\rvert < 1$$ and $$\lvert Kx\rvert < u_{\max}$$ for all $$x \in \Omega(P, \rho)$$ if

$$
\begin{bmatrix} -1 & \sqrt{\rho}\,C_{21}Q \\ \star & -Q \end{bmatrix} \prec 0, \qquad
\begin{bmatrix} -1 & \sqrt{\rho}\,C_{22}Q \\ \star & -Q \end{bmatrix} \prec 0, \qquad
\begin{bmatrix} -1 & \sqrt{\rho}\,Y \\ \star & -u_{\max}^2 Q \end{bmatrix} \prec 0
$$

<details markdown="block">
<summary><strong>Proof</strong></summary>

By Lemma 1 with $$M_{22} = -Q \prec 0$$, the first LMI is equivalent to $$-1 + \rho\,C_{21}QQ^{-1}QC_{21}^T < 0$$, i.e. $$\rho\,C_{21}QC_{21}^T < 1$$, and Lemma 3 then gives $$\lvert C_{21}x\rvert < 1$$ on the ellipsoid. The second is identical. For the force, $$u = Kx$$ with $$K = YQ^{-1}$$, so by Lemma 3, $$\max_\Omega \lvert u\rvert^2 = \rho\,KQK^T = \rho\,YQ^{-1}Y^T$$. By Lemma 1 with $$M_{22} = -u_{\max}^2 Q$$, the third LMI is equivalent to $$\rho\,YQ^{-1}Y^T < u_{\max}^2$$.

</details>

**Lemma 5 (Which disturbances keep the state inside).** Under the conditions of Lemma 2, every trajectory satisfies

$$
V(x(t)) \le V(x(0)) + \gamma^2 \int_0^t w^T w\,d\tau \quad \text{for all } t \ge 0
$$

So if $$x(0) = 0$$ and the road disturbance has energy $$\lVert w\rVert_2^2 \le \rho/\gamma^2 = \rho/\mu$$, the state stays in $$\Omega(P, \rho)$$ for all time.

<details markdown="block">
<summary><strong>Proof</strong></summary>

From the dissipation inequality of Lemma 2, $$\dot{V} \le \gamma^2 w^T w - z_1^T z_1 \le \gamma^2 w^T w$$. Integrating from 0 to $$t$$ gives the inequality. With $$x(0) = 0$$ and $$\lVert w\rVert_2^2 \le \rho/\gamma^2$$, $$V(x(t)) \le \gamma^2\lVert w\rVert_2^2 \le \rho$$.

</details>

### The synthesis problem

**Theorem 1 (Constrained H∞ synthesis).** For a fixed $$\rho > 0$$, solve the semidefinite program

$$
\min_{Q,\,Y,\,\mu}\ \mu \quad \text{subject to} \quad \Phi \prec 0, \ \text{ the three constraint LMIs of Lemma 4}, \ Q = Q^T \succ 0, \ \mu > 0
$$

If $$(Q^\star, Y^\star, \mu^\star)$$ is a solution, then $$K^\star = Y^\star (Q^\star)^{-1}$$ stabilises the closed loop with $$\lVert T_{wz_1}\rVert_\infty < \sqrt{\mu^\star}$$. For $$x(0) = 0$$ and every road input with $$\lVert w\rVert_2^2 \le \rho/\mu^\star$$, it also guarantees $$\lvert x_1\rvert < x_{1,\max}$$, $$\lvert x_2\rvert < x_{2,\max}$$ and $$\lvert u\rvert < u_{\max}$$ for all $$t \ge 0$$.

<details markdown="block">
<summary><strong>Proof</strong></summary>

Stability and the H∞ bound follow from Lemma 2. Lemma 5 keeps $$x(t)$$ in $$\Omega(P^\star, \rho)$$, and Lemma 4 bounds $$x_1$$, $$x_2$$ and $$u$$ there. For fixed $$\rho$$, every constraint is affine in $$(Q, Y, \mu)$$, so the problem is convex.

</details>

**Choice of ρ.** $$\rho$$ is fixed before solving, because $$\sqrt{\rho}$$ multiplies decision variables in the constraint LMIs; making it a variable would make the problem bilinear. A larger $$\rho$$ admits more disturbance energy but tightens the constraint LMIs, which raises $$\mu^\star$$. This project uses $$\rho = 0.5$$, the value used in [6].

**Numerical implementation.** The SDPs are solved with YALMIP and MOSEK. Because the controllability matrix is poorly conditioned, they are solved in scaled coordinates $$x = S\bar{x}$$, $$u = u_{\max}\bar{u}$$ with $$S = \operatorname{diag}(0.08, 0.01, 0.5, 0.5)$$. Then $$\bar{A} = S^{-1}AS$$, $$\bar{B}_u = S^{-1}B_u u_{\max}$$, $$\bar{B}_w = S^{-1}B_w$$, $$\bar{C}_1 = C_1 S$$ and $$\bar{D}_1 = D_1 u_{\max}$$. Since $$w$$ and $$z_1$$ are not scaled, $$\gamma$$, $$\mu$$ and $$\rho$$ are unchanged, and the physical gain is recovered as $$K = u_{\max}\bar{K}S^{-1}$$. The strict inequality $$\Phi \prec 0$$ is imposed as $$\Phi \preceq -10^{-7} I$$.

## 4. Nominal design

Solving Theorem 1 for the nominal car with $$\rho = 0.5$$ gives

$$
K_{nom} = \begin{bmatrix} 8594.37 & 9229.50 & -1488.49 & -54.85 \end{bmatrix}, \qquad \gamma_{nom} = 8.8388\ \text{s}^{-1}
$$

The closed-loop poles are $$-12.093 \pm 71.740j$$ and $$-3.610 \pm 3.839j$$. The ellipsoid bounds of Lemma 3 are 0.0706 m for the stroke, 0.01641 m for the tire deflection and 960.2 N for the force, all within the limits.

**Optimal, but not unique.** $$\gamma_{nom}$$ equals the invariant-point value $$\sqrt{k_t m_u}/m_s = 8.8388\ \text{s}^{-1}$$ to solver precision. Since no controller can go below this, the design achieves the **smallest possible** H∞ norm. The flip side is that the objective does not single out one gain: other gains reach the same $$\mu^\star$$, and a different solver may return one of them.

**On the bump (nominal plant):**

| Metric | Passive | Nominal H∞ | Limit |
|---|---|---|---|
| Peak stroke $$x_{1,pk}$$ | 9.84 cm | **7.33 cm** | 8 cm |
| Peak relative tire load $$\eta_{t,pk}$$ | 0.560 | 0.280 | 1 |
| Peak body acceleration $$a_{s,pk}$$ | 6.59 m/s² | **2.89 m/s²** | – |
| RMS body acceleration $$a_{s,rms}$$ | 1.98 m/s² | **0.73 m/s²** | – |
| Peak force $$u_{pk}$$ | – | 1071 N | 1500 N |
| H∞ norm $$\lVert T_{wz_1}\rVert_\infty$$ | 21.40 s⁻¹ | 8.84 s⁻¹ | – |

The controller lowers peak body acceleration by **56.2%** and RMS acceleration by **63.3%**. It brings the stroke down to 7.33 cm, 8.3% below the limit, halves the peak tire load, and needs at most 1071 N. In frequency, the body-bounce resonance is suppressed: the passive peak of 21.40 s⁻¹ at 1.156 Hz is replaced by a closed-loop peak at the invariant point, 8.84 s⁻¹ at 11.25 Hz.

As a cross-check, on the test vehicle of [6] ($$m_s = 390$$ kg, other parameters nominal) the nominal design reproduces the nominal-controller curves of [6] to the resolution of that figure.

## 5. What happens under parameter uncertainty

### Uncertainty model

Payload changes the sprung mass, and spring and tire stiffness vary with wear, temperature and tire pressure. As in [6], three parameters vary by ±25% around their nominal values (written with a bar):

$$
m_s = \bar{m}_s (1 + 0.25\,\delta_m), \quad k_s = \bar{k}_s (1 + 0.25\,\delta_{ks}), \quad k_t = \bar{k}_t (1 + 0.25\,\delta_{kt}), \qquad \lvert\delta_{(\cdot)}\rvert \le 1
$$

while $$m_u$$ and $$c_s$$ are known. The uncertain parameters therefore lie in a box

$$
\mathcal{B} = [240, 400] \times [13\,500,\ 22\,500] \times [150\,000,\ 250\,000]
$$

for $$(m_s, k_s, k_t)$$ in kg, N/m and N/m. Two features of this family matter for the design:

1. The dependence on $$m_s$$ is **not affine**: $$1/m_s$$ multiplies a whole row of $$A$$ and $$B_u$$ and all of $$C_1$$ and $$D_1$$, and $$-k_s/m_s$$ is a product of two uncertain parameters.
2. The comfort output $$z_1 = \ddot{z}_s$$ is itself uncertain, so uncertainty affects the performance channel as well as the dynamics.

The box has $$2^3 = 8$$ corners, and the open loop is stable at all of them. The invariant point $$\sqrt{k_t m_u}/m_s$$ ranges from 6.12 to 13.18 s⁻¹ over the box. The largest value, at $$m_s = 240$$ kg and $$k_t = 250\,000$$ N/m, is a **lower bound on the worst-case H∞ norm of any controller** over $$\mathcal{B}$$. The tire limit $$x_{2,\max} = (m_s + m_u)g/k_t$$ also varies, and is smallest at $$m_s = 240$$ kg, $$k_t = 250\,000$$ N/m, where it equals 0.0110 m.

### The nominal gain on 125 plants

The nominal gain was applied, unchanged, to a 5 × 5 × 5 grid of the box (125 plants, including the 8 corners), with the same bump. All 125 closed loops are stable, and the tire and force limits hold on every plant. But the **stroke limit is exceeded on 7 plants**, all with the softest spring and a heavy body. The worst is $$m_s = 400$$ kg, $$k_s = 13\,500$$ N/m, $$k_t = 150\,000$$ N/m, with a peak stroke of 8.20 cm. This agrees with the observation in [6] that the nominal controller violates the stroke limit for a heavier body.

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/nominal-gain-125-plants.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/nominal-gain-125-plants.png' | relative_url }}" alt="Nominal gain on the 125 grid plants" loading="lazy"></a><figcaption>Nominal gain on the 125 grid plants. Top: peak stroke, tire load and force relative to their limits; circled points exceed the stroke limit. Bottom: closed-loop H∞ norm and each plant's invariant point.</figcaption></figure>

## 6. Robust design: the polytopic (vertex) approach

The fix is to impose the H∞ LMI at **each of the 8 corners** of the box, with one common set of decision variables $$Q$$, $$Y$$ and $$\mu$$. Writing $$\Phi_i$$ for $$\Phi$$ with the matrices $$(A_i, B_{u,i}, B_w, C_{1,i}, D_{1,i})$$ of corner $$i$$:

$$
\min_{Q,\,Y,\,\mu}\ \mu \quad \text{subject to} \quad \Phi_i(Q, Y, \mu) \prec 0,\ \ i = 1, \dots, 8, \quad \text{the constraint LMIs of Lemma 4}, \quad Q \succ 0,\ \mu > 0
$$

The stroke and force LMIs contain no plant data, so each appears once. The tire LMI depends on the parameters only through $$x_{2,\max}$$, and Lemma 8 below shows that imposing it once with the smallest value, 0.0110 m, is enough.

**Why share $$Q$$ and $$Y$$?** First, the gain is $$K = YQ^{-1}$$; separate $$Q_i, Y_i$$ would give eight different gains, but the car can only run one. Second, $$V(x) = x^T Q^{-1} x$$ is then a **single Lyapunov function** that certifies stability and the H∞ bound at every corner, and, as shown next, at every point inside the box. A system with this property is called *quadratically stable* [10].

**Lemma 6 (Affinity in the plant data).** For fixed $$(Q, Y, \mu)$$, $$\Phi$$ is an affine function of the plant matrices $$(A, B_u, C_1, D_1)$$. So if $$\Phi \prec 0$$ at plants $$\mathcal{P}_1, \dots, \mathcal{P}_N$$, then $$\Phi \prec 0$$ at every convex combination $$\sum_i \lambda_i \mathcal{P}_i$$ with $$\lambda_i \ge 0$$ and $$\sum_i \lambda_i = 1$$.

<details markdown="block">
<summary><strong>Proof</strong></summary>

The plant matrices enter $$\Phi$$ only through $$AQ$$, $$QA^T$$, $$B_uY$$, $$Y^TB_u^T$$, $$QC_1^T$$ and $$Y^TD_1^T$$. Each term is linear in one plant matrix, and the other entries ($$B_w$$, $$-\mu$$, $$-1$$, $$0$$) are constant. Hence $$\Phi(\mathcal{P}) = \Phi_0 + \mathcal{L}(\mathcal{P})$$ with $$\mathcal{L}$$ linear, and for weights summing to 1,

$$
\Phi\Big(\sum_i \lambda_i \mathcal{P}_i\Big) = \sum_i \lambda_i \big(\Phi_0 + \mathcal{L}(\mathcal{P}_i)\big) = \sum_i \lambda_i\,\Phi(\mathcal{P}_i)
$$

Each $$\Phi(\mathcal{P}_i) \prec 0$$, each $$\lambda_i \ge 0$$ and at least one is positive, so $$v^T\Phi v = \sum_i \lambda_i v^T\Phi(\mathcal{P}_i)v < 0$$ for any $$v \ne 0$$.

</details>

**The key step: change of parameters.** Lemma 6 needs every plant in the box to be a convex combination of the corner plants. That is not true in $$(m_s, k_s, k_t)$$, because $$m_s$$ appears as $$1/m_s$$ and $$k_s/m_s$$ is a product. The remedy is to use

$$
\theta = (\theta_1, \theta_2, \theta_3) = (1/m_s,\ k_s,\ k_t)
$$

Every entry of $$A$$, $$B_u$$, $$C_1$$ and $$D_1$$ is then a constant, a constant times one $$\theta_j$$ (e.g. $$-c_s\theta_1$$, $$\theta_2/m_u$$, $$-\theta_3/m_u$$), or the product $$\theta_1\theta_2 = k_s/m_s$$. So the matrices are **multilinear**: affine in each $$\theta_j$$ when the others are fixed. Because $$1/m_s$$ is strictly decreasing on [240, 400], the box maps onto the box $$\Theta = [1/400,\ 1/240] \times [13\,500,\ 22\,500] \times [150\,000,\ 250\,000]$$, and the corners match.

**Lemma 7 (Multilinear interpolation).** Let $$f(\theta)$$ be multilinear, and write each $$\theta_j = (1 - s_j)\underline{\theta}_j + s_j\overline{\theta}_j$$ with $$s_j \in [0, 1]$$. Then

$$
f(\theta) = \sum_{i=1}^{8} \lambda_i(s)\, f(\theta^{(i)}), \qquad
\lambda_i(s) = \prod_{j=1}^{3}
\begin{cases} s_j, & \theta_j^{(i)} = \overline{\theta}_j \\ 1 - s_j, & \theta_j^{(i)} = \underline{\theta}_j \end{cases}
$$

where $$\theta^{(i)}$$ are the corners of $$\Theta$$. The weights satisfy $$\lambda_i \ge 0$$ and $$\sum_i \lambda_i = 1$$, so $$f(\theta)$$ lies in the convex hull of its corner values.

<details markdown="block">
<summary><strong>Proof</strong></summary>

Because $$f$$ is affine in $$\theta_1$$ with $$\theta_2, \theta_3$$ fixed, $$f(\theta) = (1 - s_1) f(\underline{\theta}_1, \theta_2, \theta_3) + s_1 f(\overline{\theta}_1, \theta_2, \theta_3)$$. Apply the same identity in $$\theta_2$$ to each of the two terms, and then in $$\theta_3$$ to each of the four resulting terms. This gives the eight corner values with the product weights above. Each factor $$s_j$$ or $$1 - s_j$$ lies in [0, 1], so $$\lambda_i \ge 0$$, and $$\sum_i \lambda_i = \prod_{j=1}^3 \big(s_j + (1 - s_j)\big) = 1$$.

</details>

**Lemma 8 (Tire constraint).** Let $$C_{22}(\theta) = \begin{bmatrix} 0 & 1/x_{2,\max}(\theta) & 0 & 0 \end{bmatrix}$$. Imposing the tire LMI at all eight corners is equivalent to imposing it once with $$x_{2,\max} = \underline{x}_{2,\max}$$, the smallest value over the box. This guarantees $$\lvert x_2\rvert < x_{2,\max}(\theta)$$ on $$\Omega(P, \rho)$$ for every $$\theta$$.

<details markdown="block">
<summary><strong>Proof</strong></summary>

By the proof of Lemma 4, the tire LMI is equivalent to $$\rho Q_{22} < x_{2,\max}^2$$, where $$Q_{22}$$ is the (2,2) entry of $$Q$$. Requiring this at all corners is equivalent to requiring it for the smallest corner value. $$x_{2,\max} = (m_s + m_u)g/k_t$$ increases with $$m_s$$ and decreases with $$k_t$$, so its minimum over the box is at $$m_s = 240$$ kg, $$k_t = 250\,000$$ N/m, where it equals 0.0110 m. Then $$\rho Q_{22} < \underline{x}_{2,\max}^2 \le x_{2,\max}(\theta)^2$$ for every $$\theta$$, and Lemma 3 gives $$\lvert x_2\rvert^2 \le \rho Q_{22} < x_{2,\max}(\theta)^2$$ on the ellipsoid.

</details>

**Theorem 2 (Vertex robust constrained H∞ synthesis).** If the vertex problem is feasible with $$(Q^\star, Y^\star, \mu^\star)$$, then for every $$(m_s, k_s, k_t) \in \mathcal{B}$$ the gain $$K^\star = Y^\star(Q^\star)^{-1}$$ makes the closed loop stable with $$\lVert T_{wz_1}\rVert_\infty < \sqrt{\mu^\star}$$. Moreover, for $$x(0) = 0$$ and every road input with $$\lVert w\rVert_2^2 \le \rho/\mu^\star$$, $$\lvert x_1\rvert < x_{1,\max}$$, $$\lvert x_2\rvert < x_{2,\max}(\theta)$$ and $$\lvert u\rvert < u_{\max}$$ for all $$t \ge 0$$.

<details markdown="block">
<summary><strong>Proof</strong></summary>

**Step 1 (whole box).** Fix $$\theta \in \Theta$$. Each of $$A$$, $$B_u$$, $$C_1$$, $$D_1$$ is multilinear in $$\theta$$, so by Lemma 7, applied to each matrix with the same weights $$\lambda_i(s)$$, the plant at $$\theta$$ is $$\mathcal{P}(\theta) = \sum_i \lambda_i \mathcal{P}_i$$ with $$\mathcal{P}_i$$ the corner plants. Since $$\Phi_i \prec 0$$ for every $$i$$, Lemma 6 gives $$\Phi(\mathcal{P}(\theta)) \prec 0$$.

**Step 2 (performance and stability).** $$\Phi(\mathcal{P}(\theta)) \prec 0$$ is the LMI of Lemma 2 for the plant at $$\theta$$, with the common $$(Q^\star, Y^\star, \mu^\star)$$. Lemma 2 then gives stability and $$\lVert T_{wz_1}\rVert_\infty < \sqrt{\mu^\star}$$ at $$\theta$$, all with the same $$P^\star = (Q^\star)^{-1}$$.

**Step 3 (constraints).** Lemma 2 also gives the dissipation inequality for this $$P^\star$$, so Lemma 5 keeps $$x(t)$$ in $$\Omega(P^\star, \rho)$$. On this set, the stroke and force LMIs bound $$x_1$$ and $$u$$ by Lemma 4, and neither depends on $$\theta$$. Lemma 8 bounds $$x_2$$ by $$x_{2,\max}(\theta)$$.

</details>

### The robust gain

Solving the vertex problem with $$\rho = 0.5$$ and $$x_{2,\max} = 0.01099$$ m gives

$$
K_{rob} = \begin{bmatrix} -6878.53 & 255\,733.59 & -5854.85 & 3842.10 \end{bmatrix}, \qquad \gamma_{rob} = 15.2350\ \text{s}^{-1}
$$

The ellipsoid bounds are 0.0306 m for the stroke, 0.00578 m for the tire deflection and 1500.0 N for the force. So the force constraint is active, and the other two are not.

### Verification over the box

The numerical solution was checked in three ways:

1. **Corners.** At every corner, $$\lambda_{\max}(\Phi_i) < 0$$ and the closed loop is stable. Six of the eight LMIs are active, with $$\lambda_{\max}(\Phi_i) \approx -10^{-7}$$, the margin imposed in the solver.
2. **Interior plants.** $$\Phi$$ evaluated with the same $$(Q^\star, Y^\star, \mu^\star)$$ at **5000 plants drawn uniformly** from the box is negative definite at all of them; the largest eigenvalue is $$-5.36 \times 10^{-3}$$. All closed loops are stable, with slowest pole real part $$-3.048$$.
3. **Grid.** On the 125 grid plants, all closed loops are stable, and the largest closed-loop H∞ norm is 13.20 s⁻¹ (at $$m_s = 240$$ kg, $$k_t = 250\,000$$ N/m), below $$\gamma_{rob} = 15.235$$ s⁻¹.

The worst-case norm, 13.20 s⁻¹, is close to the lower bound of 13.18 s⁻¹ that no controller can beat. The certified bound $$\gamma_{rob}$$ is 15% above it; this gap is the price (conservatism) of using one common Lyapunov matrix for the whole box.

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/robust-verification.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/robust-verification.png' | relative_url }}" alt="Verification of the robust design" loading="lazy"></a><figcaption>Verification of the robust design. Left: largest eigenvalue of Φ with the robust solution at 5000 random plants in the box (all negative). Right: closed-loop H∞ norm on the 125 grid plants, with each plant's invariant point and the certified bound γ<sub>rob</sub>.</figcaption></figure>

## 7. Passive vs. nominal vs. robust

<div class="table-scroll">
<table>
<thead>
<tr><th rowspan="2">Metric</th><th colspan="3">Nominal plant</th><th colspan="3">Worst plant for N</th><th colspan="3">Worst over 125 plants</th></tr>
<tr><th>P</th><th>N</th><th>R</th><th>P</th><th>N</th><th>R</th><th>P</th><th>N</th><th>R</th></tr>
</thead>
<tbody>
<tr><td>Peak stroke \(x_{1,pk}\) [cm] (limit 8)</td><td>9.84</td><td>7.33</td><td>5.96</td><td>8.84</td><td>8.20</td><td>6.90</td><td>10.27</td><td>8.20</td><td>6.90</td></tr>
<tr><td>Peak tire load \(\eta_{t,pk}\) (limit 1)</td><td>0.560</td><td>0.280</td><td>0.549</td><td>0.329</td><td>0.213</td><td>0.384</td><td>0.887</td><td>0.428</td><td>0.718</td></tr>
<tr><td>Peak body accel. \(a_{s,pk}\) [m/s²]</td><td>6.59</td><td>2.89</td><td>5.60</td><td>3.95</td><td>1.88</td><td>3.98</td><td>10.31</td><td>4.53</td><td>7.23</td></tr>
<tr><td>RMS body accel. \(a_{s,rms}\) [m/s²]</td><td>1.98</td><td>0.73</td><td>1.36</td><td>1.24</td><td>0.48</td><td>0.98</td><td>3.05</td><td>1.11</td><td>1.78</td></tr>
<tr><td>Peak force \(u_{pk}\) [N] (limit 1500)</td><td>–</td><td>1071</td><td>1077</td><td>–</td><td>1006</td><td>807</td><td>–</td><td>1160</td><td>1367</td></tr>
<tr><td>H∞ norm [s⁻¹]</td><td>21.40</td><td>8.84</td><td>8.88</td><td>16.09</td><td>6.13</td><td>6.32</td><td>28.68</td><td>13.23</td><td>13.20</td></tr>
<tr><td>Stroke violations (of 125 plants)</td><td></td><td></td><td></td><td></td><td></td><td></td><td>125</td><td>7</td><td><strong>0</strong></td></tr>
</tbody>
</table>
</div>

P = passive, N = nominal H∞, R = robust H∞. "Worst for N" is the plant with the largest stroke under the nominal gain ($$m_s = 400$$ kg, $$k_s = 13\,500$$ N/m, $$k_t = 150\,000$$ N/m). In the last three columns, the worst value of each metric is taken independently over the 125 grid plants.

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/bump-response-nominal-plant.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/bump-response-nominal-plant.png' | relative_url }}" alt="Bump response on the nominal plant" loading="lazy"></a><figcaption>Bump response on the nominal plant: body acceleration, suspension stroke, relative dynamic tire load and actuator force for the passive, nominal and robust systems. Dotted lines mark the limits; the tire leaves the road at +1.</figcaption></figure>

**Constraints.** The passive suspension exceeds the stroke limit on all 125 plants, and the nominal controller on 7. The robust controller satisfies it on every sampled plant, with a maximum stroke of **6.90 cm**, a 13.8% margin. All three systems keep the tire on the road on every plant (largest $$\eta_{t,pk} = 0.887$$, passive), and both controllers respect the force limit (largest $$u_{pk} = 1367$$ N, robust).

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/peak-stroke-125-plants.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/peak-stroke-125-plants.png' | relative_url }}" alt="Peak suspension stroke over the 125 grid plants" loading="lazy"></a><figcaption>Peak suspension stroke for the passive, nominal and robust systems over the 125 grid plants. Only the robust controller stays below the 8 cm limit everywhere.</figcaption></figure>

**Ride comfort.** Robustness costs comfort. The nominal controller gives the lowest peak and RMS body acceleration on all 125 plants. On the nominal plant, the robust controller reduces peak and RMS acceleration by 15.1% and 31.4% relative to the passive suspension, compared with 56.2% and 63.3% for the nominal controller. The robust controller lowers RMS acceleration relative to passive on every plant, but its **peak** acceleration is higher on 19 plants; on the worst plant for the nominal design, for example, it is 3.98 m/s² against 3.95 m/s² for passive.

**Frequency response.** Both controllers suppress the body-bounce resonance. But on the nominal plant, the robust controller raises the response in the 4–8 Hz band above both the passive suspension and the nominal controller: the maximum gains there are 8.39, 5.39 and 5.09 s⁻¹ for the robust, passive and nominal systems. So **a lower H∞ norm does not always mean lower body acceleration** for a particular road input.

<figure class="figure-single"><a href="{{ '/images/projects/lmi-hinf-active-suspension/frequency-response-nominal-worst.png' | relative_url }}"><img src="{{ '/images/projects/lmi-hinf-active-suspension/frequency-response-nominal-worst.png' | relative_url }}" alt="Frequency responses on the nominal and worst-stroke plants" loading="lazy"></a><figcaption>Frequency response from road velocity to body acceleration on the nominal plant (left) and the worst-stroke plant (right). All curves pass through each plant's invariant point.</figcaption></figure>

## 8. What the guarantees cover

Theorems 1 and 2 guarantee the limits only for road inputs with $$\lVert w\rVert_2^2 \le \rho/\mu^\star$$. With $$\rho = 0.5$$, that is 0.00640 m²/s for the nominal design and 0.00215 m²/s for the robust design (on every plant in the box). The 10 cm test bump has 0.1097 m²/s, about 17 and 51 times more. Since the bump's energy scales with $$A_b^2$$, the certificates cover bumps of the same length and speed up to **2.42 cm** (nominal) and **1.40 cm** (robust) high. For the 10 cm bump, constraint satisfaction is therefore established by the simulations over the 125 grid plants, not by the theorems.

## Conclusions

- The **nominal** constrained H∞ controller reaches the best possible H∞ norm (the invariant point) and gives the best ride comfort, but it violates the stroke limit on 7 of the 125 plants once the parameters vary by ±25%.
- The **robust polytopic** controller, with one common Lyapunov matrix at the eight vertices, eliminates these violations in all grid simulations, at the cost of higher body acceleration than the nominal design on every plant.
- A lower H∞ norm did not always give a lower peak acceleration: on the worst plant for the nominal design, the robust controller has a norm of 6.32 s⁻¹ against 16.09 s⁻¹ for passive, yet a slightly higher peak acceleration (3.98 vs. 3.95 m/s²).
- The disturbance energies covered by the certificates are much smaller than the test bump's, so constraint satisfaction for large bumps rests on simulation, not on the Lyapunov certificate.

## References

1. H. Chen and K.-H. Guo, "Constrained H∞ control of active suspensions: An LMI approach," *IEEE Transactions on Control Systems Technology*, vol. 13, no. 3, pp. 412–421, 2005.
2. H. Gao, J. Lam, and C. Wang, "Multi-objective control of vehicle active suspension systems via load-dependent controllers," *Journal of Sound and Vibration*, vol. 290, no. 3–5, pp. 654–675, 2006.
3. H. Du and N. Zhang, "H∞ control of active vehicle suspensions with actuator time delay," *Journal of Sound and Vibration*, vol. 301, no. 1–2, pp. 236–252, 2007.
4. H. Du, N. Zhang, and J. Lam, "Parameter-dependent input-delayed control of uncertain vehicle suspensions," *Journal of Sound and Vibration*, vol. 317, no. 3–5, pp. 537–556, 2008.
5. H. Gao, W. Sun, and P. Shi, "Robust sampled-data H∞ control for vehicle active suspension systems," *IEEE Transactions on Control Systems Technology*, vol. 18, no. 1, pp. 238–245, 2010.
6. M. Ma, H. Chen, and X. Liu, "Robust H-infinity control for constrained uncertain systems and its application to active suspension," *Journal of Control Theory and Applications*, vol. 10, no. 4, pp. 470–476, 2012.
7. W. Sun, H. Gao, and O. Kaynak, "Finite frequency H∞ control for vehicle active suspension systems," *IEEE Transactions on Control Systems Technology*, vol. 19, no. 2, pp. 416–422, 2011.
8. W. Sun, H. Gao, and O. Kaynak, "Vibration isolation for active suspensions with performance constraints and actuator saturation," *IEEE/ASME Transactions on Mechatronics*, vol. 20, no. 2, pp. 675–683, 2015.
9. Q. Li and Z. Chen, "Vehicle active suspension control considering parameter uncertainty and velocity variation," *Journal of Low Frequency Noise, Vibration and Active Control*, vol. 44, 2025.
10. S. Boyd, L. El Ghaoui, E. Feron, and V. Balakrishnan, *Linear Matrix Inequalities in System and Control Theory*. Philadelphia, PA: SIAM, 1994.
11. W. Sun, H. Gao, and P. Shi, *Advanced Control for Vehicle Active Suspension Systems*, vol. 204 of Studies in Systems, Decision and Control. Cham, Switzerland: Springer, 2019.
