Installing dnaPipeTE
====================

We've try to make the process as smooth as possible, but if you encounter some issues during the installation, do not hesitate to [ask for help](https://github.com/clemgoub/dnaPipeTE/issues) !

## System requirement

dnaPipeTE only runs on Linux x64 environments (tested on ubuntu 14.04 PC, Debian 3.2.57-3 x86_64 cluster and CentOS 7.3.1611).

However, Trinity (used for assembly) can use a lot of RAM ! Here are some examples of RAM usages :

- 100 000 reads ~10 Go RAM (two Trinity iterations)
- 3 000 000 reads ~40 Go RAM (two Trinity iterations)

Thus we recommend to use it on assembly-dedicated servers but it could work (if RAM is sufficient) on a PC.

## Dependencies

We provide some of the dependencies dnaPipeTE needs to run, however the pipeline requiers the following programs to be already installed:

- **[Python 3](https://www.python.org/download/releases/3.1.1)**, including *argparse*, *configparser*, *os*, *re*, *subprocess*, *time*, *sys*, *random*, *ntpath*
- **[Perl 5](https://www.perl.org/)**
- **[R](http://www.r-project.org/index.html)** version 3.0.2 or later (not tested below) including *ggplot2* package.

The following dependancies are provided in the package or will be automatically installed with dnaPipeTE (see INSTALLATION):

- **[Java 1.8](http://openjdk.java.net/install/)**
- **[TRF](http://tandem.bu.edu/trf/trf.download.html)** (Tandem Repeat Finder)
- **[GNU Parallel](http://www.gnu.org/software/parallel)** version 3.
- **[Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)** (RNAseq assembly) vers. 2.5.1
- **[RepeatMasker](http://repeatmasker.org/RMDownload.html)**, including **[RMblastn](ftp://ftp.ncbi.nlm.nih.gov/blast/executables/rmblast/LATEST)**
- **[blastn](http://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)** (from blast+ suite)

## Installation

- [Download](https://github.com/clemgoub/dnaPipeTE/archive/master.zip) and unzip the dnaPipeTE package in the folder of your choice

- or clone the github repository
```
git clone https://github.com/clemgoub/dnaPipeTE
```

It will create a new directory called dnaPipeTE with all the necessary files. Do not move or modify any of those file.

- Move to the dnaPipeTE directory and open the **init.sh** file.

```
cd dnaPipeTE
nano init.sh
```

- You need to provide your GIRI (Repbase) login and password at the top of the "init.sh" script located in the dnaPipeTE folder. If you don't have a (free) GIRI account, you can request one online at http://www.girinst.org/. Simply replace *username* and *password* with yours, then save and close the file. From nano: Ctrl-X, type "Y" and then Enter to save and exit.

```/bin/bash
#set your GIRI username and password
GIRINST_USERNAME='username'
GIRINST_PASSWORD='password'
```
- You can now execute the "init.sh" script which will download and install most of the dependencies:

```
./init.sh
```

- Now your need to execute the RepeatMasker ./configure script, that will build the libraries. Provide the following informations when asked:

```
cd bin/RepeatMasker
./configure
```

```
Enter path [ /usr/local/bin/perl ]:
```
Just press enter. The path should be found automatically.

```
Enter path [ /yourpath/dnaPipeTE/bin/RepeatMasker ]:
```
Same thing here, the path to RepeatMasker should be found automatically.

```
Enter path [ ]: </yourpath>/dnaPipeTE/bin/trf
```
Here, replace </yourpath> by the path to the dnaPipeTE folder. The default prompt should be empty, unless you already have trf in your path.

```
Add a Search Engine:
   1. CrossMatch: [ Un-configured ]
   2. RMBlast - NCBI Blast with RepeatMasker extensions: [ Un-configured ]
   3. WUBlast/ABBlast (required by DupMasker): [ Un-configured ]
   4. HMMER3.1 & DFAM: [ Un-configured ]

   5. Done


Enter Selection: 2
```
Choose 2 and press enter

```
**RMBlast (rmblastn) INSTALLATION PATH**

  This is the path to the location where
  the rmblastn and makeblastdb programs can be found.



Enter path [  ]: </yourpath>/dnaPipeTE/bin/ncbi-blast-2.2.28+/bin  
```
Same thing here, replace </yourpath> with the path to your local installation of dnaPipeTE. Then press enter. Be carefull to not add a final / after the 'bin', for some reason it is very sensitive!

```
Do you want RMBlast to be your default
search engine for Repeatmasker? (Y/N)  [ Y ]:Y
```
Choose Y and press enter. Yes!!!

```
Add a Search Engine:
   1. CrossMatch: [ Un-configured ]
   2. RMBlast - NCBI Blast with RepeatMasker extensions: [ Configured, Default ]
   3. WUBlast/ABBlast (required by DupMasker): [ Un-configured ]
   4. HMMER3.1 & DFAM: [ Un-configured ]

   5. Done


Enter Selection: 5
```
Choose 5 here and press enter, we are done!
Your are close!!!

### Testing dnaPipeTE installation

#### Test scripts and java fix

- To test the installation, go back to the main dnaPipeTE folder and run the bash script ./test_config.sh

```
cd ../../
./test_config.sh
```

- This script will test if your version of Java is up to date (version 1.8) and if the RepeatMasker libraries are correclty installed for dnaPipeTE.
If your Java version is outdated, you can either update it (needs sudo rights) or use the provided version. For that you will need to execute the folling script: ./fixjava.sh

```
./fixjava.sh
source ~/.bashrc
```

To be sure that the fix worked, run again the script ./test_config.sh
if you encounter difficulties with the RepeatMasker libraries, leave a message on the [github forum](https://github.com/clemgoub/dnaPipeTE/issues)

#### Test run

Once everything is OK, you are ready for a test run!!! A sample file is available either in .fastq or .fastq.gz ( test_dataset.fastq[.gz]). This file is only provided to test if all the differents components of dnaPipeTE works well together.

```
cd ~yourpath/dnaPipeTE
python3 ./dnaPipeTE.py -input ./test/test_dataset.fastq -output ~/path/to/the/output_folder -genome_size 2000000 -genome_coverage 0.5 -sample_number 2
```

If the pipeline worked properly you should be able to see the 3 output graphs (piechart, bases_per_component and landscapes) with annotations similar to those provided in the folder `dnaPipeTE/test/test_dataset_example_output`.
Since this is a very small dataset used with at low coverage, it is normal that running this test several times won't produce exactly the same estimate of the total amount of repeats.

>**Note.** The following warnings/errors might appear and are expected during the test run:
>
>```awk: fatal: cannot open file \`test1/Trinity_run0/chrysalis/readsToComponents.out.sort' for reading (No such file or directory)```
>
>*This is just a bug: since there is no iteration 0 of Trinity, there is no run 0 to look for. Yes, we need to fix this...*
>
>
>```Parsing blast3 output...```
>
>```sort: cannot read: test1/blast_out/reads_vs_unannoted.blast.out: No such file or directory```
>
>```rm: cannot remove 'test1/blast_out/int.reads_vs_annoted.blast.out': No such file or directory```
>
>*The toy dataset is from D. melanogaster, where most repeats are known and annotated. The few contigs created are likely to be annotated, thus, they might not be unnanoted contigs in the test run leading to these errors.*
