# AI-Native Semiconductor Cognition Platform: Towards Autonomous RTL Verification and Waveform Intelligence

**Authors:** Sandeep Kumar Vangala (SmartSoC Solutions Pvt. Ltd., Bengaluru) ·
Karanam Uma Rani, Geethu K. S., M. Santosh Kumar (ECE, Malla Reddy (MR)
Deemed to be University)

Measured pipeline substrate for AI-assisted verification: PyVerilog semantic RTL parsing, module dependency graph, temporal waveform features with IsolationForest anomaly detection, and a BPE tokenizer trained on the Verilog corpus. No trained transformer/GNN is claimed.

Paper: `main.tex` / `main.pdf` (IEEE conference format, compiled).
Code and data: this repository (MIT; manuscript CC BY 4.0) — see `LICENSE`.

## Contents

- `main.tex` — manuscript source (build the PDF locally; PDFs are not published to GitHub)
- `experiments.py` — seeded, reproducible experiments (-> `results/`, `figs/`)
- `architecture.svg`, `figs/` — figures (incl. confusion/accuracy plots)
- `results/summary.json` — measured results behind every table

## Environment

```bash
sudo apt-get install -y iverilog     # external simulator (Ubuntu/Debian)
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Tested: Python 3.10, scikit-learn 1.7.2, cocotb 2.0.1, Icarus Verilog 11.

## Run

```bash
python3 experiments.py               # regenerates results/ and figs/
tectonic main.tex                    # or: pdflatex main.tex
```

## Results summary

- Semantic parse (8 RTL files): 8 modules, 58 signal declarations, 6 clocked always blocks
- Dependency graph: 8 nodes, 6 detected instantiation edges
- IsolationForest (normal-only training): AUC 0.854; detection@95th-pct threshold: deadlock 100%, clock 94%, reset 82%, handshake transients 4% (documented limitation)
- BPE tokenizer: 255-token vocab on 3.7 KB corpus, 0.244 tokens/byte, decode round-trip token-stable
- Windowed features (E5, negative result): AUC 0.775 vs aggregate 0.854; handshake transients remain ~6% — event-aligned features needed
- BPE sweep (E6): vocab saturates at 261 actual tokens (targets 500–2000 identical; corpus-size ceiling)

Related main repository (deterministic-core DFx agentic architecture):
https://github.com/kumarsvngl-byte/soc-dfx-agentic-ai
