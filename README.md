# FOSSEE Osdag Screening Task – 2026

This repository contains the screening task submission for the
FOSSEE Osdag Semester Long Internship – 2026.

## Objective
The objective of this task is to visualize shear force and bending moment
results obtained from a structural analysis model using Python and Xarray.

## Tasks Performed
- Generated 2D Shear Force Diagram (SFD) and Bending Moment Diagram (BMD)
  for the central longitudinal girder.
- Generated 3D SFD and BMD visualizations for all bridge girders,
  similar to MIDAS post-processing views.

## Tools & Technologies
- Python
- Xarray
- Matplotlib (PyPlot)
- NetCDF (.nc)

## Repository Structure
- `notebook/` – Jupyter Notebook implementation
- `data/` – NetCDF dataset
- `report/` – PDF report explaining methodology and results
- `video/` – Silent demo video of the task execution

## How to Run
1. Install dependencies:
   ```bash
   pip install xarray matplotlib netcdf4
