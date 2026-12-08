---
layout: default
title: "Pitch Perfect: Keeping an Aircraft in Control"
---

<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

# Pitch Perfect: Keeping an Aircraft in Control

**Topic of Interest:** Aircraft Pitch Dynamics and Control

## Abstract

This project investigates aircraft pitch dynamics and the effects of feedback control on system
performance. Using a simplified second-order linear model, we derive the governing differential
equations, state-space representation, and transfer function. We analyze open-loop stability,
transient response, and frequency response before examining proportional and proportional-derivative
control strategies. We also investigate how feedback control improves disturbance rejection. This
project demonstrates how system dynamics and control theory can predict and regulate aircraft pitch motion.

## Team

| Student | Task/Role | Portfolio |
|---|---|---|
| Constance Argenson | Feedback Control | Constance's Portfolio |
| Josie Chong | Open Loop Analysis | Josie's Portfolio |
| Lisa Iizuka | System modeling section | Lisa's Portfolio |
| Olivia Polsky | Disturbance Rejection | Olivia's Portfolio |

## MAE 3260 Concepts and Skills Applied

- Ordinary Differential Equations (ODEs)
- System Modeling and Linearization
- State-Space Representation
- Laplace Transforms
- Transfer Functions
- Characteristic Equations and Pole Analysis
- Second-Order System Dynamics
- Open-Loop and Closed-Loop Stability
- Transient Response Analysis (Rise Time, Settling Time, and Overshoot)
- Natural Frequency and Damping Ratio
- Frequency Response
- Block Diagrams
- Proportional (P) Control
- Proportional-Derivative (PD) Control
- Steady-State Response and Tracking Error
- Disturbance Rejection

## System Modeling

![Aircraft pitch dynamics](figures/pitch_dynamics_sketch.png)

*Aircraft pitch dynamics illustrating pitch angle, pitch angular velocity, and elevator deflection.*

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

## Open-loop Analysis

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
P(s) = \frac{\Theta(s)}{\Delta_e(s)} = \frac{M_{\delta_e}/I_{yy}}{s^2 - \left(\frac{M_q}{I_{yy}}\right)s - \left(\frac{M_\alpha}{I_{yy}}\right)
