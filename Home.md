## Welcome to the Structural_Variant_Comparison wiki!

## Computing and Annotating dbVar Structural Variant Clusters (SVCs) on a Reference Genome for Data Analysis and Variant Comparison
NCBI Hackathon 01.04.2016 - 01.06.2016
 
## Overview
Th NCBI dbVar Entrez database stores millions of "submitted structural variants" (ssv) by study.  In the past users had to download all studies, which can be in the hundreds of files (depending on the organism), in order to compare which region or variant in dbVar is similar or different with their variant data. In addition there are different variant types,  from different platforms, and from different samples, and the submitted variants can be reported as precise or fuzzy locations which can complicate the comparisons. The goal of this project is to create a set of reference genomic regions (RGR) across the GRCh38 assembly where the RGR is defined as:
A single variant in a genomic region:  the RGR is defined by the start and end of the single variant and RGR count = 1
Multiple variants in the genomic region with shared (overlapping) positions:  The RGR boundaries are defined by the start and stop of the non-overlapping and overlapping regions and the RGR count = number of overlaps.
 
The benefits of having a defined set of RGR are:
* Having a defined genomic region with coordinates and range can improve data exchange, data mining, computation,  and reporting
* Improve searching and matching of genomic coordinates across studies
* Improve aggregation of annotations such as disease and phenotype, frequency, and genomic features that co-locate with a RGR.
* Simplify display in sequence viewer as an aggregated histogram or density track from all studies.  Currently dbVar displays each study as a track which can be slow to render and difficult to display on small screens.

## Goals:

## Create a set of Reference Genomic Regions (RGR) across the Reference Genome (RG), based on structural variants in the NCBI dbVar database on the GRCh38 assembly.  

**An RGR is:**

* A single variant in a genomic region: the RGR is defined by the start and end of the single variant and RGR observed count = 1
* Multiple variants in the genomic region with shared (overlapping) positions:  The RGR boundaries are defined by the start and stop of the non-overlapping and overlapping structural variant calls in dbVar, and the RGR observed count = number of overlaps.  (Thus, RGRs do not overlap with each other.)

## Annotate the RGR with RefSeq genes. 

Generate a GVF file of RG regions as defined above based on GRCh38.  Each region will have a unique ID (RG1, RG2, etc.).   The RG VCF file will  be used as the basis for generating aggregated data, filtering, generating sequence viewer tracks, and for comparison with user data.   

Generate a histogram track for sequence viewer to show the frequency of the regions across studies in genomic context.
Annotation RG regions with Gene, colocated dbSNP RS and ClinVar RSV, and other colocated features.
* A tool for filtering RG GVF by variant types, region size, region count, and other parameters.
* by Chromosome
* by Variant types
* other user defined splitting and filtering
* A tool for user to compare their data with RG GVF and report matching regions of overlap.

**Additional annotation sources:**

Annotations form other sources may of course be used as long as the source contains the specific start and stop coordinates for the reference genome in use.  Possible additional annotation sources to consider: colocated dbSNP RS, ClinVar RSV (Clinical Significance), and other colocated features.

## Generate a histogram track for sequence viewer to show the frequency of the regions across studies in genomic context.

**Reference:**
The dbVar home page is at:

http://www.ncbi.nlm.nih.gov/dbvar
