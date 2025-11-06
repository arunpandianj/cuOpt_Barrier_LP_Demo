# NVIDIA cuOpt Barrier Method Demo

This repository demonstrates how to solve **Linear Programming (LP)** problems using the **Barrier Solver** in **NVIDIA cuOpt v25.10**.  
It can be executed seamlessly on **any GPU system** or **Google Colab**.

---

## Overview

The **Barrier Method** in cuOpt is a **GPU-accelerated solver** designed for large-scale linear programming problems.  
Compared to traditional CPU-based solvers, this method provides:
- Faster convergence on large datasets  
- Efficient GPU utilization  
- High scalability and numerical stability  

This demo notebook offers a simple, reproducible example showing how to:
1. Set up the cuOpt environment  
2. Load a sample LP problem (in `.mps` format)  
3. Solve it using cuOpt’s Barrier solver  
4. Observe the solver’s output and performance  

---

## Requirements

To run this demo, you’ll need:
- Python 3.8 or later  
- NVIDIA GPU (or Google Colab GPU runtime)  
- Conda environment  

---

## Notebook Included

**File:** `cuOpt_Barrier_LP_Simplified.ipynb`  

This notebook includes:
- Step-by-step installation of cuOpt  
- Sample LP problem (`s100.mps.bz2`) download  
- Execution of the Barrier solver using the CLI  
- Example output of the optimization process  

---

## How to Run

### Option 1: Run on Google Colab
1. Open Colab: [https://colab.research.google.com](https://colab.research.google.com)
2. Upload the notebook `cuOpt_Barrier_LP_Demo.ipynb`
3. Change runtime to **GPU**
4. Run all cells

### Option 2: Run Locally (GPU System)
```bash
conda create -n cuopt python=3.10
conda activate cuopt
conda install -c rapidsai-nightly -c conda-forge -c nvidia cuopt-server=25.10.* cuopt-sh-client=25.10.*
python -m notebook
````

Then open and run the notebook.

---

## Performance Observation

I tested the solver on both:

* **Offline NVIDIA GPU system**
* **Google Colab GPU**

The GPU-accelerated Barrier method achieved **significantly faster optimization performance** compared to traditional CPU-based solvers.