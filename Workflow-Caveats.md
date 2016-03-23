## Workflow Caveats as of 03/22/16

This project workflow is undergoing testing and further development, in an environment other than the one it was initially implemented in.

## 1.  Clone Structural_Variant_Comparison project from github to run on your local machine


## 2.  Create a virtualenv for Python. 


## 3.  Activate virtualenv


## 4.  Install Python packages from requirements.txt


## 5.  Create human dbVar dump


## 6.  Merge human dbVar dump files for all studies (default), or by study_id: merge_data.py


## 7.  Generate Structural Variant Clusters (SVC) GVF and BED files: make_gvf_and_bedgraph.py

### A. SVC has count=0 but includes ssvs. 
The make_gvf_and_bedgraph.py script sometimes generates SVCs that although they have variants, have count=0.  This is not an expected result, and in one instance was found to be due to two SVCs that overlapped by a single base pair.  

### B. Data dependent start stop issue

Found data for nstd45 that make_gvf_and_bedfile.py does not handle correctly:

Note that the data contain two nssvs with the same accession due to First/Second Pass.  Also note that the Second Pass is wholly contained within the location of the first pass.

> nssv1184531     copy number loss        14                      105583663 106881350                       First Pass

> nssv1184531     copy number loss        14                      105605043 106766076                       Second Pass


Found that renaming the ssv accession for the second pass record (by appending "b") partially fixes the problem.  The start and stops seem close to correct in the SVCs -- the first start and stop, and the second start (in bold without italics) should be one less, and that the other coordinates (bold italics) are correct:

> chr14   dbVar   copy_number_loss        **105583664       105605043**  .  .  .     ID=21;count=1;SSV=set(['nssv1184531'])

> chr14   dbVar   copy_number_loss        **105605044**       **_106766076_** .  .  .       ID=22;count=2;SSV=set(['nssv1184531', 'nssv1184531b'])    

> chr14   dbVar   copy_number_loss        _**106766077       106881350**_   . . .     ID=23;count=1;SSV=set(['nssv1184531'])

### C. DtypeWarning
E.g. for estd21:
`sys:1: DtypeWarning: Columns (2) have mixed types. Specify dtype option on import or set low_memory=False.`

### D. Placements on NT_ accessions

> The gvf and wig files only do not include placements on NT_ accessions

## 8.  Generate SVC summary statistics: Analytic.py


## 9.  Search and filter Reference Genome (RG) GVF: filter_rg_gvf.py


## 10. Create file of chr_accession and chr_num


## 11. Create Annotation GVF file from RefSeq gene: tab2gvf.pl


## 12. Annotate SVC GVF file with genes from RefSeq: gvf_annotation.py


## 13. Convert SVC GVF to sequence viewer wig file: gvfToWig


## 14. Load wig file into SViewer to show histogram of SVC against GRCh38 reference genome

