# True Wireless Charging using Magnetic Resonance Coupling

Project report and slides for a proof-of-concept wireless charging system using
magnetic resonance coupling (MRC). The implementation demonstrates mid-range,
contactless power transfer using tuned LC circuits and hand-wound coils operating
around 1 MHz.

**Authors:** Anveshan Timsina, Sandesh Dhital, Saroj Nagarkoti, Utsab Dahal

**Submitted:** May, 2025

**Brief:** This repository contains a student project (report and slides) that
investigates the design, simulation, and hardware prototyping of an MRC-based
wireless power transfer (WPT) system. The work includes coil design, a Class-B
power amplifier, receiver circuitry, simulations (LTSpice/ANSYS), and a
proof-of-concept hardware build delivering up to ~0.5 W over short distances
(tens of centimetres) with analysis of efficiency vs distance and orientation.

**Highlights**

- Magnetic resonance coupling approach for mid-range WPT
- Hand-wound helical coil designs and tuning via LC networks
- Class-B BJT power amplifier (TIP41/TIP42) for transmitter
- Simulations (LTSpice, ANSYS) and physical measurements

**Hardware components (high level)**

- Transmitting and receiving coils (self-made helical copper coils)
- Power amplifier (TIP41/TIP42 BJTs), power resistors, capacitors, diodes
- Dual DC power supply, voltage regulator (LM7805), rechargeable battery

**Software / Tools used**

- LTSpice for circuit simulation
- ANSYS for electromagnetic simulation and coupling analysis
- Proteus / PCB Wizard used for schematic / PCB layout

**How to reproduce / try the project**

1. Review the full project report and slides (links below) for circuit diagrams
   and measured results.
2. Use LTSpice (or equivalent) to simulate the transmitter LC tank and receiver
   circuits at the reported resonant frequency (~1 MHz). Refer to component
   values in the report.
3. Wind the transmitter and receiver coils with the documented geometry and
   number of turns; tune the LC network for resonance using variable capacitors.
4. Assemble the Class-B amplifier on a breadboard/PCB, power from a dual DC
   supply, and validate with an oscilloscope before connecting the coils.
5. Measure received AC/DC voltage vs separation and orientation; compare with
   the report's plots (efficiency vs distance, coupling coefficient, etc.).

**Included files**

- Project report (detailed): [Report PDF](%5BReport%5D%20True%20Wireless%20Charging%20using%20Magnetic%20Resonance%20Coupling/True%20Wireless%20Charging%20using%20Magnetic%20Resonance%20Coupling.pdf)
- Presentation slides: [Slides PDF](%5BSlide%5D%20True%20Wireless%20Charging%20using%20Magnetic%20Resonance%20Coupling/True%20Wireless%20Charging%20using%20Magnetic%20Resonance%20Coupling.pdf)

**Results summary (short)**

- Proof-of-concept shows measurable wireless power transfer at ~1 MHz using
  tuned coils and a Class-B amplifier. Efficiency and received power fall with
  distance and depend on coil orientation and geometry. The report contains
  simulation plots, ANSYS coupling data, and measured hardware graphs.

**Future work / enhancements**

- Use larger or optimized coil geometries (e.g. Litz wire) to reduce skin effect
- Integrate a stable high-frequency oscillator instead of manual signal source
- Improve amplifier using MOSFET-based high-efficiency topologies (Class-E)
- Miniaturize receiver and add power-management/charging control for batteries

**Credits & License**
This work was completed as a student project at Tribhuvan University, Institute
of Engineering — Thapathali Campus (May 2025). See the project report for
supervisor and contributor acknowledgements. For reuse or redistribution,
contact the project authors.
