# Methods 
In the initial phase, raw Nanopore and Illumina sequencing data for hyperproducer S. rimosus (HP126) were obtained. FastQC was utilized to conduct quality control on the short reads, providing an assessment of the sequencing reads' quality. The Illumina short reads then underwent trimming via Trimmomatic to eliminate adapter sequences and low-quality bases. Another quality control using FastQC was done to evaluate the effects of the trimming. 

The Nanopore reads were assembled using Flye, generating initial contigs. The trimmed Illumina reads were then mapped to the assembled contigs using BWA. This step 

# Results 
FastQC reports revealed high sequencing quality for the Illumina short reads before the trimming. After trimming, FastQC showed even higher quality, pointing to Trimmomatic successfully removed adapter sequences and low-quality bases from the Illumina reads. The Flye assembly resulted in initial contigs with an N50 of 550,792, covering approximately 93.81% of the genome. 

# Discussion:
The quality control step ensured the utilization of high-quality reads for assembly, reducing errors in downstream analyses. While Flye generated contigs suitable for further analysis, additional polishing is warranted to enhance accuracy. Trimmomatic's effectiveness in improving the quality of Illumina reads enhances the reliability of subsequent analyses.