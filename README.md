# Tiny Decision Models on a RISC-V FPGA SoC

Reproducibility package for *Communication-Aware Streaming Inference for Tiny Decision Models on a RISC-V FPGA SoC* (LASCAS).

- [Download the complete reproducibility package](LASCAS_Tiny_Decision_Models_Repositorio.zip?raw=true) and extract it. Its README describes the RTL, firmware, frozen models, simulation results and power reports.
- [Board measurements](all_physical_runs.csv) records 8,055 accepted executions across 18 configurations on the Nexys A7-100T.
- [Power and energy summary](resumen_potencia_energia.csv) compares five routed relay configurations for batches of 256 candidates. Power is a Vivado 2026.1 vectorless estimate for the full FPGA. Energy is estimated power times the measured CPU window at a nominal 50 MHz. Vivado reported medium confidence and warned about inferred reset activity (Power 33-332).

After extracting the package, run `python verify_results.py` to check the paired RTL and board cycle counts and reproduce the five latency and energy rows. The compact package contains the analysis inputs and results. Exact HLS builds, routed checkpoints and raw UART frames are kept in the separate experimental archive.
