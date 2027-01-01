# Industrial Automation — PLC Sequential Control with GRAFCET

Design of an automated production process using **GRAFCET** (Sequential Function Chart, IEC 61131-3 SFC) and **PLC** programming: from functional analysis and I/O definition to a safe, maintainable sequential control programme.

> **Status:** portfolio project — design methodology, sequence specification and implementation approach documented here; GRAFCET diagrams and PLC programme exports to be added with the source files.

## Process overview

A representative automated station sequence:

1. **Idle / initial step** — machine at rest, actuators in home position, waiting for start conditions
2. **Part loading & clamping** — presence detection, clamp actuation, confirmation sensors
3. **Processing** — timed / sensor-confirmed operation (pressing, drilling, dosing or transfer, depending on station)
4. **Quality / presence check** — verify operation complete before release
5. **Unclamping & ejection** — release part, confirm ejection, count cycle
6. **Return to initial step** — ready for the next cycle, or stop on operator request / fault

## GRAFCET design

- **Steps and transitions** modelled explicitly — every transition guarded by sensor confirmations, timers or operator actions, never by assumption
- **Divergences** for operating modes: automatic cycle, manual / jog mode, and fault handling
- **Safety & fault management:** emergency-stop handling, actuator timeout faults (commanded but not confirmed), sensor plausibility checks, and a defined recovery / re-initialisation sequence
- **Mode management (GEMMA-style thinking):** production, stop, fault and restart procedures treated as first-class states, not afterthoughts

```text
[0 Idle] ── start + part present + guards closed ──► [1 Clamp]
[1 Clamp] ── clamp confirmed ──► [2 Process]
[2 Process] ── process complete + check OK ──► [3 Unclamp / eject]
[3] ── ejection confirmed ──► [0 Idle]   (cycle counter +1)
Any step ── timeout / e-stop / guard open ──► [Fault] ── reset + home ──► [0]
```

## Implementation

| Layer | Technology / practice |
| --- | --- |
| Controller | PLC, IEC 61131-3 languages (SFC / GRAFCET, Ladder, Structured Text) |
| Field devices | Inductive / photoelectric sensors, limit switches, pneumatic cylinders & valves, motors |
| Interface | Start/stop, mode selector, fault reset, cycle counter, HMI status concepts |
| Documentation | I/O list, GRAFCET chart, transition conditions, fault table, test checklist |

## Engineering principles applied

- **Confirm, don't assume:** every actuator command waits for its feedback sensor, with a timeout fault if confirmation never arrives
- **Interlocks in logic and in hardware thinking:** guards, e-stop chain and safe restart after power loss
- **Readable programme structure:** one GRAFCET per machine function, named steps, commented transitions — a maintenance technician should be able to follow the sequence at 2 a.m.
- **Test before commissioning:** dry-cycle testing, fault injection (blocked sensor, stuck actuator) and mode-by-mode validation

## Roadmap

- [ ] Publish GRAFCET diagram (PDF / image) and I/O list
- [ ] Add PLC programme export and HMI screen captures
- [ ] Fault table with operator recovery procedures
- [ ] Simulation / digital-twin note for offline sequence testing

## Author

**Mouisse Mohamed** — Robotics & Embedded Systems Engineer, Fez, Morocco.
[LinkedIn](https://www.linkedin.com/in/mohamed-mouisse/) · [GitHub profile](https://github.com/mouisse-mohamed)
