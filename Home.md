Welcome to the Inverter-drive-training wiki!

# Inverter Drive Training – System Overview

This repository is a hands-on learning project focused on inverter control and motor control firmware development using a low-level, register-oriented approach.

The main objective is to build a complete control stack from scratch, progressing from open-loop operation to fully closed-loop Field-Oriented Control (FOC), with an emphasis on determinism, timing, and real-time behavior.

---

## 🎯 Project Goals

- Develop a deep understanding of motor control algorithms and power electronics interaction
- Implement peripheral drivers at register level (ADC, PWM, UART, timers)
- Achieve deterministic behavior in time-critical control loops
- Synchronize ADC sampling with PWM switching for accurate current measurement
- Build a full FOC pipeline using a single-shunt current sensing strategy

---

## ⚙️ System Architecture

The system is structured in modular layers:

### 1. Hardware Abstraction (Drivers)
Low-level drivers implemented from scratch:
- TIM1: Center-aligned PWM generation
- ADC: External trigger-based sampling (synchronized with PWM)
- UART: Interrupt-based communication
- Timers: System scheduling and time base

### 2. Control Layer
Implements the motor control logic:
- Space Vector PWM (SVPWM)
- DC-link current sampling
- Phase current reconstruction (single-shunt)
- Clarke and Park transformations
- Current control loops (Id/Iq)

### 3. Application Layer
- Motor startup sequence
- System state management
- Integration of control and communication modules

---

## ⏱️ Timing & Synchronization

A key aspect of this project is precise timing control:

- PWM is generated using a center-aligned mode to ensure symmetry
- ADC conversions are triggered by timer events (TIM1 TRGO2)
- Sampling is aligned with low-noise regions of the PWM waveform
- Conversion latency and ISR timing are characterized and validated (~1 µs)

This deterministic timing is essential for reliable current reconstruction and stable FOC operation.

---

## 🔌 Current Sensing Strategy

The system uses a **single-shunt current sensing method**, where:

- Only the DC-link current is measured
- Phase currents are reconstructed based on PWM switching states
- Accurate timing of sampling is critical to obtain valid measurements

---

## 🚀 Development Approach

This project follows an incremental approach:

1. Open-loop motor control (SVPWM)
2. Peripheral driver development
3. ADC-PWM synchronization
4. FOC pipeline definition
5. Step-by-step implementation of closed-loop control

Each stage is tracked using GitHub issues, milestones, and project boards.

---

## 🧠 Key Focus Areas

- Real-time embedded systems design
- Deterministic interrupt-driven execution
- Low-level hardware control
- Motor control theory applied to firmware
- Clean and modular architecture (MISRA-oriented)

---

## 📌 Current Status

- Open-loop control: ✅ Completed
- ADC synchronized with PWM: ✅ Completed
- System infrastructure (UART, scheduler, CI): ✅ Completed
- FOC closed-loop implementation: 🚧 In progress

---

This repository is both a technical exploration and a continuously evolving learning platform for embedded motor control systems.