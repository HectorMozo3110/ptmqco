# PTMQCO - Hardware-Informed Photonic Causal-Superposition Notebook

This repository contains the numerical notebook used to reproduce the
hardware-informed simulations presented in the paper:

**Pre-Temporal Model of Quantum Causal Order (PTMQCO)**

The notebook implements the photonic causal-superposition model described in
the manuscript and generates all numerical results used for analysis:
causal-indefiniteness curves, process-matrix visualizations, coherence-decay
plots, and other simulation figures.

This repository is intended as a minimal reproducibility companion to the
paper. It is not a full simulation framework.

## Repository Contents

```
notebooks/
    hardware_informed_photonic_switch.ipynb
figures/
requirements.txt
README.md
LICENSE
```

## Installation

Create an environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```
Install dependencies:

```bash
pip install -r requirements.txt
```

## Running the Notebook

Launch Jupyter:

```bash
jupyter lab
```

Open:

```
notebooks/ptmqco_hardware_switch.ipynb
```

Run all cells to reproduce the numerical results described in the paper.

## Requirements

```
numpy>=1.22
matplotlib>=3.7
qutip>=4.7
jupyterlab>=4.0
ipykernel>=6.0
```

## License

BSD 3-Clause License

