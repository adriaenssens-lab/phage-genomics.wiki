# Theory

📽️ Presentation by Evelien. Slides...

:movie_camera: Reminder [quick introduction to the command line, YouTube](https://www.youtube.com/watch?v=SIMKZF2oNnU&ab_channel=AndreaTelatin)


## External resources
📁 [Slides on genome assembly by Torsten Seeman](https://www.slideshare.net/torstenseemann/de-novo-genome-assembly-imb-winter-school-7-july-2015?qid=bf58d95f-5943-457b-a97c-1d2af3829974&v=&b=&from_search=8#4)

Support for the workshop was provided by [CLIMB-BIG-DATA](https://www.climb.ac.uk/getting-started/).

CLIMB BIG DATA allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [check their documentation](https://docs.climb.ac.uk/).

# _De novo_ assembly of a phage genome

## :one: Setting up our workspace

### Making our own Private Space...

Create a directory for your output files in `/shared/team/users/`. To easily recall your path, we will set a bash
variable called `WSUSER` (for Workshop User), and then use it to create the directory:

```bash
export WSUSER=/shared/team/users/{your_name}/
mkdir $WSUSER
```


## :two: Getting your raw datasets

### From our kitchen

Dr. Teagan Brown (formerly from Evelien's lab) prepared DNA for sequencing from both 
[phage T4](https://en.wikipedia.org/wiki/Escherichia_virus_T4) and 
[phage T7](https://en.wikipedia.org/wiki/T7_phage). The raw data is 
[**available on Zenodo**](https://doi.org/10.5281/zenodo.5702366).

:bulb: These datasets are in our server in a shared directory: ...


### [Optional] From public datasets

It can be convenient to download datasets to test our methods on publicly
available repositories. In our case we might want to fish some reads for 
phage T4.

Using a tool like [SRA Explorer](https://sra-explorer.info) we can identify
datasets of interests in the public repositories.
For example, looking for _T4 Phages_ we might end up with the accession number `SRR1714822`.

Let's start creating a directory in the appropriate location where to store our data:
```bash
# First: cd {the place you want to go}
mkdir raw_reads
```

Then we can use a program called `fastq-dump` to download data from the SRA.
First, we need to install it from the BioConda channel as:

```bash
conda install -c bioconda -c conda-forge sra-tools
```

Finally, we can download the raw reads providing the accession number.
The `--split-3` switch will tell the program to save the forward
and the reverse reads in two separate files (if they are paired-end
or mate-paired reads), and `--gzip` will produce a compressed output,
that is a good way not to waste space in our system:

```bash
fastq-dump --split-3 --gzip SRR1714822 -O ./raw_reads
```

## :three: The tools we'll use

Evelien/Ryan to update the tools to be used. 

```bash
# 2021 set of tools:
# This will create the environment only specifying a set of packages and the resulting versions might vary
mamba create -n ws skesa multiqc fastp unicycler spades prokka blast=2.9 eggnog-mapper biopython
```

```bash
# tools used for qc checks
conda create -n checks
conda activate checks
mamba install mamba install -c conda-forge -c bioconda "seqfu>1.10" fastqc multiqc fastp
```

## :four: Preliminary checks

### Read stats
First, let's count the number of reads in our Illumina dataset with
[seqfu stats](https://telatin.github.io/seqfu2/tools/stats.html), which will
also print some statistics on the read lengths (`-n` will enable a  _nice_ user-friendly output,
otherwise we can use `--csv` to copy and paste to a spreadsheet):

```bash
seqfu stats -n ~/raw_data/illumina/*.fastq.gz
```

We can similarly proceed with the long reads:

```bash
seqfu stats -n ~/raw_data/ont/*.fastq.gz
```

### Quality profiles

The quality profile of reads can be also source of some information.
There are several aspects that can be considered but an easy start is to 
check the average [reads quality scores](https://en.wikipedia.org/wiki/Phred_quality_score).

A well-known package to profile the quality scores of FASTQ datasets is
[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/).

```bash
# Let's create a directory where to store the output files
mkdir ~/qc

# Let's run the fastQC on Illumina reads
fastqc -o ~/qc ~/raw_data/illumina/*.fastq.gz

# [OPTIONAL] Profiling Nanopore reads requires more threads
fastqc -o ~/qc ~/raw_data/ont/*.fastq.gz --threads 4
```

:mag: To check what the reports look like, click on the HTML file from the notebook file navigation pane.

### Quality filtering

If we want to either discard very noisy reads, or trim the reads where the quality degrades,
we can use tools like [fastp](https://github.com/OpenGene/fastp).

:bulb: Fastp also produces nice reports of the quality before and after the filtering, making
FastQC not necessary.

Our datasets are fine enough, but we can try a bit of trimming. For long commands remember that 
we can add a `\` to prevent the linebreak to be interpreted as "Run the command".

```bash
# first create the directory in which the filtered reads will be saved
mkdir ~/filtered

fastp -i ~/raw_data/illumina/T4_R1.fastq.gz -I ~/raw_data/illumina/T4_R2.fastq.gz \
  -o filtered/T4_R1.fq.gz -O filtered/T4_R2.fq.gz \
  --length_required 100  --detect_adapter_for_pe  \
  --cut_mean_quality 25  \
  --cut_front --cut_tail -j qc/T4.json -h qc/T4.html
```

:mag: You can check the HTML report same as before. Remember where you saved it!


## :five:  Assembly 

There are several tools for the _de novo_ assembly of short and long reads. 

Here we will use [Megahit](https://github.com/voutcn/megahit) one of the most popular assemblers for Illumina reads and [Flye](https://github.com/mikolmogorov/Flye/blob/flye/) for long reads. We'll also give [hybracter](https://github.com/gbouras13/hybracter) a try, which is a pipeline for long-read first assembly of bacterial genomes. 

```bash
# installation of tools
conda create -n megahit
mamba install -c bioconda megahit
```
Alternatively, we will use [SPAdes](https://ablab.github.io/spades/installation.html) which is very good at assembling phage genomes. 

```bash
# we can download the latest version of SPAdes from the github page. 
wget https://github.com/ablab/spades/releases/download/v4.0.0/SPAdes-4.0.0-Linux.tar.gz
# next, we unpack the file
tar -xzf SPAdes-4.0.0-Linux.tar.gz
# to run SPAdes, we either need to be in the directory, or need to put the directory into our PATH. 
cd SPAdes-4.0.0-Linux/bin/
```

[How to add a directory to the path in Ubuntu?](https://askubuntu.com/questions/60218/how-to-add-a-directory-to-the-path)

```bash
# First we will create an output directory
mkdir ~/assemblies

# Then we can run the assembler on our "filtered" T4 reads
megahit -1 ~/filtered/T4_R1.fq.gz -2 ~/filtered/T4_R2.fq.gz -o ~/assemblies/T4_megahit
spades.py -1 ~/filtered/T4_R1.fq.gz -2 ~/filtered/T4_R2.fq.gz -o ~/assemblies/T4_spades

# and the original T7 reads
spades.py -1 ~/raw_data/illumina/T7_R1.fastq.gz -2 ~/raw_data/illumina/T7_R2.fastq.gz -o ~/assemblies/T7_spades
```

How many contigs did we get? How long?

```bash
seqfu stats -n ~/assembly/*.fasta
```

## :six: [Optional] PhageTerm analysis

[PhageTerm](https://pubmed.ncbi.nlm.nih.gov/28811656/) will analyse the coverage of the raw reads across 
the assembly to evaluate the phage genome structure.

```bash
PhageTerm -f /data/reads/illumina/T7_R1.fastq.gz \
   -p  /data/reads/illumina/T7_R2.fastq.gz \
   -r ~/assembly/T7.fasta \
   -c 4 -n T7

PhageTerm -f /data/reads/illumina/T4_R1.fastq.gz \
   -p  /data/reads/illumina/T4_R2.fastq.gz \
   -r  ~/assembly/T4.fasta \
   -c 4 -n T4
```

Where the parameters are:

* The forward (`-f`) and reverse (`-p`) Illumina raw reads
* The final assembly (`-r`)
* And optionally a name for the output files (`-n`) and the number of processing cores (`-c`)

:mag:  You can check the results from [our server page](http://phage.seq.space/phageterm).

The report on phage T4 only flags it as _permuted_ (which is correct).

![PhageTerm T4](https://github.com/quadram-institute-bioscience/phage-annotation-workshop/blob/main/notes/t4term.png?raw=true)

The report on phage T7 is more interesting, as it detected a high coverage region that is due to the overlap of identical terminal repeats, allowing us to "rotate" the genome selecting the start where the DTR starts.

![PhageTerm T7](https://github.com/quadram-institute-bioscience/phage-annotation-workshop/blob/main/notes/t7term.png?raw=true)

:book: We have a stand-alone tutorial on [PhageTerm](PhageTerm-installation-notes)

## :seven: Reorienting the genome based on PhageTerm
You can use `seqfu` to reverse complement, restart or both. 

```bash
# to make the reverse complement, if it is necessary
seqfu rc T7.fasta > T7_rc.fasta

# to change the start
seqfu rotate -i {coordinate_of_new_start} T7.fasta > T7_restart.fasta
```


