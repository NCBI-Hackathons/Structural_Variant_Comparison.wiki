## Workflow Caveats as of 02/26/16

This project workflow is undergoing testing and further development, in an environment other than the one it was initially implemented in, as of 02/26/16.

## 1.  Clone Structural_Variant_Comparison project from github to run on your local machine


## 2.  Create a virtualenv for Python. 


## 3.  Activate virtualenv


## 4.  Install Python packages from requirements.txt


## 5.  Create human dbVar dump


## 6.  Merge human dbVar dump files for all studies (default), or by study_id: merge_data.py


## 7.  Generate Structural Variant Clusters (SVC) GVF and BED files: make_gvf_and_bedgraph.py

The make_gvf_and_bedgraph.py script sometimes generates SVCs that although they have variants, have count=0.  This is not an expected result, and in one instance was found to be due to two SVCs that overlapped by a single base pair.  Looking to correct this. 

## 8.  Generate SVC summary statistics: Analytic.py


## 9.  Search and filter Reference Genome (RG) GVF: filter_rg_gvf.py


## 10. Create file of chr_accession and chr_num


## 11. Create Annotation GVF file from RefSeq gene: tab2gvf.pl


## 12. Annotate SVC GVF file with genes from RefSeq: gvf_annotation.py


## 13. Convert SVC GVF to sequence viewer wig file: gvfToWig


## 14. Load wig file into SViewer to show histogram of SVC against GRCh38 reference genome

