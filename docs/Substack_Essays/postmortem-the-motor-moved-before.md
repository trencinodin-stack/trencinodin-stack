---
title: "Postmortem: The Motor Moved Before Boot & The Fallacy of Firmware Defaults"
subtitle: "Why software-defined safety cannot enforce constraints before microcontroller bootloaders complete, and how floating Hi-Z lines break physical fail-closed guarantees."
date: 2026-10-25
substack_url: https://founderarcstoneos.substack.com/p/postmortem-the-motor-moved-before
raw_md_url: https://raw.githubusercontent.com/trencinodin-stack/trencinodin-stack/main/docs/Substack_Essays/postmortem-the-motor-moved-before.md
epistemic_scope: NON-NORMATIVE / DISCOVERY (outside A-77-DELTA-SHIELD-LOCKED proof scope)
---

# Postmortem: The Motor Moved Before Boot & The Fallacy of Firmware Defaults

*Why software-defined safety cannot enforce constraints before microcontroller bootloaders complete, and how floating Hi-Z lines break physical fail-closed guarantees.*

**Author:** Jesse Tuohy · **Published:** 2026-10-25 · **Canonical Substack:** https://founderarcstoneos.substack.com/p/postmortem-the-motor-moved-before

---

*Arcstone Adaptive Science Systems | Canonical Root: admissibilityscience.com*

*Master Identifier: A-77-DELTA-SHIELD-LOCKED*

*Reference Standard: ARC-SPEC-2026-EPISTEMIC-01*

### The Executive Incident / Failure Mode

During power-cycling and brownout recovery tests on an autonomous edge actuator node, a high-torque robotic steering motor pulsed at 100% duty cycle for 180 milliseconds before the microcontroller’s main firmware loop began execution. The system was running verified safety firmware designed to keep motor enable lines de-asserted by default. Despite the codebase containing explicit `#![no_std]` initialization logic setting all GPIO registers to low, the physical actuator energized during the un-driven reset window, causing mechanical over-travel and triggering a hardware limit fault.

### The Architectural Fallacy (Why Legacy Guardrails Fail)

The systemic vulnerability is **The Software-Defined Initialization Fallacy**:

```
[ Power Rail Ramps (0V -> 3.3V) ]
               │
               ▼
┌──────────────────────────────────────────────┐
│  RESET / BOOTLOADER PHASE (0 to 180ms)        │
│  - CPU is halted or executing ROM bootloader │
│  - Firmware has NOT executed                 │
│  - GPIO output drivers sit in Hi-Z (Tri-State)│
└──────────────────────┬───────────────────────┘
                       │ ⚡ Gate floats to Vgs(th) via leakage
                       ▼
[ Uncontrolled Gate Voltage -> MOSFET Conducts -> Actuator Pulses ]
                       │
                       ▼
┌──────────────────────────────────────────────┐
│  FIRMWARE ENTRY (180ms+)                     │
│  - "gpio.write(PinMode::OutputLow)" runs     │
│  - TOO LATE: Physical state already mutated  │
└──────────────────────────────────────────────┘

```

Software engineers assume that if the first line of executable code drives an actuator pin low, the system is fail-closed by default. This ignores semiconductor reality:

1.

**The Hi-Z Window:** Between power-on reset (POR) assertion and the completion of bootloader initialization, microcontroller GPIO pins enter a High-Impedance (Hi-Z / Tri-State) mode.
2.

**Capacitive Floating:** In a high-impedance state, the gate of a downstream switching MOSFET or gate driver is not actively tied to ground. Parasitic board capacitance, thermal drift, and adjacent trace cross-talk pull the floating pin voltage past the threshold (V_gs > V_th), turning the physical switch on.
3.

**The Software Precedence Trap:** Software invariants cannot govern a system whose execution clock has not stabilized. Writing “safe defaults” in Rust, C, or Ada is irrelevant during the hardware transition phase.

### The Disambiguation Matrix

-

**Initial State Authority:**

-

*Legacy / Permissive:* Firmware configuration routines (`main()` entry point).
-

*Canonical Invariant:* Hardwired physical biasing prior to clock stability (I_reset).

-

**Tri-State / Hi-Z Handling:**

-

*Legacy / Permissive:* Left floating; assumes unconfigured pins draw negligible current.
-

*Canonical Invariant:* Actively clamped to circuit ground (⊥) via dedicated pull-down networks.

-

**Reset Invariant Boundary:**

-

*Legacy / Permissive:* Software-defined state machine starts at `PC = 0x0000_0000`.
-

*Canonical Invariant:* State machine starts at V_rail = 0V and requires Schmitt-triggered POR release.

-

**Safety Invariant:**

-

*Legacy / Permissive:* Logic-level assertion (D(a) = DENY).
-

*Canonical Invariant:* Electrical gate clamp (¬PowerGood ⟹ ActuatorInhibited).

### The Microarchitectural Remedy: Auxiliary Axiom I-reset

To guarantee that the physical layer obeys the Non-Authorization Safety Invariant (I₁: D(a) = DENY ⟹ Δₑₓₜₑᵣₙₐₗ = 0), pure software specifications must be bound to **Hardware Default Biasing (Iᵣₑₛₑₜ)**:

>

For all s ∈ ResetStates: Vₚᵢₙ(s) = ⊥ via Physical Pull-Down Impedance (R_pd ≤ 10 kΩ)

```
                V_CC (Microcontroller Core)
                     │
              ┌──────┴──────┐
              │  MCU GPIO   │
              │  (Hi-Z at   │
              │   Startup)  │
              └──────┬──────┘
                     │
                     ├──────────────────────────┐
                     │                          │
              ┌──────┴──────┐            ┌──────┴──────┐
              │    10kΩ     │            │ Gate Driver │
              │  Pull-Down  │            │ (INHIBITED) │
              │  Resistor   │            └──────┬──────┘
              └──────┬──────┘                   │
                     │                          ▼
                    GND               [ Actuator Output: OFF ]

```

1.

**Hardware-Enforced ⊥ (Lattice Bottom):** Actuator driver lines must incorporate dedicated, hardwired pull-down resistors (or pull-ups for active-low enable gates) sized to sink maximum specified pin leakage current (I_leak ≤ 5 µA), keeping gate voltages well below conduction thresholds until the MCU actively drives the line.
2.

**Power-On Reset (POR) Interlock:** Actuator power stages must remain mechanically or electrically isolated via a hardware supervisor circuit (such as active-low `/SHDN` or a physical hardware interlock) that releases only after:

-

Power rails reach ±1% operating tolerance.
-

Internal oscillator PLL locks.
-

The MCU asserts an active “Heartbeat/Health” pulse train out-of-band.

### Systemic Takeaway for Autonomous Systems

You cannot write a software invariant to protect against a state where your software is not running. Safety does not begin when your runtime executes its first instruction—it begins the microsecond electrical current enters the PCB.

If your “fail-closed” architecture depends on firmware initialization to keep physical outputs turned off, your system is not fail-closed; it is fail-open with a 100-millisecond race condition.

### Level 1 Regression Fixture Directives

For inclusion in `arcstone-continuity-core`:

```
#[test]
fn test_physical_reset_pin_clamp() {
    let mut power_rail = MockPowerRail::new(0.0 /* Volts */);
    let mut mcu = MockMcu::new();
    let actuator_gate = McuPin::new(PinMode::HighImpedance);

    // Phase 1: Power ramps up to 3.3V while MCU is in reset
    power_rail.ramp_to(3.3);
    assert_eq!(mcu.state(), McuState::ResetHold);

    // Assert Hardware Invariant I_reset: Pin must pull to GND (<= 0.2V) via R_pd
    assert!(actuator_gate.voltage() <= 0.2, "Hi-Z pin floated during reset window!");
    assert_eq!(actuator_gate.conduction_state(), Conduction::Off);

    // Phase 2: Bootloader completes, firmware takes ownership
    mcu.boot_complete();
    assert_eq!(actuator_gate.conduction_state(), Conduction::Off);
}
```
