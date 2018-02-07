## Welcome to the FasParser wiki!

To achieve an objective of simplifying many common tasks in sequence manipulation for biologists, I provide a new software package named ‘FasParser’. It is designed with a user-friendly GUI and a batch processing mode, which allows users to handle multiple sequence files in a simple way. Presently (v2.0+; download the latest version [here](https://raw.githubusercontent.com/Sun-Yanbo/FasParser/master/FasParser2.3.0_setup.exe) or [Baidu link](https://pan.baidu.com/s/1bqd4ir9)), the main functions of FasParser involve:
1. batch performing alignment construction with **Muscle** (Edgar, 2004), **Mafft** (Katoh, et al., 2002), or **Prank** (Loytynoja and Goldman, 2005);
1. alignment trimming on poorly-aligned regions;
1. alignment format conversion between FASTA and either PHYLIP, PAML, or NEXUS;
1. sorting  & renaming sequences according to accession numbers or sequence length;
1. concatenating & merging sequences for a particular set of samples from multiple sequence files;
1. (back-)translation and ORF prediction;
1. extracting and filtering sequences according to ID, sequence length, or sequence similarity;
1. detecting positive selection with CodeML (Yang, 2007);
1. designing PCR primers with Primer3 (Rozen and Skaletsky, 2000), and
1. extracting consensus-aligned regions between different aligner results (for a same gene). 
Moreover, there has been designed a specialized Editor for FasParser (v2.0+) to easily viewing and editing sequences.

Below is the homepage view of FasParser2:
![Homepage of FasParser2](https://github.com/Sun-Yanbo/FasParser/blob/master/Figures/Homepage.jpg)