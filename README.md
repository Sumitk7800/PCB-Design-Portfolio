# PCB-Design-Portfolio
A collection of PCB design projects showcasing schematic design, circuit development, component placement, PCB layout, routing, and hardware design documentation.



# PCB Design Portfolio – Electronic Circuit Design and Hardware Development

Academic Engineering Projects | Department of Electronics and Communication Engineering | Indian Institute of Information Technology, Design and Manufacturing (IIITDM) Kurnool.

| Parameter | Details |
|---|---|
| Designer | Sumit Kumar (124EC0014) |
| Institute | IIITDM Kurnool |
| Department | Electronics and Communication Engineering |
| Project Domain | PCB Design and Hardware Engineering |
| Total Projects | 5 |
| Design Software | Altium Designer |
| Design Methodology | Schematic-to-PCB Design |
| Applications | Power Electronics, Analog Circuits, Timing and Sensor-Based Systems |
| Verification | Design Rule Checking and Design Documentation |

## What this project does

This portfolio presents five printed circuit board (PCB) design projects covering analog electronics, regulated power supplies, timing circuits and sensor-based monitoring systems. The projects demonstrate the process of transforming electronic circuit concepts into structured PCB designs using Altium Designer.

The portfolio covers schematic capture, component selection, footprint assignment, component placement, electrical connectivity, PCB routing and design verification. Available manufacturing documentation and design rule check reports are also included.

The primary purpose of this portfolio is to demonstrate practical hardware design knowledge and an understanding of the schematic-to-PCB development process used in electronic product engineering.

## Objectives

The main objective of this portfolio is to develop practical knowledge of electronic circuit design and PCB development using professional electronic design automation tools.

- Design electronic circuits using Altium Designer.
- Develop accurate and organized circuit schematics.
- Understand electronic component selection and footprint assignment.
- Convert circuit schematics into PCB layouts.
- Perform systematic component placement and routing.
- Understand power distribution and electrical connectivity.
- Apply PCB design rules and identify layout violations.
- Generate and organize manufacturing documentation where applicable.
- Develop practical skills in hardware design and electronic product development.

## Projects Included in This Portfolio

| No. | Project Name | Application |
|---|---|---|
| 01 | 555 Timer-Based Monostable Multivibrator | Pulse generation and timing control |
| 02 | L7812-Based 12V Regulated Power Supply | Positive DC voltage regulation |
| 03 | 12V Regulated Power Supply – Preliminary Design | Power supply circuit development |
| 04 | Dual-Rail ±12V Regulated Power Supply | Positive and negative voltage regulation |
| 05 | Water Level Indicator and Alarm System | Liquid level monitoring and alert generation |

## Working Principle

### Project 1 – 555 Timer-Based Monostable Multivibrator

The monostable multivibrator is designed using a 555 timer IC to generate a single output pulse whenever a suitable trigger signal is applied. The circuit normally remains in a stable state until an external trigger initiates a temporary change in the output.

The timing resistor and capacitor determine the duration of the generated pulse. After the capacitor reaches the internal threshold voltage, the timer returns to its original stable state.

The theoretical output pulse duration is:

**T = 1.1 × R × C**

Where:

- T = Output pulse duration in seconds
- R = Timing resistance in ohms
- C = Timing capacitance in farads

This circuit is useful in delay generation, pulse shaping, switching control and electronic timing applications.

[View Project Files](01-555-Timer-Monostable-Multivibrator/)

### Project 2 – L7812-Based 12V Regulated Power Supply

This project focuses on designing a regulated positive DC power supply using the L7812 voltage regulator. The circuit is intended to convert a suitable unregulated DC input into a stable positive 12V output.

The voltage regulator maintains the required output voltage when the input voltage, load current and thermal conditions remain within its specified operating limits. The PCB design includes the regulator and input/output connections required for power delivery.

The project demonstrates voltage regulation, power supply schematic development, component placement and PCB routing.

[View Project Files](02-L7812-12V-Regulated-Power-Supply/)

### Project 3 – 12V Regulated Power Supply – Preliminary Design

This project represents a preliminary stage of a 12V regulated power supply design. It focuses on the initial development and organization of a power regulation circuit within the Altium Designer environment.

The project is included to demonstrate the early stages of schematic development, circuit planning and electronic design organization.

The intended application is regulated DC power delivery. However, the completeness and electrical operation of the available preliminary design require further verification before implementation or fabrication.

[View Project Files](03-12V-Regulated-Supply-Preliminary/)

### Project 4 – Dual-Rail ±12V Regulated Power Supply

The dual-rail regulated power supply is intended to provide positive and negative 12V DC outputs with respect to a common ground reference.

The design incorporates positive and negative voltage regulators, including the L7812CV and LM7912CT, to establish the two supply rails.

The positive regulator provides the +12V rail, while the negative regulator provides the -12V rail when supplied with appropriate input voltages.

Dual-rail power supplies are commonly used in operational amplifier circuits, analog signal processing, instrumentation systems and other electronic applications requiring bipolar supply voltages.

[View Project Files](04-Dual-Rail-12V-Regulated-Power-Supply/)

### Project 5 – Water Level Indicator and Alarm System

The water level indicator and alarm system is designed to monitor the water level inside a storage container and provide an indication when a particular level is reached.

The general operating principle involves detecting the electrical condition of sensing points positioned at different water levels. The sensing circuit processes these conditions to activate the corresponding indication or alarm output.

The project demonstrates the application of electronic sensing, indication circuits, hardware connectivity and PCB development in a practical monitoring system.

[View Project Files](05-Water-Level-Indicator-and-Alarm/)

## PCB Design Methodology

All projects are organized around the fundamental stages of electronic circuit and PCB development.

    Circuit Requirements
            |
            v
    Component Selection
            |
            v
    Schematic Capture
            |
            v
    Footprint Assignment
            |
            v
    PCB Layout Development
            |
            v
    Component Placement
            |
            v
    Track Routing
            |
            v
    Design Rule Checking
            |
            v
    Manufacturing Documentation

### Schematic Development

The schematic represents the electrical connections between the electronic components. It provides the foundation for understanding circuit functionality and transferring electrical connectivity into the PCB layout.

### Component Placement

Components are positioned on the PCB according to their electrical relationships, physical dimensions, accessibility and intended functionality. Proper placement helps simplify routing and improve the overall organization of the design.

### PCB Routing

Copper tracks are used to establish electrical connections between component pads according to the schematic connectivity. Routing considerations include track width, clearance, power distribution and board organization.

### Design Rule Checking

Design Rule Checking (DRC) is used to identify violations of configured PCB design constraints, such as insufficient clearance, routing errors and connectivity issues.

### Manufacturing Documentation

Where available, manufacturing files, bills of materials and supporting design documents are organized alongside the native PCB project files for future review and implementation.

## Key Results

The portfolio contains five separate Altium Designer project sets representing different applications of electronic circuit and PCB design.

The available design files demonstrate schematic development, PCB layout organization and the preparation of supporting engineering documentation. Saved verification reports provide information about the design status of selected projects.

| Project | Design Status | Saved DRC Result |
|---|---|---|
| 555 Timer Monostable Multivibrator | Schematic and PCB files available | Not available |
| L7812 12V Regulated Power Supply | PCB design available; corrections required | 14 violations |
| Preliminary 12V Regulated Supply | Preliminary design; verification required | Not available |
| Dual-Rail ±12V Power Supply | Design and manufacturing documentation available | 0 violations |
| Water Level Indicator and Alarm | Design, BOM and manufacturing exports available | 0 violations |

### Overall Portfolio Results

| Parameter | Result |
|---|---|
| Total PCB Project Sets | 5 |
| PCB Design Software | Altium Designer |
| Projects with Saved DRC Reports | 3 |
| Projects with Zero Saved DRC Violations | 2 |
| Projects with Recorded DRC Violations | 1 |
| Projects without Saved DRC Reports | 2 |
| Physical Fabrication Status | Not independently verified |
| Hardware Performance Testing | Not independently verified |

The saved DRC results indicate that the dual-rail power supply and water level indicator designs passed their recorded design rule checks with zero violations.

The L7812-based power supply requires correction of its recorded violations before fabrication. The remaining projects require further verification.

A successful DRC result does not independently establish correct circuit functionality or manufacturing readiness.

## Names Used in This Repository

| File Type | Description |
|---|---|
| .PrjPcb | Altium Designer PCB project file |
| .SchDoc | Electronic schematic document |
| .PcbDoc | PCB layout document |
| BOM | Bill of Materials |
| DRC | Design Rule Check |
| Manufacturing Files | PCB production-related output files |
| PDF | Technical and design documentation |
| Archive | Historical design files and backups |

## Repository Layout

The repository is organized into five independent project directories. Each project contains the available native design files, documentation, verification reports and manufacturing outputs.

    PCB-Design-Portfolio/
    |
    |-- 01-555-Timer-Monostable-Multivibrator/
    |
    |-- 02-L7812-12V-Regulated-Power-Supply/
    |
    |-- 03-12V-Regulated-Supply-Preliminary/
    |
    |-- 04-Dual-Rail-12V-Regulated-Power-Supply/
    |
    |-- 05-Water-Level-Indicator-and-Alarm/
    |
    |-- .gitignore
    |
    |-- file_inventory.csv
    |
    |-- README1.md
    |
    |-- README.md

### Internal Project Organization

    Individual-PCB-Project/
    |
    |-- altium/
    |   Native schematic and PCB design files
    |
    |-- manufacturing/
    |   Available PCB manufacturing outputs
    |
    |-- verification/
    |   Saved design rule check reports
    |
    |-- docs/
    |   Supporting technical documentation
    |
    |-- archive/
        Historical design files and backups

Not every project contains every listed subdirectory or manufacturing output.

## How to Reproduce

The PCB projects can be opened, reviewed and modified using Altium Designer. The repository provides the available native project files and supporting documentation required to study the designs.

| Step | Tool | Description |
|---|---|---|
| 1 | Git or GitHub | Download the project repository |
| 2 | Altium Designer | Open the selected PCB project |
| 3 | Schematic Editor | Review components and electrical connections |
| 4 | Project Validation | Identify schematic and connectivity issues |
| 5 | PCB Editor | Inspect board layout and component placement |
| 6 | Routing Tools | Review or modify copper track connections |
| 7 | DRC | Perform a fresh design rule check |
| 8 | Output Generation | Generate updated manufacturing documentation |

### Step 1 – Clone the Repository

    git clone https://github.com/Sumitk7800/PCB-Design-Portfolio.git

### Step 2 – Open the Project Directory

    cd PCB-Design-Portfolio

### Step 3 – Open Altium Designer

Launch Altium Designer and select File > Open Project.

Navigate to the required project directory and open the corresponding .PrjPcb file.

### Step 4 – Review the Schematic

Open the .SchDoc file and inspect component values, pin connections, power connections and assigned footprints.

Validate the project and resolve any electrical connectivity or library-related issues.

### Step 5 – Review the PCB Layout

Open the .PcbDoc file and inspect the component placement, copper tracks, board outline, pad connections and configured design constraints.

### Step 6 – Perform Design Rule Checking

Open the Design Rule Check tool from the PCB editor and execute a fresh verification of the design.

Review and resolve all relevant violations before proceeding.

### Step 7 – Generate Manufacturing Files

After completing schematic validation, PCB verification and electrical review, generate the required manufacturing outputs.

These may include Gerber files, NC drill files, bills of materials and assembly documentation, depending on the project requirements.

## Applications

The projects included in this portfolio demonstrate electronic circuit design concepts relevant to several engineering applications.

- Regulated DC power supply systems
- Analog electronic circuits
- Timing and pulse generation
- Operational amplifier power supplies
- Instrumentation systems
- Water level monitoring
- Sensor-based automation
- Electronic hardware prototyping
- Embedded system hardware development
- Industrial monitoring circuits

## Skills Demonstrated by the Project

This portfolio demonstrates practical knowledge of electronic circuit design, PCB development and hardware engineering using a professional EDA environment.

### PCB Design and Layout

- Altium Designer
- Schematic capture
- PCB layout design
- Component placement
- Footprint assignment
- Copper track routing
- PCB design constraints
- Board organization

### Analog and Power Electronics

- Linear voltage regulation
- Positive and negative power supplies
- 555 timer circuits
- RC timing networks
- Sensor-based electronic circuits
- Electronic component selection
- Power supply circuit development

### Hardware Verification

- Design Rule Checking (DRC)
- Electrical connectivity analysis
- Schematic review
- PCB layout inspection
- Design violation identification
- Manufacturing file review

### Manufacturing and Documentation

- Bill of Materials
- Gerber file concepts
- PCB manufacturing documentation
- Technical design documentation
- Project file organization
- Hardware design reproducibility

### Engineering and Development

- Hardware design methodology
- Circuit analysis
- Engineering problem-solving
- Electronic product development
- Git and GitHub version control
- Technical documentation

## Future Improvements

- Resolve the recorded DRC violations in the L7812 power supply.
- Complete and validate the preliminary 12V supply design.
- Perform fresh electrical and PCB design checks for all projects.
- Improve power distribution and grounding where required.
- Evaluate regulator thermal performance.
- Generate complete manufacturing outputs for each finalized design.
- Fabricate and assemble selected PCB designs.
- Perform hardware testing and record measured results.

## Acknowledgement

I would like to acknowledge the Department of Electronics and Communication Engineering, IIITDM Kurnool, for providing the academic environment and learning resources that supported the development of my knowledge in electronic circuit design and PCB engineering.

These projects represent my practical learning journey in schematic development, analog electronics, power supply design, PCB layout and hardware design methodologies using Altium Designer.

## Author

**Sumit Kumar**

B.Tech – Electronics and Communication Engineering

Indian Institute of Information Technology, Design and Manufacturing (IIITDM) Kurnool.

Technical Interests: VLSI, PCB Design, Hardware Engineering, RTL Design, ASIC Design and Embedded Systems.

[GitHub Profile](https://github.com/Sumitk7800)

## License

No open-source license is currently declared for this repository.

The design files and documentation remain subject to their respective ownership and usage rights. Third-party component libraries, software and technical resources are governed by their applicable licenses.

Altium Designer is proprietary software and is not distributed as part of this repository.
