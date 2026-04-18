Project: Calibration and Pricing of Athena Autocalls (Heston Model)
Course: Intro to the Math of Finance (Fall 2025)
Team: Ethan Chemla, Ha Pham, Jesse Jacob Price, Ningyuan Tang, Raphael Demare, Vijeet Prasad
Date: December 19, 2025


INCLUDED FILES:
1. main.ipynb
   - The primary project notebook. It includes data loading, calibration, and visualization of results.
   - Open this file to run the project.


2. heston_pricer.py
   - Python module containing the Heston model class definitions and the Monte Carlo pricing engine and Greeks/sensitivities. 
   - This file is imported by main.ipynb. Do not run it directly.


3. calibration_data_December_03_2025.xlsx
   - Cleaned SPX option chain data required for the calibration step.


4. Term Sheet.pdf
   - Reference document for the product structure. Project parameters were adapted from it.


HOW TO RUN:
1. Ensure all four files (`main.ipynb`, `heston_pricer.py`, the .xlsx data, and the .pdf) are in the SAME folder.
2. Open `main.ipynb` in Google Colab (recommended), Jupyter Lab, or Jupyter Notebook.
   *Note: If using Colab, you must upload both the .xlsx file AND heston_pricer.py to the session storage.*
3. Run all cells in `main.ipynb`.
   - The notebook will automatically import the logic from `heston_pricer.py`.
   - If you need to install any module, run command like "! pip install yfinance" at the beginning of the notebook.

REQUIREMENTS:
This project requires a Python 3.x environment with the following libraries installed:
   - numpy
   - pandas
   - scipy
   - matplotlib
   - yfinance
   - numba (Essential for Monte Carlo simulation speed)
   - openpyxl (Required to read the .xlsx calibration data)

   Standard library modules used: datetime, copy, os, sys, contextlib.