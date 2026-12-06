# Separate reusable APB UVM adapter

The reusable environment lives in
[AMBA-Protocol-Verification at source 8b9e32171408eaa71fc8e5008128c8b0a8ee6709](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/8b9e32171408eaa71fc8e5008128c8b0a8ee6709/docs/ADVANCED_APB.md).
Adapter 1 pins this repository's unchanged RTL to
`7fd99b382e13faa7a839610b63063a72748f4bf3`. It expects four aligned words
at 0, 4, 8 and 12, error responses for invalid addresses, no invalid-write
side effects, and asynchronous reset clearing memory.

The new UVM environment uses independent public-pin checking, deterministic
sequences and concurrent assertions. A separate synthetic responder exercises
wait states; this zero-wait DUT is not claimed to implement them. Its
requirements-based covergroup mode remains licence-blocked until it can run
and export a report. Procedural requirement counters are not functional coverage.

After checking out the immutable AMBA source linked above, run from its root:

```powershell
python scripts/run_apb_uvm.py --sim-bin C:\MXR\Quartus\25.1\questa_fse\win64 --uvm-lib C:\MXR\Quartus\25.1\questa_fse\uvm-1.2 --uvm-include C:\MXR\Quartus\25.1\questa_fse\verilog_src\uvm-1.2\src --adapters 1 --output C:\short\apb-modports-uvm-new
if ($LASTEXITCODE -ne 0) { throw 'APB UVM or assertion qualification failed or was blocked' }
```

Python, Git, Questa 2025.2 and its matching installed UVM 1.2 library are needed.
Use a fresh output directory and one simulator session at a time on the tested
node-locked licence. This documentation does not change RTL, existing benches,
licences, attribution or historical results. It does not claim full APB
compliance, coverage closure, synthesis, timing or hardware validation.

## Accepted merged-source evidence

The complete accepted shared run is **9/9**, actual wrapper exit **0**, at AMBA `8b9e32171408eaa71fc8e5008128c8b0a8ee6709`. [Its tested combined reproduction](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/d826c798bc7c1d07204a2db414128f6f0774d0fe/reports/advanced-apb-merged-2026-11-08/SUMMARY.md#tested-reproduction-command) runs both real adapters, the synthetic responder and six shared assertion controls. The selected-adapter command above is a narrower diagnostic, not the complete nine-substep release. Shared results are counted once across the two APB repositories.

A clean detached GitHub clone passed 560 accepted transfers and 848 independent comparisons for this adapter,
plus the shared five expected-negative assertion detections and one legal
assertion control. The combined three-adapter/nine-substep wrapper exited 0.
See the [immutable raw evidence and summary](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/d826c798bc7c1d07204a2db414128f6f0774d0fe/reports/advanced-apb-merged-2026-11-08/SUMMARY.md).
The earlier [separate capability/fault report](https://github.com/M-Roohan-Khan-28/AMBA-Protocol-Verification/blob/2a337d28e718f274d44b0eb7cad80efd745a1331/reports/advanced-apb-2026-11-08/SUMMARY.md) retains a deliberate read-data fault with an independent scoreboard fatal and wrapper exit 1; that fault campaign was not rerun by the merged-source closeout. Functional coverage export remains NOT RUN; no percentage is claimed.
