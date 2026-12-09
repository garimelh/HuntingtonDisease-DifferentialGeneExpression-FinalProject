# Sex-Stratified Global Gene Expression Analysis in Treated Huntington's Disease Mice

This project focuses on sex-stratified differential gene expression analysis of RNA-seq from male and female mice with Huntington's disease treated with siRNA targeting full-length HTT transcripts. 
## Data Source and Dataset Description 

The hippocampal bulk RNA-seq data used for this project were obtained from Gene Expression Omnibus (GEO) from a study conducted by Papadopoulou and colleagues (2026). The study's paper can be found here: https://www.science.org/doi/10.1126/scitranslmed.adw2495?referrer=https%3A%2F%2Fwww.google.com%2F. 

The study included both hippocampal and striatal RNA-seq data deposited under the GEO superseries accession number GSE284504, which can be accessed here: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE284504. 

The hippocampal RNA-seq dataset specifically used in this project was deposited under the subseries accession number GSE284500, which can be accessed here: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE284500.

## Contents of the Repository 

The repository contains the following files:
1. HD_RNAseq_FinalProject.ipynb: This is the Jupyter notebook with the R code used for sample selection and sex stratification, differential gene expression analysis, and visualization of results for male and female samples.
2. GSE284500_hdgse425_gene_counts_revised.txt: This is the hippocampal RNA-seq gene count matrix from GEO.
3. metadata.csv: This is the metadata used for this project which was first obtained from GEO and cleaned to retain the sample information and experimental details relevant to the 14 samples analyzed in this project.  
4. README.md: This contains a description of the project, dataset, repository contents and organization, instructions for running the code, and script outputs.

In terms of organization, the Jupyter notebook, metadata, gene count matrix, and README file are all located in the main repository folder (HuntingtonDisease-DifferentialGeneExpression-FinalProject).
   
## Usage 

The project entailed writing and executing the code which was done using R in a Jupyter notebook in CoCalc. The DESeq2 and tidyverse packages are required to run the code.

The steps below can be taken to run the code and reproduce the results in CoCalc:
1. First, to clone this project's GitHub repository into CoCalc, run the commands below within the CoCalc terminal: 
```
cd ~
git clone https://github.com/garimelh/HuntingtonDisease-DifferentialGeneExpression-FinalProject.git
```
2. Once the repository has been cloned, open the HuntingtonDisease-DifferentialGeneExpression-FinalProject folder in CoCalc

3. Then, open the HD_RNAseq_FinalProject.ipynb notebook within this folder using the R kernel

4. Now, can run the code by clicking the Run tab and then Run all option 

The metadata and gene count matrix are already included in the GitHub repository, so all three files (the Jupyter notebook containing the code, metadata, and gene count matrix) will be downloaded together when the repository is cloned.


## Script Outputs
The code outputs the results of the differential gene expression analysis for male and female samples, including the number of upregulated and downregulated genes with an adjusted p-value < 0.05.

The code also generates two volcano plots showing log2 fold change and -log10(adjusted p-value) for genes in male and female samples. These plots are generated in the last section (Visualization of Results) of the Jupyter notebook and are the display item of merit presented in Figure 1 of the final project write-up.




Harisha Garimella, BIOM5350

