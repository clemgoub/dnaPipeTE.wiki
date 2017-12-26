# For the impatient

Move into dnaPipeTE folder and type:

```
cd ~yourdirectory/dnaPipeTE
python3 ./dnaPipeTE.py -input ~/path/to/your/input.fastq[.gz] -output ~/path/to/the/output_folder -cpu N -genome_size N -genome_coverage N -sample_number N [...]
```
 >**/!\ VERY IMPORTANT:** run dnaPipeTE from its installation folder, otherwise the dependant scripts won't run. This advice is important especially if you run it into a computing cluster/server, ask first your job to move to the install folder before executing the  python command /!\

# Step by step dnaPipeTE analysis

## Input files

* The input file must be a **single-end FASTQ or FASTQ.GZ** file of NGS reads. dnaPipeTE do not handle paired-end (we found chimerism issues in PE assembly of TEs).

* Typically, **your input file is your cleaned sequencing output**. dnaPipeTE will sample it (so you can use deep-sequencing data as input) to produce "low coverage" samples for the run (see the dedicated section for  a strategy to choose the adequate sample size). We suggest to use [UrQt](https://lbbe.univ-lyon1.fr/-UrQt-.html) (that is good optimizing both quality and read size), but any other QC trimming tool will provide satisfactory results.

>Using .fasta file as input works, however, since dnaPipeTE expects .fastq (4 lines per sequence), only half of the file will be considered (2 lines / 4 wont be read in the sampling step).

* dnaPipeTE works great with **read size >= 100bp to 350bp.** We havent tested it with long reads such as PacBio or Oxford Nanopore (MinION). Indeed, the philosophy behind it is to use abundant short reads as small samples of the genome. Also, it has been designed to be used with reads of homogeneous sizes (classic QC trimming does not affect the results). You can simulate Illumina-like short read sequencing easily from your dataset, for example using [Art](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/index.cfm) 

* **IMPORTANT:** We recommend to **remove from your reads mitochondrial and other non-nucleic DNA**, such as known symbionts or guts' bacterias. For instance, we found that if mitochondrial reads were left in the samples, RepeatMasker will annotate the corresponding conting to "Gypsy-12_DVir-I LTR/Gypsy" with however a weak score. The mitochondria usually appears as one of the most repeated contig on the dnaPipeTE outputs, with sizes > 8-10kb

## Running dnaPipeTE

Once your your input files are ready

## Description of dnaPipeTE outputs

## Choice of an appropriate sample size