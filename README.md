# Gate-Level Verification and Fault Isolation of 50-Qubit Toffoli V-Chain Grover Circuits via Cycle-Severed Tensor Networks

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Scintillating2107/cycle-severed-grover-tn/blob/main/cycle_severed_tn_benchmarks.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

This repository contains the reproducible verification benchmarks, contraction ablations, and noisy Liouville-space simulation scripts accompanying the paper:

> **Gate-Level Verification and Fault Isolation of 50-Qubit Toffoli V-Chain Grover Circuits via Cycle-Severed Tensor Networks**  
> Srishti Singh, Prakhar Mishra, and B. D. K. Patro  
> *Department of Computer Science Engineering, Rajkiya Engineering College Kannauj (RECK)*

## Overview

Pre-deployment verification of wide quantum search circuits must inspect explicitly decomposed Toffoli V-chains and Clifford+$T$ gate sequences where ancilla routing and uncomputation defects occur. This framework applies **Ancilla Cycle-Severing**, target-bitstring slicing (`output_inds=()`), fixed-point ADCRS algebraic reduction, and Cotengra hyper-optimization to verify 50-qubit Grover circuits at $1.00\text{ KiB}$ peak intermediate RAM ($W = 6.00$), achieve a $1.12 \times 10^{10}\times$ FLOP reduction on $3$-clause oracles, and isolate four hardware/compiler defect classes in under $6.2\text{ s}$.

## Quick Start

### Option 1: Google Colab (Recommended)
Click the **Open in Colab** badge above and select **Runtime -> Run all**.

### Option 2: Local Installation
```bash
git clone https://github.com/Scintillating2107/cycle-severed-grover-tn.git
cd cycle-severed-grover-tn
pip install -r requirements.txt
jupyter notebook cycle_severed_tn_benchmarks.ipynb
```

## Software & Hardware Environment
Benchmarks in the manuscript were executed on Google Colaboratory (Linux 6.6.159, 2-thread Intel Xeon x86_64 CPU, 12.67 GiB RAM, NVIDIA Tesla T4 16 GiB VRAM) with:
- Python 3.13.16
- Qiskit 2.6.2 (and Qiskit Aer MPS)
- Quimb 1.16.0
- Cotengra 0.8.4
- Autoray 0.11.0
- NumPy 2.4.6
- MQT DDSIM

## Repository Contents
- `cycle_severed_tn_benchmarks.ipynb`: Executable Jupyter/Colab notebook covering deep Cycle-Severed TN scaling ($n=50, m=25, k \in \{6, 7, 8\}$) with Cotengra `HyperOptimizer` and exact ideal-reset vs. unreset noisy Liouville-space comparison.
- `requirements.txt`: Python dependencies.
- `CITATION.cff`: Machine-readable citation metadata.
- `LICENSE`: MIT License.

## Citation
If you use this code or framework in your research, please cite our paper using the metadata in `CITATION.cff`.
