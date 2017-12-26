# For the impatient

Move into dnaPipeTE folder and type:

```
cd ~yourdirectory/dnaPipeTE
python3 ./dnaPipeTE.py -input input.fastq[.gz] -output output_folder -cpu N -genome_size N -genome_coverage N -sample_number N [...]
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

* Once your your input files are ready, you need to move to the main dnaPipeTE folder to run it. If you are running it on a server (for exemple via PBS), you need to first perform a `cd` command into the dnaPipeTE folder before running the main command. 

```
cd ~yourdirectory/dnaPipeTE
python3 ./dnaPipeTE.py -input input.fastq[.gz] -output output_folder -cpu N -genome_size N -genome_coverage N -sample_number N [...other arguments...]
```
dnaPipeTE will automatically create the output folder in the designed `output_folder` path

* dnaPipeTE arguments:

Below is the list of all the dnaPipeTE arguments. Right after this table, you will find some complementary tips and usage.

|Argument|Type|Description|
|---|---|---|
|-input | INPUT_FILE_PATH | input fastq or fastq.gz files (single end only). It will be sampled |
|-output | OUTPUT_FOLDER | complete path with name for the outputs |  
|-cpu | INTEGER | maximum number of cpu to use |
|-sample_number | INTEGER | number of trinity iterations |
|-genome_size | INTEGER | size of the genome [use it with -genome_coverage; if used, do not use -sample_size] Ex. 175000000 for 175Mb |
|-genome_coverage | FLOAT | coverage of the genome for each sample [use it with -genome_size; if used, do not use -sample_size] Ex: 0.1 for 0.1X coverage per sample |
|-sample_size | INTEGER | number of reads to sample [use without -genome_size and -genome_coverage] |
|-RM_lib | PATH_TO_FILE.fasta | path to custom repeat library for RepeatMasker. The format myst be a valid .fasta file with for each repeat the following name: >Repeat_name#CLASS/Subclass with CLASS in "DNA, LINE, LTR, SINE, MITE, Helitron, Simple Repeat, Satellite" (if not set, default is to use RepeatMasker database) |
|-species | STRING | RepeatMasker library to use. Must be a valid NCBI for species or clade ex: homo,drosophila, "ciona savignyi". By default "All" is used. Do not use with -RM_lib |
|-RM_t |FLOAT| Annotation threshold: minimal percentage of the query (dnaPipeTE contig) aligned on the repeat to keep the anotation from RepeatMasker. Ex: 0.2 for 20% of query in db |
|-keep_Trinity_output | | Keep Trinity output files at the end of the run. Default files are removed (large and numerous).|
|-Trin_glue | INTEGER | number of overlapping reads to join Inchworm (k-mer) contigs in Trinity (default 1) |
|-contig_length | INTEGER | minimum size of a repeat contig to be retained (default 200bp) |

   * `-genome_size`+`-genome_coverage` vs `-sample_size`:

The standard usage of dnaPipeTE is to provide a size for the different samples or reads that will be used, using the combination of `-genome_size` (in bp) and `-genome_coverage` (in X). A typical run is done with `-genome_coverage 0.25` to `0.5`, but see [this section]() for more details. We recommend to use genome size estimates (ideally from flow cytometry) if available instead of assembly size, since many recent transposable elements might have been collapsed and/or have generated breaks leading to inaccurate genome size. 

Many reports are compiled on the [Animal Genome Size Database](http://www.genomesize.com/search.php) updated by T. Ryan Gregory; flow cytometry reports are marked as "FCM". To convert the C value in bp, you can use this formula: Genome Size (bp) = C x 978,000,000 

If the genome size is unknown, you can use the alternate option `-sample_size` by directly controlling the number of reads per sample.

* `-cpu`:

We highly recommend you to run dnaPipeTE on multiple cpu. Most of the steps are parallelized including Trinity, RepeatMasker and blastn.

* RepeatMasker parameters:

  * `-species` If you don't specify any option, dnaPipeTE will run RepeatMasker on the complete Repbase release. To fasten the analysis, you can restrict RepeatMasker to search repeat for certain clades using `-species` option. Here are the restrictions according to the RepeatMasker help:
  
  ```
   -species <query species>
        Specify the species or clade of the input sequence. The species name
        must be a valid NCBI Taxonomy Database species name and be contained
        in the RepeatMasker repeat database. Some examples are:

          -species human
          -species mouse
          -species rattus
          -species "ciona savignyi"
          -species arabidopsis

        Other commonly used species:

        mammal, carnivore, rodentia, rat, cow, pig, cat, dog, chicken, fugu,
        danio, "ciona intestinalis" drosophila, anopheles, elegans,
        diatoaea, artiodactyl, arabidopsis, rice, wheat, and maize
  ```
  
  * `-RM_lib` is equivalent to `-lib` in the standalone version of RepeatMasker. Using `-RM_lib` you can specify a personal TE database in fasta. The format must follow the RepeatMasker nomenclature: `>TE_name#Class/Subclass`

  * `-RM_t` or RepeatMasker threshold. This parameter allows you to control the sensitivity level of the annotation. Sometimes, especially if you work with a species with a few relatives in Rebpase, the annotation given to your dnaPipeTE contigs by RepeatMasker can be wrong. To control this, you can set a threshold such as only the RepeatMasker hits covering enough % of the dnaPipeTE contig will be kept. Otherwise the contig will be classified as unknown. For example, with `-RM_t 0.20` the RepeatMasker hit must cover at least 20% of the contig to be kept.

## Description of dnaPipeTE outputs

## Choice of an appropriate sample size