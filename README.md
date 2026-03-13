# Excel Automation - Python

This Python project automates the processing of Excel workbooks using `openpyxl`. It demonstrates how to manipulate Excel data and create visualizations programmatically.

## Features

- Reads an Excel file (`.xlsx`) and processes data in `Sheet1`.
- Applies a 10% discount to values in column C and writes the corrected values to column D.
- Generates a bar chart for the corrected values and inserts it into the worksheet.
- Saves the updated workbook with the chart.

## Requirements

- Python 3.x
- [openpyxl](https://pypi.org/project/openpyxl/)

Install `openpyxl` if not already installed:

```bash
pip install openpyxl
