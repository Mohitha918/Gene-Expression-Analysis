# Gene Expression Analysis: Lung Cancer vs Normal Lung Tissue

## Project Overview
This project performs gene expression analysis to compare lung adenocarcinoma samples with normal lung tissue samples using Python and bioinformatics techniques.

The objective is to identify differentially expressed probes and explore changes in gene expression between cancer and normal samples.

## Dataset
- **Source:** NCBI Gene Expression Omnibus (GEO)
- **Dataset:** GSE10072
- **Platform:** GPL96 – Affymetrix Human Genome U133A Array
- **Cancer samples:** 58
- **Normal samples:** 49
- **Total samples:** 107

Dataset: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE10072

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels
- Jupyter Notebook

## Project Workflow

1. Dataset loading and preprocessing
2. Sample classification into cancer and normal groups
3. Missing-value and duplicate checks
4. Exploratory data analysis
5. Gene expression distribution visualization
6. Heatmap generation
7. Differential expression analysis using Welch's t-test
8. Multiple testing correction using Benjamini-Hochberg
9. Identification of upregulated and downregulated probes
10. Probe annotation using the GPL96 platform
11. Data visualization using bar charts and volcano plots

## Key Results

- Total probes analyzed: 22,283
- Statistically significant probes: 11,058
- Upregulated probes: 6,088
- Downregulated probes: 4,970

A significance threshold of adjusted p-value < 0.05 was used.

## Visualizations

The project includes:
- Sample distribution chart
- Gene expression distribution histogram
- Gene expression heatmap
- Upregulated vs downregulated probe comparison
- Volcano plot
- Top significant annotated probe visualization

## Project Structure

```text
Gene-Expression-Analysis/
├── data/
├── results/
├── gene_analysis.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository.
2. Create a Python virtual environment.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Download the GSE10072 dataset and GPL96 annotation file from NCBI GEO.
5. Place the downloaded files inside the `data` folder.
6. Open `gene_analysis.ipynb` in Jupyter Notebook or VS Code.
7. Run the notebook cells in order.

## Limitations

- The analysis is based on microarray probe-level data.
- Multiple probes may correspond to the same gene.
- Statistical significance does not necessarily indicate biological importance.
- Further validation and biological interpretation are required.

## Author

Bioinformatics Student | Python | Computational Biology
