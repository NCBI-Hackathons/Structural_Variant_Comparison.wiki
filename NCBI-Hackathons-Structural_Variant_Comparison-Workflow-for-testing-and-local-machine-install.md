# Workflow for testing dbVar NCBI Hackathon Code and for running code on a user's local machine:


## 1.  Clone project from github to your local machine so that you can run the code locally.

        cd ${HOME}
        git clone https://github.com/NCBI-Hackathons/Structural_Variant_Comparison


## 2.  Create a virtualenv for Python

        /opt/python-all/bin/virtualenv2.7env   $HOME/myenv      # creates a Python 2.7env virtualenv.


## 3.  Activate virtualenv:

        source ~/myenv/bin/activate             # note: to deactivate virtualenv just type: deactivate


## 4.  Install Python packages from requirement.txt in virtualenv

        pip install -r ~/Structural_Variant_Comparison/py/requirement.txt

## 5.  Create human dbVar dump.

    Download study variant_call tab.gz files from dbVar ftp site:

      ftp://ftp.ncbi.nlm.nih.gov/pub/dbVar/data/Homo_sapiens/by_study/

    to local directory ~/dbvar:

      ~/dbvar/Homo_sapiens/by_study/*/tab/*variant_call.*.germline.tab.gz

## 6.  Run merge_data.py on human dbVar dump files for all studies (default), or by study_id

        cd ~/Structural_Variant_Comparison_run_directory/
        python merge_data.py    # creates sub-directory merge_data with file for each study under ~/dbVar

## 7.  make_gvf_and_bedgraph.py    # Generate RGR GVF and BED

    <Where is make_gvf_and_bedgraph.py located, please?
     Please provide details of how this code is run.>

     It looks like the output directories for the gvf and bedgraph files are here:

        ubuntu@ip-172-16-241-39:~/output_gvf$                   # dbVar variant files by var_type to be
                                                                # annotated by gvf_annotation.py with RefSeq2
        ubuntu@ip-172-16-241-39:~/output_bedgraph$              # dbVar variant files, 1 per var_type


## 8.  Analytic.py: generate RGR summary statistics

     <Please provide details of how this code is run.>

## 9.  filter_var.py: search and filtering RG GVF

     <Please provide details of how this code is run.>

## 10. create file of chr_accession and chr_num

    copy paste chr accession data from following url into file: chr_accession_hash
    http://www.ncbi.nlm.nih.gov/projects/genome/assembly/grc/human/data/

    cat chr_accession_hash | awk '{ print $4, "\t", $1 }' > chr_accession_chr_num


## 11. convert RefSeq gene to GVF file: tab2gvf.pl

    wget ftp://ftp.ncbi.nih.gov/gene/DATA/gene2refseq.gz
    zgrep -P '^9606\t' gene2refseq.gz > ~/gene2refseq_9606_data
    zcat gene2refseq.gz  | head -3 > ~/gene2ref_header
    cat gene2ref_header gene2refseq_9606_data > gene2refseq_9606
    awk '$8 ~ /NC_00/ { print }' gene2refseq_9606 > gene2refseq_9606_NC_00      # filter out non NC_ and NC_01 (mt)
    sort -uk2,2 -n gene2refseq_9606_NC_00 > gene2refseq_9606_uniq_gene_id       # get unique genes
    cat gene2refseq_9606_uniq_gene_id  | tab2gvf.pl -i chr_accession_chr_num > ch_grch38_uniq_gene_id


## 12. Add external annotation to RGR GVF file with data from RefSeqGene.gvf
    regions with overlapping genes: gvf_annotation.py


    python gvf_annotation.py ch_grch38_uniq_gene_id.gvf duplication_dbVar.gvf 5 RefSeq_Gene_2.gvf

    # command line arguments fo gvf_annotation.py:
        1) gvf file with annotations
        2) file to be annotated ~ eg duplication_dbVar.gvf which contains dbVar variant_calls
           with variant_type of duplication
        3) max number of gene matches to use in annotation
        4) output file

## 13. convert RGR GVF to sequence viewer wig file:

     <It looks like this is probably accomplished with scripts
      in this directory:
        ubuntu@ip-172-16-241-39:~/Structural_Variant_Comparison/scripts$
      Please provide details on how these scripts should be run.>

## 14. load wig file into SViewer to show histogram of RGR against GRCh38 reference genome

      Will provide instructions

## 15. Any other steps that we should add? 
