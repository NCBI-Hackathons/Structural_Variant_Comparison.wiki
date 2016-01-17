## Welcome to the Structural_Variant_Comparison wiki!

## Create a set of Reference Genomic Regions (RGR) across the Reference Genome (RG), based on structural variants in the NCBI dbVar database on the GRCh38 assembly.  

**An RGR is defined as:**

* A single variant in a genomic region: the RGR is defined by the start and end of the single variant and RGR observed count = 1
* Multiple variants in the genomic region with shared (overlapping) positions:  The RGR boundaries are defined by the start and stop of the non-overlapping and overlapping structural variant calls in dbVar, and the RGR observed count = number of overlaps.  (Thus, RGRs do not overlap with each other.)

## Annotate the RGR with RefSeq genes. 

Annotations form other sources may of course be used as long as the source contains specific start and stop coordinates for the reference genome in use.  Possible alternate annotation sources to consider: colocated dbSNP RS, ClinVar RSV (Clinical Significance), and other colocated features.
