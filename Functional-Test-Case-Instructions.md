## 1. Complete steps one through four of the Workflow for NCBI Hackathon ~ Structural Variant Comparison at:

https://github.com/NCBI-Hackathons/Structural_Variant_Comparison/wiki/Workflow-for-NCBI-Hackathon-~-Structural-Variant-Comparison:--Install-on-your-local-machine-and-Test

## 2. Copy the sample input and output files tarball for the functional test case into the $\{HOME\} directory:

cp -p ./Structural_Variant_Comparison/functional_test_case_make_gvf_and_bedgraph_nstd45.tar.gz .

## 3. Decompress the tar.gz file:

tar -zcvf functional_test_case_make_gvf_and_bedgraph_nstd45.tar.gz functional_test_case_make_gvf_and_bedgraph

## 4. Create a directory for the test output:

mkdir functional_test_case_ouput_directory 

## 5. Run the functional test case, a simplified version of step seven of the above workflow, as follows:

python ./Structural_Variant_Comparison/py/make_gvf_and_bedgraph.py -r ./Structural_Variant_Comparison/ref/GRCh38_chrom_size.txt -v functional_test_case_make_gvf_and_bedgraph/functional_test_case_sample_input -o functional_test_case_ouput_directory &> functional_test_case_ouput_directory/log_make_gvf_and_bedgraph_functional_test_case

## 6.  Compare test generated files with sample files 
Compare files generated in ./functional_test_case_ouput_directory with
files of the same name in ./functional_test_case_make_gvf_and_bedgraph.  
If no difference is found, the test is a success.  If differences are found, 
please check the log file in the functional_test_case_ouput_directory for 
possible clues.

## 7.  Next steps
If the test was a success please consider performing steps five through 
seven of the workflow.  After this is accomplished you may then wish to continue 
with steps 10 through 14 of the workflow. 