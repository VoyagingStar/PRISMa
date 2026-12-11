# PRISMa: Prediction- and Reconstruction-Integrated Spectral Matching for Single-cell Metabolite Annotation

## Overview

PRISMa is an integrated computational framework for single-cell metabolite annotation, designed to address the challenges of chimeric MS/MS spectra and limited experimental spectral library coverage. By integrating GNN-Mamba-based MS/MS spectrum prediction with DecoID-based sparse spectral reconstruction, PRISMa leverages both experimental and predicted spectral evidence to resolve complex MS/MS spectra and expand metabolite annotation coverage in single-cell metabolomics.

<p align="center">
  <img src="images/PRISMa1.svg" width="95%" alt="Graphical Abstract">
</p>

## PRISMa Framework

PRISMa establishes a dual-branch metabolite annotation workflow consisting of MS/MS data preprocessing, experimental-library-based annotation, prediction-based annotation, and metabolite-level evidence integration.

Both annotation branches independently employ DecoID-based sparse spectral reconstruction to evaluate candidate metabolites. The prediction branch further utilizes GNN-Mamba to generate MS/MS spectra from candidate molecular structures, extending the annotation space beyond existing experimental spectral libraries. The resulting annotations are integrated and categorized according to their spectral evidence.

<p align="center">
  <img src="images/PRISMa2.svg" width="100%" alt="PRISMa Framework">
</p>

## GNN-Mamba Architecture

GNN-Mamba is the core MS/MS spectrum prediction module of PRISMa. It integrates graph neural networks with graph-aware selective state space modeling to jointly capture local chemical environments and long-range molecular dependencies.

By combining local graph representations, global structural features, and experimental metadata, GNN-Mamba generates structure-informed MS/MS spectra with competitive prediction accuracy and computational efficiency, providing complementary spectral evidence for metabolite annotation.

<p align="center">
  <img src="images/GNN_Mamba.png" width="95%" alt="GNN-Mamba Architecture">
</p>


---

## Requirements

To run this project, ensure your system meets the following specifications:

* **Operating System:** Windows / Linux (highly recommended)
* **Python:** 3.8
* **PyTorch:** 1.12.1
* **CUDA:** 11.6

---

## Installation

The required environment can be easily set up using Conda. Please follow the steps below:

```bash
# 1. Clone the repository
git clone [https://github.com/yourusername/GNN-Mamba.git](https://github.com/yourusername/GNN-Mamba.git)
cd GNN-Mamba

# 2. Create the conda environment from the provided configuration file
conda env create -f environment.yml

# 3. Activate the environment
conda activate GNN-Mamba
