# Preamplifier Dynamic-Latch Comparator

A Cadence Virtuoso mixed-signal project for a preamplifier followed by a dynamic-latch comparator and output buffers, implemented for a TSMC 65 nm CMOS flow. The report also documents an inverter, schematic/layout work, LVS, and transient characterization.

## Contents

- `cadence/libraries/Comparator/` — original OA library containing the comparator cells and related shared cells.
- `cadence/libraries/Comparator-Support/` — additional comparator and supporting cells from the original workspace.
- `cadence/source-variants/Comparator/` — original `OP_amp` and `op_amp` case variants kept separately because Windows cannot store both alongside `OP_AMP` in one library directory.
- `cadence/cds.lib` — local library map; launch Virtuoso from the `cadence` directory and pass this file as the library definition.
- `docs/report/Comp.pdf` and `Comp.tex` — compiled report and LaTeX source, with the original figure files alongside them.

The comparator library was a combined coursework library that also contained cells for other coursework designs. The active copy uses the newest archived version of each repeated file. Three op-amp cell names differed only by case, which Windows cannot store together: `OP_AMP` remains active, while `OP_amp` and `op_amp` are preserved under `cadence/source-variants/Comparator/`. The folder names are descriptive; Cadence library identifiers in `cds.lib` are retained so the native OA references remain intact. The original ZIP remains unchanged.

## Opening and requirements

Set `TSMCN65_LIB` to your local tsmcN65 library directory. Check the installation paths in `cadence/cds.lib` and the model paths in the saved ADE states before simulation.

Use Cadence Virtuoso with the matching TSMC 65 nm PDK and the Cadence/Assura environment used to create the database. From the `cadence/` folder, start Virtuoso with `cds.lib` (for example, `virtuoso -cdslib cds.lib`). Confirm the `tsmcN65`, `basic`, `analogLib`, and Assura definitions point to valid installations on your machine. The PDK and Cadence software are not bundled.

The report's simulation and LVS statements are retained as submitted and were not independently rerun during organization.