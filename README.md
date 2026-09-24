# DC Motor Speed Control Using MATLAB/Simulink

## Overview
Simulation of a wound-field DC motor using **armature-resistance speed control** in MATLAB/Simulink.

Three armature resistors (R1, R2, R3) are progressively bypassed at **2.5 s, 5 s and 7.5 s** to study the effect on motor speed.

## Main Components
- Wound-field DC Machine
- Armature and field supplies
- R1, R2, R3 with bypass switches
- Step blocks
- `powergui`
- Scope

## Key Parameters
- Load torque: **1 N·m**
- Simulation time: **10 s**
- Armature resistance: **2.581 Ω**
- Armature inductance: **0.028 H**
- Field resistance: **281.2 Ω**
- Field inductance: **156 H**
- Inertia: **0.02215**

## Working Principle
Reducing armature resistance causes:

**Resistance ↓ → Ia ↑ → Te ↑ → Speed ↑ → Back EMF ↑ → Ia/Te settle**

The simulation demonstrates the transient and steady-state speed response of the DC motor.

## Files
- `speed_control.slx` — Simulink model
- `simulink_model.png` — Model screenshot
- `output_waveform.png` — Output waveform
- `DC_Motor_Speed_Control_Simulink_Report_Final.pdf` — Project report

## Software
**MATLAB / Simulink**
