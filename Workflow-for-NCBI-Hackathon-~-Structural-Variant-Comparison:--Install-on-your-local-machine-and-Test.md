**Please note:**  
The symbol "$" represents the command line prompt.  
The string "(myenv)$" is the virtualenv command line prompt.  
Testing has been in a Linux envrionment only, ie CentOS7, and ubuntu in AWS.  
Testing has used the virtualenv shown in step two, but has not used a global install of packages.  
Running this workflow will take on the order of 10 G or more of space.   Please ensure sufficient space ahead of time.  This may mean running in a directory other than your ${HOME}.        

## 1.  Clone Structural_Variant_Comparison project from github to run on your local machine

        $ cd ${HOME}
        $ git clone https://github.com/NCBI-Hackathons/Structural_Variant_Comparison

**Note:**  This project workflow is undergoing continued testing and development as of 04/13/16.

## 2.  Create a virtualenv for Python. 

If you're not familiar with `virtualenv`, please see http://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/.  

If you prefer to install the required Python packages "globally" on your system, please skip to step four. 

Create Python 2.7 virtualenv:

        $ virtualenv2.7 $HOME/myenv      


## 3.  Activate virtualenv.  (Note: to later deactivate virtualenv just run the command: deactivate)

        $ source ~/myenv/bin/activate
        (myenv)$     


## 4.  Install Python packages from requirements.txt

Please note that this step may take a fairly long time depending on how many packages are not already present on the local machine.  (If using the virtualenv, be sure to install from a window where the virtualenv has been activated.)

      (myenv)$ pip install -r ~/Structural_Variant_Comparison/py/requirements.txt

## 5.  Create human dbVar dump

Download study variant_call tsv.gz files from dbVar ftp site.  This command will create a sub-directory called dbvar which will contain the newly downloaded files:

      (myenv)$ cd ~/Structural_Variant_Comparison/
      (myenv)$ ./py/download_data.py

## 6.  Merge human dbVar dump files for all studies (default), or by study_id: merge_data.py

**Description:**

This script is for collecting and merging the variant data from dbVar. For each study, variant data remap (and submitted) on reference genome GRCh38 is collected and put in a TAB delimited file. Output consists of 10 columns: (1) variant accession id, (2) variant type, (3) chromosome number, (4) outer start, (5) start, (6) inner start, (7) inner stop, (8) stop, (9) outer stop and (10) remap alignment. This output is essential for the GVF generating tool.
Create sub-directory merge_data with file for each study under ./dbVar

        (myenv)$ ./py/merge_data.py    


## 7.  Generate Structural Variant Clusters (SVC) GVF and BED files: make_gvf_and_bedgraph.py

**Caveats:** [Please see caveats for this step here.](https://github.com/NCBI-Hackathons/Structural_Variant_Comparison/wiki/Workflow-Caveats)

        (myenv)$ ./py/make_gvf_and_bedgraph.py -r ./ref/GRCh38_chrom_size.txt -v merge_data/${INPUT_FILE} -o gvf_and_bedgraph_by_study/

**Description:**  This script is to calculate the variant call count for each SVC
based on variant types, and generate GVF and BedGraph files for visualization
purposes.

Dependencies: HTSeq, pandas

**Parameters**:

**--chromsize | -r:**
--chromsize GRCh38_chromosome_size_file

**--variantfile | -v:**
--variantfile variant_calls_files


**--outdir | -o:**
--outdir output_directory                      

The output directory will contain, eg: 
* 1) duplication_dbVar.gvf with dbVar variant_calls with variant_type of duplication.  Files of this type will be annotated by gvf_annotation.py with RefSeq2 in the annotation step below
* 2) dbVar variant files, 1 per var_type for visualization

**Command line example:**
python make_gvf_and_bedgraph.py  -r GRCh38.chrom.sizes -v ~/files_dir/variant_calls.txt -o ~/output_directory


## 8.  Generate SVC summary statistics: Analytic.py

analytics.py

Version: 1.0.0

**Dependencies (Python packages):** pandas, numba, matplotlib, jinja2, seaborn 

**Description:**  Generates some graphs and does some filtering based on whether the variant is seen in multiple studies or not as well as size.  These script can take > 30minutes to run.

**Parameters:** All parameters are defined in config_file

**Input:**

dbVar - Directory with output from merge_data.py

**Output:**

output_dir - Where the output is saved to be run for make_gvf_and_bedgraph.py

report_dir - Where to save the reports to.


**Parameters:**

**-max_size:**  The max feature size to be kept.

**-nstudies:**  A variant is filtered is not included unless it is seen in >= X studies.

**-studies_exclude:**  A comma separated string of studies to exclude.

**studies_include:**  A comma separated string of studies to only include.  Defaults to None.

**-type:**  A comma separated string of variant types to include.  Defaults to None.

**-chrom:** A comma separated string of variants on certain chromosomes to include.  Defaults to None.


**Command line example:**

python analytics.py config_file

## 9.  Search and filter Reference Genome (RG) GVF: filter_rg_gvf.py

**Description:** 
Filtering RG GVF by chromosomes, positions, variant types, region size and counts. Output is written in GVF format.
Version: 1.0.

**Parameters (all are optional):** 

**-count:**
a:b <OR> :b <OR> a:
Range of variant count within the search position. 
Defined by up to 2 integers a and b (0<=a<=b), with a “:” in between. 
Default is “:”

**-range:**
a:b <OR> :b <OR> a:
Range of searching position. 
Defined by up to 2 integers a and b (0<=a<=b), with a “:” in between. 
Default is “:”

**-size:**
a:b <OR> :b <OR> a:
Range of variant size (in base pair). 
Defined by up to 2 integers a and b (0<=a<=b), with a “:” in between. 
Default is “:”

**-chr:**
X Y 1 2 3 ...
Targeted chromosome(s). 
Default is all chromosomes

**-type:**
type1 type2 ...
Type of the variant you want to collect. 
Default is all variant types. 
Please see the list of all variant type below.

**-output:**
output_directory
Your output directory. 
Default is your current working directory

**-config:**
configuration_file
Switch to config-mode. This mode requires a CFG file that contains the parameters under section “filter”
You can set these parameters with or without a configuration file. 
If you use configuration file, please put all options under section “filter”.

**Output of this tool includes:**
filtered_data.gvf - the filtered regions

**List of all variant types that can be imported:**
* alu_insertion
* complex
* complex_substitution
* copy_number_gain
* copy_number_loss
* copy_number_variation
* deletion
* duplication
* indel
* insertion
* interchromosomal_translocation
* intrachromosomal_translocation
* inversion
* mobile_element_insertion
* novel_sequence_insertion
* sequence_alteration
* tandem_duplication

**Command line examples: [WITHOUT CONFIGURATION FILE]**

Collect all regions on chromosome 17 and 18:
  > filter_rg_gvf.py -chr 17 18

Collect all non-variant regions on chromosome X and Y:
  > filter_rg_gvf.py -chr X Y -count 0:0 

Collect all variants on chromosome X and Y within the first 2Mb:
  > filter_rg_gvf.py -chr X Y -range :2000000

Collect all translocations of exact 3.7kb on chromosome X and Y within a range of 2-7Mb and having variant count no less than 50:
  > filter_rg_gvf.py -range 2000000:7000000 -type interchromosomal_translocation intrachromosomal_translocation -count 50: -chr X Y -size 3700:3700

**Command line examples: [WITH CONFIGURATION FILE:]**

Collect all translocations of larger than 3kb on chromosome X and Y within a range of 2-7Mb and having variant count no less than 50. All outputs are put in folder “project”
  > filter_rg_gvf -config example.cfg

**Content of “example.cfg”:**
* [Line1]	[filter]
* [Line2]	range = 2000000:7000000
* [Line3]	chr = X Y
* [Line4] size = 3000:
* [Line5] count = 50:
* [Line6] type = interchromosomal_translocation intrachromosomal_translocation

## 10. Create file of chr_accession and chr_num

    copy paste chr accession data from following url into file: chr_accession_hash
    http://www.ncbi.nlm.nih.gov/projects/genome/assembly/grc/human/data/

    cat chr_accession_hash | awk '{ print $4, "\t", $1 }' > chr_accession_chr_num


## 11. Create Annotation GVF file from RefSeq gene: tab2gvf.pl

    wget ftp://ftp.ncbi.nih.gov/gene/DATA/gene2refseq.gz
    zgrep -P '^9606\t' gene2refseq.gz > ~/gene2refseq_9606_data
    zcat gene2refseq.gz  | head -3 > ~/gene2ref_header
    cat gene2ref_header gene2refseq_9606_data > gene2refseq_9606
    awk '$8 ~ /NC_00/ { print }' gene2refseq_9606 > gene2refseq_9606_NC_00      # filter out non NC_ and NC_01 (mt)
    sort -uk2,2 -n gene2refseq_9606_NC_00 > gene2refseq_9606_uniq_gene_id       # get unique genes
    cat gene2refseq_9606_uniq_gene_id  | tab2gvf.pl -i chr_accession_chr_num > ch_grch38_uniq_gene_id


## 12. Annotate SVC GVF file with genes from RefSeq: gvf_annotation.py

In this example the annotation is done with RefSeq genes.  Annotations form other sources may of course be used as long as they contain specific start and stop coordinates for the reference genome in use. Possible alternate annotation sources to consider: colocated dbSNP RS, ClinVar RSV (Clinical Significance), and other colocated features. 

    python gvf_annotation.py ch_grch38_uniq_gene_id.gvf duplication_dbVar.gvf 5 dbVar_duplications_and_RefSeq.gvf

    # command line arguments for gvf_annotation.py:
        1) gvf file with annotations
        2) file to be annotated ~ eg duplication_dbVar.gvf which contains dbVar variant_calls
           with variant_type of duplication
        3) max number of gene matches to use in annotation
        4) output file containing dbVar variants and overlapping RefSeq Genes  

## 13. Convert SVC GVF to sequence viewer wig file: gvfToWig

**Description:**

Convert gvf files produced by make_gvf_and_bedgraph.py to the wiggle format to be viewable as a histogram track on the sequence viewer to show the frequency of the regions across studies in genomic context.

**Source (GitHub):**
https://github.com/NCBI-Hackathons/Structural_Variant_Comparison/blob/master/scripts/gvfToWig

**Command line example:**

grep -v "^#" input.gvf | ./gvfToWig > output.wig

## 14. Load wig file into SViewer to show histogram of SVC against GRCh38 reference genome

      NCBI Sequence Viewer documentation is found at:
https://www.ncbi.nlm.nih.gov/tools/sviewer/