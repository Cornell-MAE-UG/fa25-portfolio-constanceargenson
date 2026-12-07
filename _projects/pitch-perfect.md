---
layout: default
title: "Pitch Perfect: Keeping an Aircraft in Control"
---

<script>
  window.MathJax = { tex: { inlineMath: [['$', '$'], ['\\(', '\\)']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

<style>
  .hero { text-align:center; padding:1.5em 1em; border-radius:12px;
          background:linear-gradient(135deg,#1e3a5f,#3b6ea5); color:#fff; margin-bottom:1.5em; }
  .hero h1 { color:#fff; border:none; margin:0 0 .3em; }
  .hero p  { margin:.2em 0; opacity:.9; }
  .box { border-left:4px solid #3b6ea5; background:#f4f7fb; padding:.8em 1.2em; border-radius:6px; margin:1em 0; }
  .fig { text-align:center; margin:1.5em 0; }
  .fig img { max-width:90%; border-radius:8px; box-shadow:0 2px 8px rgba(0,0,0,.15); }
  .fig em { display:block; margin-top:.5em; color:#555; }
  .tags span { display:inline-block; background:#e8eef6; color:#1e3a5f; padding:.2em .7em;
               margin:.2em; border-radius:999px; font-size:.85em; }
</style>

<div class="hero">
  <h1>✈️ Pitch Perfect: Keeping an Aircraft in Control</h1>
  <p><b>Topic of Interest:</b> Aircraft Pitch Dynamics and Control</p>
  <p>MAE 3260 System Dynamics · Cornell University</p>
</div>

## Abstract

<div class="box">
This project investigates aircraft pitch dynamics and the effects of feedback control on system
performance. Using a simplified second-order linear model, we derive the governing differential
equations, state-space representation, and transfer function. We analyze open-loop stability,
transient response, and frequency response before examining proportional and proportional-derivative
control strategies. We also investigate how feedback control improves disturbance rejection. This
project demonstrates how system dynamics and control theory can predict and regulate aircraft pitch motion.
</div>

## Team

| Student | Task/Role | Portfolio |
|---|---|---|
| **Constance Argenson** | **Feedback Control** | Constance's Portfolio |
| Josie Chong | Open Loop Analysis | Josie's Portfolio |
| Lisa Iizuka | System modeling section | Lisa's Portfolio |
| Olivia Polsky | Disturbance Rejection | [Olivia's Portfolio](https://cornell-mae-ug.github.io/fa25-portfolio-oliviapolsky/) |

## MAE 3260 Concepts and Skills Applied

<div class="tags">
<span>Ordinary Differential Equations (ODEs)</span>
<span>System Modeling and Linearization</span>
<span>State-Space Representation</span>
<span>Laplace Transforms</span>
<span>Transfer Functions</span>
<span>Characteristic Equations and Pole Analysis</span>
<span>Second-Order System Dynamics</span>
<span>Open-Loop and Closed-Loop Stability</span>
<span>Transient Response Analysis (Rise Time, Settling Time, and Overshoot)</span>
<span>Natural Frequency and Damping Ratio</span>
<span>Frequency Response</span>
<span>Block Diagrams</span>
<span>Proportional (P) Control</span>
<span>Proportional-Derivative (PD) Control</span>
<span>Steady-State Response and Tracking Error</span>
<span>Disturbance Rejection</span>
</div>

---

## 1. System Modeling

<div class="fig">
  <img src="figures/pitch_dynamics_sketch.png" alt="Aircraft pitch dynamics sketch">
  <em>Aircraft pitch dynamics illustrating pitch angle, pitch angular velocity, and elevator deflection.</em>
</div>

### System variables and parameters

Unless otherwise specified, the dynamic variables represent small perturbations from the steady,
trimmed flight condition.

| Variable | Description | Units |
|---|---|---|
| $$\theta$$ | Aircraft pitch angle | rad |
| $$\delta_e$$ | Elevator deflection angle | rad |
| $$q$$ | Pitch angular velocity | rad/s |
| $$\alpha$$ | Angle of attack | rad |
| $$I_{yy}$$ | Mass moment of inertia about the pitch axis | kg·m² |
| $$M$$ | Net pitching moment about the CG | N·m |
| $$M_\alpha$$ | Pitching moment derivative with respect to angle of attack | N·m/rad |
| $$M_q$$ | Pitching moment derivative with respect to pitch rate | N·m·s/rad |
| $$M_{\delta_e}$$ | Pitching moment derivative with respect to elevator deflection | N·m/rad |

### System input and output

- **Input:** Elevator deflection angle → $$u(t) = \delta_e(t)$$
- **Output:** Aircraft pitch angle → $$y(t) = \theta(t)$$

### Modeling Assumptions

- The aircraft is modeled as a rigid body.
- Only longitudinal motion is considered; roll and yaw are neglected.
- The aircraft operates near a steady, trimmed flight condition.
- Small perturbations allow linearization of the equations.
- Aircraft mass and moment of inertia remain constant.
- Forward airspeed is approximately constant.
- Elevator actuator dynamics are neglected.
- The flight-path angle is assumed to remain approximately constant during small perturbations about trimmed flight, allowing the angle-of-attack perturbation to be approximated by the pitch angle perturbation ($$\alpha \approx \theta$$).

### Governing differential equations

| Step | Equation |
|---|---|
| Newton's second law for rotational motion | $$\Sigma M_{CG} = I_{yy}\ddot{\theta}$$ |
| Definition of pitch angular velocity | $$q = \dot{\theta}$$ |
| Substituting pitch angular velocity | $$I_{yy}\dot{q} = M$$ |
| Linearized pitching moment | $$M = M_\alpha \alpha + M_q q + M_{\delta_e}\delta_e$$ |
| Substituting the pitching moment | $$I_{yy}\dot{q} = M_\alpha \alpha + M_q q + M_{\delta_e}\delta_e$$ |
| Rearranging for pitch angular acceleration | $$\dot{q} = \frac{M_\alpha}{I_{yy}}\alpha + \frac{M_q}{I_{yy}}q + \frac{M_{\delta_e}}{I_{yy}}\delta_e$$ |

Applying the constant flight-path angle approximation ($$\alpha \approx \theta$$), the governing differential
equations simplify to:

$$
\dot{\theta} = q
\qquad
\dot{q} = \frac{M_\alpha}{I_{yy}}\theta + \frac{M_q}{I_{yy}}q + \frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

### State-space representation

State vector: $$x = [\theta;\ q]$$  ·  Standard state space equations: $$\dot{x} = Ax + Bu$$ & $$y = Cx + Du$$

$$
A = \begin{bmatrix} 0 & 1 \\ \dfrac{M_\alpha}{I_{yy}} & \dfrac{M_q}{I_{yy}} \end{bmatrix}
\qquad
B = \begin{bmatrix} 0 \\ \dfrac{M_{\delta_e}}{I_{yy}} \end{bmatrix}
\qquad
C = \begin{bmatrix} 1 & 0 \end{bmatrix}
\qquad
D = 0
$$

The output matrix C selects the pitch angle from the state vector, while D is zero because
elevator deflection does not instantaneously change the aircraft's pitch angle.

### Transfer Function

The transfer function is obtained from the state-space representation using the following relationship:

$$
P(s) = \frac{\Theta(s)}{\Delta_e(s)} = C(sI - A)^{-1}B + D
$$

### Model Interpretation

The resulting model represents the aircraft pitch dynamics as a second-order linear system with
two state variables: pitch angle (θ) and pitch angular velocity (q). The elevator deflection (δₑ)
serves as the control input, while the pitch angle (θ) is the system output. Assuming a constant
flight-path angle simplifies the aircraft dynamics while capturing the relationship between
elevator deflection and pitch motion. This model provides the foundation for subsequent open-loop
analysis, feedback control design, and disturbance-rejection analysis.

---

## 2. Open-loop Analysis

### Open-loop Transfer Function Derivation

$$
\dot{q} = \frac{M_\alpha}{I_{yy}}\alpha + \frac{M_q}{I_{yy}}q + \frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

To express the open-loop system only in terms of the input elevator deflection $$\delta_e(t)$$ and output
pitch angle $$\theta(t)$$, we assume a constant flight-path angle during short-period perturbations, or
$$\Delta\gamma \approx 0$$, which relates the angle of attack to the pitch angle, or $$\alpha \approx \theta$$. If we substitute in the
definition of pitch angular velocity, $$q = \dot{\theta}$$, and the angle of attack and pitch angle relation, we
get a second-order linear differential equation:

$$
\ddot{\theta} = \frac{M_\alpha}{I_{yy}}\theta + \frac{M_q}{I_{yy}}\dot{\theta} + \frac{M_{\delta_e}}{I_{yy}}\delta_e
$$

Taking the Laplace transform of the equation with zero initial conditions, we get the open-loop
transfer function:

$$
P(s) = \frac{\Theta(s)}{\Delta_e(s)} = \frac{M_{\delta_e}/I_{yy}}{s^2 - \left(\frac{M_q}{I_{yy}}\right)s - \left(\frac{M_\alpha}{I_{yy}}\right)}
$$

From this, we can solve for the natural frequency, $$\omega_n$$, damping ratio, $$\zeta$$, and DC gain, $$K$$:

$$
\omega_n = \sqrt{-\frac{M_\alpha}{I_{yy}}}, \qquad
\zeta = \frac{-M_q}{2\sqrt{-I_{yy}M_\alpha}}, \qquad
K = -\frac{M_{\delta_e}}{M_\alpha}
$$

### Parameter Characterization and Sign Convention

For a conventional, statically stable fixed-wing aircraft in steady cruise:

- $$I_{yy} > 0$$: resists angular acceleration; increasing the pitch moment of inertia slows down the aircraft's pitch response
- $$M_\alpha < 0$$: represents longitudinal stability; a negative value ensures that a nose-down moment restores a positive α value
- $$M_q < 0$$: opposes angular velocity
- $$M_{\delta_e} < 0$$: a positive deflection produces a negative pitching moment

### Open-Loop Stability Analysis

The poles of the open-loop are the roots of the characteristic polynomial
$$s^2 - \left(\frac{M_q}{I_{yy}}\right)s - \left(\frac{M_\alpha}{I_{yy}}\right)$$:

$$
s = \frac{M_q}{2I_{yy}} \pm \sqrt{\left(\frac{M_q}{2I_{yy}}\right)^2 + \frac{M_\alpha}{I_{yy}}}
$$

Since $$I_{yy} > 0$$, $$M_q < 0$$, and $$M_\alpha < 0$$, both coefficients $$-\frac{M_q}{I_{yy}}$$ and $$-\frac{M_\alpha}{I_{yy}}$$ are positive. Therefore,
all poles lie on the open left half of the complex plane and the system is asymptotically stable.

### Step and Frequency Response

For a step elevator input of $$\delta_e(t) = \delta_{e,0}u(t)$$ in the typical underdamped regime of $$0 < \zeta < 1$$,
the pitch angle exhibits a damped sinusoidal oscillation:

$$
\theta(t) = K\delta_{e,0}\left[1 - \frac{1}{\sqrt{1-\zeta^2}}e^{-\zeta\omega_n t}\sin(\omega_d t + \arccos\zeta)\right]
\qquad \text{where } \omega_d = \sqrt{-\frac{M_\alpha}{I_{yy}} - \left(\frac{M_q}{2I_{yy}}\right)^2}
$$

Evaluating $$P(j\omega)$$ would show a low-frequency magnitude that is flat at $$\frac{M_{\delta_e}}{M_\alpha}$$ with $$-180^\circ$$ phase.

Near the natural frequency, $$\omega_n = \sqrt{-\frac{M_\alpha}{I_{yy}}}$$, a lightly damped aircraft with a damping ratio under
~0.1 (Cornell) will have a resonant peak.

### Transient Response

In the underdamped regime again:

| Metric | Expression | Interpretation |
|---|---|---|
| **Rise time** | $$t_r = \frac{1.8}{\omega_n} = 1.8\sqrt{-\frac{I_{yy}}{M_\alpha}}$$ | A higher $$M_\alpha$$ or lower pitch inertia yields a faster initial pitch response. |
| **Settling time** | $$t_s = \frac{5}{\zeta\omega_n} = \frac{5}{-M_q/2I_{yy}} = -\frac{10I_{yy}}{M_q}$$ | Settling time is only dependent on pitch damping, $$M_q$$, and pitch inertia and is independent of $$M_\alpha$$. |
| **Maximum overshoot** | $$M_p = e^{-\zeta\pi/\sqrt{1-\zeta^2}} = e^{-\pi M_q/\sqrt{-4I_{yy}M_\alpha - M_q^2}}$$ | Increasing $$M_q$$ reduces overshoot, but increasing $$M_\alpha$$ without increasing $$\zeta$$ will increase overshoot. |

### Steady State

For a step elevator input of $$\Delta_e(s) = \frac{\delta_{e,0}}{s}$$ gives steady-state pitch angle:

$$
\Theta_{ss} = \lim_{s \to 0} s \cdot P(s)\frac{\delta_{e,0}}{s} = K\delta_{e,0} = \left(-\frac{M_{\delta_e}}{M_\alpha}\right)\delta_{e,0}
$$

The step input produces a finite steady-state gain K.

---

## 3. Feedback Control

A PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch response.
Although the open-loop system is stable, feedback control can improve reference tracking,
transient response, and disturbance rejection.

### Block Diagram

<div class="fig">
  <img src="figures/block_diagram.png" alt="PD pitch control block diagram">
</div>

- **Outer loop:** Compares the measured pitch angle θ to the reference pitch angle θ_ref.
- **Inner loop:** Measures the pitch angular velocity q to provide damping.

**Error:**

$$
e = \theta_{ref} - \theta
$$

**Control law:**

$$
\delta_e = K_p(\theta_{ref} - \theta) - K_d q
$$

where $$K_p$$ and $$K_d$$ are the proportional and derivative gains, respectively.

### Closed-Loop Transfer Function

The aircraft transfer function is:

$$
P(s) = \frac{b}{s^2 + a_1 s + a_0}
\qquad \text{where } a_0 = -\frac{M_\alpha}{I_{yy}},\ a_1 = -\frac{M_q}{I_{yy}},\ \text{and } b = \frac{M_{\delta_e}}{I_{yy}}
$$

The closed-loop transfer function is:

$$
T(s) = \frac{\Theta(s)}{\Theta_{ref}(s)} = \frac{bK_p}{s^2 + (a_1 + bK_d)s + (a_0 + bK_p)}
$$

Since b is negative under the chosen elevator deflection convention, negative controller gains are
selected to increase effective stiffness and damping.

### Steady-State Error

For a constant reference input and no disturbance, assuming closed-loop stability:

$$
T(0) = \frac{bK_p}{a_0 + bK_p}
\qquad
e_{ss} = 1 - T(0) = \frac{a_0}{a_0 + bK_p} = \frac{1}{1 + \frac{bK_p}{a_0}}
$$

Increasing $$bK_p$$ reduces steady-state tracking error, but PD control cannot eliminate it completely.

### Proportional Control vs. PD Control

<table>
<tr><th></th><th>Proportional Control ($K_d = 0$)</th><th>Proportional-Derivative (PD) Control</th></tr>
<tr><td><b>Characteristic equation</b></td>
<td>$$s^2 + a_1 s + (a_0 + bK_p) = 0$$</td>
<td>$$s^2 + (a_1 + bK_d)s + (a_0 + bK_p) = 0$$</td></tr>
<tr><td><b>Natural frequency</b></td>
<td>$$\omega_n = \sqrt{a_0 + bK_p}$$</td>
<td>$$\omega_n = \sqrt{a_0 + bK_p}$$</td></tr>
<tr><td><b>Damping ratio</b></td>
<td>$$\zeta = \frac{a_1}{2\sqrt{a_0 + bK_p}}$$</td>
<td>$$\zeta = \frac{a_1 + bK_d}{2\sqrt{a_0 + bK_p}}$$</td></tr>
<tr><td><b>Stability conditions</b></td>
<td>$$a_1 > 0,\quad a_0 + bK_p > 0$$</td>
<td>$$a_1 + bK_d > 0,\quad a_0 + bK_p > 0$$</td></tr>
<tr><td><b>Effect</b></td>
<td>Proportional control increases effective pitch stiffness and reduces steady-state tracking error when $bK_p$ increases. However, it does not directly increase damping, so greater proportional action may increase overshoot.</td>
<td>Unlike proportional control alone, PD control lets you adjust both effective stiffness and damping. Appropriate gain selection can reduce overshoot, improve settling time, and reduce steady-state tracking error through proportional action.</td></tr>
</table>

---

## 4. Disturbance Rejection

This section tests how well the aircraft holds its pitch angle when something pushes it off course,
and shows that an open-loop aircraft cannot do this at all. The disturbance d is modeled as a
constant extra elevator deflection that adds to the controller output at the controller input. We
used d = 0.02 rad as a step that switches on at t = 0, with the reference held at zero so that any
pitch motion is caused by the disturbance alone.

A PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch
response. Although the open-loop system is stable, feedback control can improve reference
tracking, transient response, and disturbance rejection.

$$
\ddot{\theta} + (a_1 + bK_d)\dot{\theta} + (a_0 + bK_p)\theta = bd
\qquad
\theta_{ss} = \frac{bd}{a_0 + bK_p}
$$

Feedback divides the offset by $$1 + \frac{bK_p}{a_0}$$, so a larger $$K_p$$ gives a smaller offset. $$K_d$$ does not
change it since $$K_d$$ goes to zero at steady state. A PD controller can reduce the offset, but can't remove it.

---

## Conclusion

<div class="box">
Through this project, we modeled aircraft pitch dynamics as a second-order linear system and
investigated its response under different control strategies. The open-loop analysis demonstrated
that the simplified system is stable under the assumed parameter conditions. Proportional control
improves reference tracking, while proportional-derivative control provides additional flexibility
in adjusting damping and transient response. Feedback control also reduces the steady-state
effects of external disturbances. Although the model neglects more complex aircraft dynamics, it
shows how system dynamics and feedback control apply to aircraft motion.
</div>

## References

1. [Cornell MAE 5070: Dynamic Stability](https://courses.cit.cornell.edu/mae5070/DynamicStability.pdf)
2. [Cornell MAE 5070 Lecture Notes](https://courses.cit.cornell.edu/mae5070/mae5070lecture.html)
3. [CTMS: Aircraft Pitch, System Modeling](https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=SystemModeling)
4. [CTMS: Aircraft Pitch, PID Controller Design](https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=ControlPID)
5. Cornell MAE 3260 lecture notes
