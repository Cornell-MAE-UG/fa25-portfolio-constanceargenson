---
layout: project
title: Pitch Perfect
permalink: /projects/pitch-perfect/
description: Modeling and controlling an aircraft's pitch using feedback control.
---

Title: Pitch Perfect: Keeping an Aircraft in Control ⭐
Topic of Interest: Aircraft Pitch Dynamics and Control
Abstract: 
This project investigates aircraft pitch dynamics and the effects of feedback control on system performance. Using a simplified second-order linear model, we derive the governing differential equations, state-space representation, and transfer function. We analyze open-loop stability, transient response, and frequency response before examining proportional and proportional-derivative control strategies. We also investigate how feedback control improves disturbance rejection. This project demonstrates how system dynamics and control theory can predict and regulate aircraft pitch motion.
Student
Task/Role
Portfolio (link)
Constance Argenson
Feedback Control
Constance's Portfolio
Josie Chong
Open Loop Analysis
Josie's Portfolio 
Lisa Iizuka
System modeling section
Lisa's Portfolio 
Olivia Polsky
Disturbance Rejection
Olivia's Portfolio

MAE 3260 Concepts and Skills Applied
Ordinary Differential Equations (ODEs)
System Modeling and Linearization
State-Space Representation
Laplace Transforms
Transfer Functions
Characteristic Equations and Pole Analysis
Second-Order System Dynamics
Open-Loop and Closed-Loop Stability
Transient Response Analysis (Rise Time, Settling Time, and Overshoot)
Natural Frequency and Damping Ratio
Frequency Response
Block Diagrams
Proportional (P) Control
Proportional-Derivative (PD) Control
Steady-State Response and Tracking Error
Disturbance Rejection
System Modeling:

Aircraft pitch dynamics illustrating pitch angle, pitch angular velocity, and elevator deflection.
System variables and parameters
Unless otherwise specified, the dynamic variables represent small perturbations from the steady, trimmed flight condition.
Variable
Description
Units

Aircraft pitch angle
rad
δₑ
Elevator deflection angle
rad
q
Pitch angular velocity
rad/s
α
Angle of attack
rad
Iyy
Mass moment of inertia about the pitch axis
kg*m2
M
Net pitching moment about the CG
N*m



System input and output:
Input: Elevator deflection angle → u(t) = δₑ(t)
Output: Aircraft pitch angle → y(t) = θ(t)
Modeling Assumptions: 
The aircraft is modeled as a rigid body.
Only longitudinal motion is considered; roll and yaw are neglected.
The aircraft operates near a steady, trimmed flight condition.
Small perturbations allow linearization of the equations.
Aircraft mass and moment of inertia remain constant.
Forward airspeed is approximately constant.
Elevator actuator dynamics are neglected.
The flight-path angle is assumed to remain approximately constant during small perturbations about trimmed flight, allowing the angle-of-attack perturbation to be approximated by the pitch angle perturbation (α ≈ θ).
Governing differential equations:
Newton’s second law for rotational motion
MCG=Iyyθ
Definition of pitch angular velocity
q=
Substituting pitch angular velocity
Iyyq=M 
Linearized pitching moment
M=M+Mqq+Mee
Substituting the pitching moment
Iyyq=M+Mqq+Mee
Rearranging for pitch angular acceleration
q=MIyy+MqIyyq+MeIyye


Applying the constant flight-path angle approximation (α ≈ θ), the governing differential equations simplify to:
=q
q=MIyy+MqIyyq+MeIyye
State vector: x = [θ; q]
Standard state space equations: ẋ = Ax + Bu & y = Cx + Du
State matrix A
State matrix B
State matrix C
State matrix D
A =
⎡ 0                     1 ⎤
⎣ M_α/Iᵧᵧ M_q/Iᵧᵧ ⎦
B =
⎡ 0            ⎤
⎣ M_δₑ/Iᵧᵧ ⎦
C = [1 0]

D = 0

The output matrix C selects the pitch angle from the state vector, while D is zero because elevator deflection does not instantaneously change the aircraft's pitch angle.
M
Pitching moment derivative with respect to angle of attack
N*m/rad
Mq
Pitching moment derivative with respect to pitch rate
N*m*s/rad
Me
Pitching moment derivative with respect to elevator deflection
N*m/rad

Transfer Function:
The transfer function is obtained from the state-space representation using the following relationship:
P(s)=(s)e(s)=C(sI-A)-1B+D
Model Interpretation:
The resulting model represents the aircraft pitch dynamics as a second-order linear system with two state variables: pitch angle (θ) and pitch angular velocity (q). The elevator deflection (δₑ) serves as the control input, while the pitch angle (θ) is the system output. Assuming a constant flight-path angle simplifies the aircraft dynamics while capturing the relationship between elevator deflection and pitch motion. This model provides the foundation for subsequent open-loop analysis, feedback control design, and disturbance-rejection analysis.

Open-loop Analysis
Open-loop Transfer Function Derivation: 
q=MIyy+MqIyyq+MeIyye

To express the open-loop system only in terms of the input elevator deflection e(t) and output pitch angle (t), we assume a constant flight-path angle during short-period perturbations, or 0, which relates the angle of attack to the pitch angle, or . If we substitute in the definition of pitch angular velocity, q=, and the angle of attack and pitch angle relation, we get a second-order linear differential equation: 

=MIyy+MqIyy+MeIyye

Taking the Laplace transform of the equation with zero initial conditions, we get the open-loop transfer function: 

P(s)=(s)e(s)=Me/Iyys2-(MqIyy)s-(MIyy)

From this, we can solve for the natural frequency, n, damping ratio, , and DC gain, K:

n=-MIyy, =-Mq2-IyyM, K=-MeM

Parameter Characterization and Sign Convention:

For a conventional, statically stable fixed-wing aircraft in steady cruise: 

Iyy>0: resists angular acceleration; increasing the pitch moment of inertia slows down the aircraft’s pitch response
M<0: represents longitudinal stability; a negative value ensures that a nose-down moment restores a positive  value
Mq<0: opposes angular velocity
Me<0: a positive deflection produces a negative pitching moment

Open-Loop Stability Analysis:

The poles of the open-loop are the roots of the characteristic polynomial s2-(MqIyy)s-(MIyy):
s=Mq2Iyy(Mq2Iyy)2+MIyy
Since Iyy>0, Mq<0, and M<0, both coefficients -MqIyy and -MIyy are positive. Therefore, all poles lie on the open left half of the complex plane and the system is asymptotically stable. 

Step and Frequency Response:

For a step elevator input of e(t)=e,0u(t) in the typical underdamped regime of 0<<1, the pitch angle exhibits a damped sinusoidal oscillation:
(t)=Ke,0[1-11-2e-ntsin(dt+arccos)] 
where d=-MIyy-(Mq2Iyy)2

Evaluating P(j) would show a low-frequency magnitude that is flat at MeM with -180 phase. Near the natural frequency, n=-MIyy, a lightly damped aircraft with a damping ratio under ~0.1 (Cornell) will have a resonant peak. 

Transient Response: 

In the underdamped regime again:

Rise time: tr=1.8n=1.8-IyyM, thus a higher M or lower pitch inertia yields a faster initial pitch response. 
Settling time: ts=5n=5-Mq2Iyy=-10IyyMq, settling time is only dependent on pitch damping, Mq, and pitch inertia and is independent of Ma
Maximum overshoot: Mp=e-1-2=e-Mq-4IyyM-Mq2, increasing Mq reduces overshoot, but increasing M without increasing  will increase overshoot

Steady State:

For a step elevator input of e(s)=e,0s gives steady-state pitch angle: 
ss=s0sP(s)e,0s=Ke,0=(-MeM)e,0
The step input produces a finite steady-state gain K.  
Feedback Control
A PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch response. Although the open-loop system is stable, feedback control can improve reference tracking, transient response, and disturbance rejection.
Block Diagram

Outer loop: Compares the measured pitch angle θ to the reference pitch angle θ_ref.
Inner loop: Measures the pitch angular velocity q to provide damping.
Error:
e=ref-
Control law:
e=Kp(ref-)-Kdq
where Kp and Kd are the proportional and derivative gains, respectively.
Closed-Loop Transfer Function
The aircraft transfer function is:
P(s)=bs2+a1s+a0
where a0=-MIyy, a1=-MqIyy, and b=MeIyy
The closed-loop transfer function is:
T(s)=(s)ref(s)=bKps2+(a1+bKd)s+(a0+bKp)
Since b is negative under the chosen elevator deflection convention, negative controller gains are selected to increase effective stiffness and damping.
Steady-State Error
For a constant reference input and no disturbance, assuming closed-loop stability:
T(0)=bKpa0+bKp
ess=1-T(0)=a0a0+bKp=11+bKpa0
Increasing bKp reduces steady-state tracking error, but PD control cannot eliminate it completely.
Proportional Control (Kd = 0)
Characteristic equation:
s2+a1s+(a0+bKp)=0
Natural frequency and damping ratio:
n=a0+bKp
=a12a0+bKp
Stability conditions:
a1>0
a0+bKp>0
Proportional control increases effective pitch stiffness and reduces steady-state tracking error when bKp increases. However, it does not directly increase damping, so greater proportional action may increase overshoot.
Proportional-Derivative (PD) Control
Characteristic equation:
 s2+(a1+bKd)s+(a0+bKp)=0
Natural frequency and damping ratio:
n=a0+bKp
=a1+bKd2a0+bKp
Stability conditions:
a1+bKd>0
a0+bKp>0
Unlike proportional control alone, PD control lets you adjust both effective stiffness and damping. Appropriate gain selection can reduce overshoot, improve settling time, and reduce steady-state tracking error through proportional action.

Disturbance Rejection
This section tests how well the aircraft holds its pitch angle when something pushes it off course, and shows that an open-loop aircraft cannot do this at all. The disturbance d is modeled as a constant extra elevator deflection that adds to the controller output at the controller input. We used d = 0.02 rad as a step that switches on at t = 0, with the reference held at zero so that any pitch motion is caused by the disturbance alone. 
A PD controller uses pitch angle and pitch rate feedback to regulate the aircraft's pitch response. Although the open-loop system is stable, feedback control can improve reference tracking, transient response, and disturbance rejection.
+(a1+bKd)+(a0+bKp)=bd
ss=bda0+bKp
Feedback divides the offset by 1+bKpa0, so a larger Kp gives a smaller offset. Kd does not change it since Kd goes to zero at steady state. A PD controller can reduce the offset, but can't remove it. 
Conclusion
Through this project, we modeled aircraft pitch dynamics as a second-order linear system and investigated its response under different control strategies. The open-loop analysis demonstrated that the simplified system is stable under the assumed parameter conditions. Proportional control improves reference tracking, while proportional-derivative control provides additional flexibility in adjusting damping and transient response. Feedback control also reduces the steady-state effects of external disturbances. Although the model neglects more complex aircraft dynamics, it shows how system dynamics and feedback control apply to aircraft motion.


References:
https://courses.cit.cornell.edu/mae5070/DynamicStability.pdf 
https://courses.cit.cornell.edu/mae5070/mae5070lecture.html?utm_ 
https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=SystemModeling&utm_ 
https://ctms.engin.umich.edu/CTMS/?example=AircraftPitch&section=ControlPID&utm_ 
Cornell MAE 3260 lecture notes 
