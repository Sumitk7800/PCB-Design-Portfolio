# PCB Design Portfolio

A collection of five Altium Designer academic project sets covering schematic capture, PCB layout and manufacturing documentation.

## Projects
1. [555 Timer-Based Monostable Multivibrator](01-555-Timer-Monostable-Multivibrator/README.md) — Original schematic and PCB project for a 555 timer monostable circuit. No standalone manufacturing exports or DRC report were identified.
2. [L7812-Based 12V Regulated Power Supply](02-L7812-12V-Regulated-Power-Supply/README.md) — Schematic contains L7812, DC jack and terminal block. Original folder was single_pcb. Saved DRC reports 14 violations; resolve before fabrication.
3. [12V Regulated Power Supply – Preliminary Design](03-12V-Regulated-Supply-Preliminary/README.md) — Separate project from the original 12V regulated supply folder. Schematic is only 7168 bytes; completeness and circuit function are unverified. No manufacturing exports or DRC report identified.
4. [Dual-Rail ±12V Regulated Power Supply](04-Dual-Rail-12V-Regulated-Power-Supply/README.md) — Schematic component records include L7812CV and LM7912CT, indicating positive and negative 12 V regulation. Saved DRC reports zero violations. Includes original manufacturing PDF and the additional examination PDF from Ardino Nano.
5. [Water Level Indicator and Alarm System](05-Water-Level-Indicator-and-Alarm/README.md) — Original water-level schematic, PCB, BOM and manufacturing exports. Saved DRC reports zero violations. Alternate PCB preserved separately.

## Repository organization
Native design files are in `altium/`, manufacturing exports in `manufacturing/`, saved checks in `verification/`, PDFs in `docs/`, and historical backups in `archive/`. Not every project has every output.

## Status
Original files preserved byte-for-byte; identical duplicates within each project consolidated. Nested Git metadata excluded. No Altium compilation, fresh DRC or fabrication performed. Review original PDFs and native files for personal information and third-party content before public upload. See `file_inventory.csv` for traceability.
