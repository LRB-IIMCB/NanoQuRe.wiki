Welcome to the NanoQuRe wiki!

# NanoQuRe — Nanopore Sequencing Quality Control in R


NanoQuRe is an R package for quality control of Oxford Nanopore sequencing data. It generates interactive HTML reports directly from sequencing_summary.txt files produced by Dorado, making quality assessment faster and more intuitive.


## Key Features

* Accepts one or multiple sequencing_summary.txt files as input
* Generates interactive plots and summary tables
* Computes key QC metrics: N50, pass rate, mean Q-score, translocation speed
* Designed for Nanopore sequencing data (Dorado basecaller)
* Simple, single-function report generation

##Quick navigation table

| Page | Description |
|---|---|
| [Installation](Installation) | How to install NanoQuRe |
| [Getting Started](Getting-Started) | Minimal working example |
| [Functions](Functions) | Reference for all exported functions |
| [Input Format](Input-Format) | Expected sequencing summary columns |