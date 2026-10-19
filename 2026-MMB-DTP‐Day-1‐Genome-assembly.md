# Theory

📽️ Presentation by Evelien. Slides...

:movie_camera: Reminder [quick introduction to the command line, YouTube](https://www.youtube.com/watch?v=SIMKZF2oNnU&ab_channel=AndreaTelatin)


## External resources
📁 [Slides on genome assembly by Torsten Seeman](https://www.slideshare.net/torstenseemann/de-novo-genome-assembly-imb-winter-school-7-july-2015?qid=bf58d95f-5943-457b-a97c-1d2af3829974&v=&b=&from_search=8#4)

Support for the workshop was provided by [CLIMB-BIG-DATA](https://www.climb.ac.uk/getting-started/).

CLIMB BIG DATA allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [check their documentation](https://docs.climb.ac.uk/).

**A hands-on, beginner-friendly phage genome assembly**

> **Today's goal:** First analyse Illumina short reads from beginning to end, then analyse Nanopore long reads, and finally compare the two assembly approaches to reconstruct the genome of bacteriophage T7, assess the assemblies and learn how to interpret what the software tells us. Follow the **Main workshop** steps in order. Material marked **Optional** is for further practice.

### What is phage T7?

T7 is a bacteriophage that infects *Escherichia coli*. It has a **linear double-stranded DNA genome**, approximately **40 kb** long. The published reference we will use, **NC_001604.1**, is **39,937 bp**. T7 has **direct terminal repeats**, which means some sequence occurs at both physical ends. This matters when an assembler represents the genome as a single contig or a circular-looking graph.

## 1️⃣  Setting up our workspace

### What are we doing, and why?

We will create one place for input files (`Input`) and another for outputs (`Results`). Keep original reads unchanged so you can repeat an analysis without downloading everything again.

Open **JupyterLab → Terminal**, then run:

### Making our own Private Space...

Create a directory for your output files in /shared/team/users/. To easily recall your path, we will set a bash variable called WSUSER (for Workshop User), and then use it to create the directory:

**What is $WSUSER?**
WSUSER is a variable that stores the location of your personal working directory on CLIMB under your name. 

```bash
# Set your personal workspace using your Linux username
export WSUSER="/shared/team/users/{your_name}/"

# Create your workspace directory 
mkdir  "$WSUSER"

# List the directory and check that it exists
ls -ld "$WSUSER"

Reminder: let's explore how to navigate between directories.

# pwd = Print Working Directory: shows where you are
pwd

# cd = Change Directory: moves you into your workspace
cd "$WSUSER"

# Check your current location again
pwd

# echo = Display Text: shows the path saved in WSUSER
echo "$WSUSER"
```

## 2️⃣ . Get your raw sequencing data: 


# 2. Get your raw sequencing data

For this workshop, we will use bacteriophage sequencing datasets prepared by our laboratory. Alternatively, sequencing reads can be downloaded from public repositories.

## 2.1 From our kitchen

Dr Teagan Brown (formerly from Evelien's lab) prepared DNA for sequencing from both [phage T4](https://en.wikipedia.org/wiki/Escherichia_virus_T4) and [phage T7](https://en.wikipedia.org/wiki/T7_phage). The raw sequencing data are [**available on Zenodo**](https://doi.org/10.5281/zenodo.5702366).

## 2.2 What are FASTQ files and accession numbers?

A **FASTQ** file contains sequencing reads (DNA sequences), their identifiers and quality scores. Files ending in `.fastq.gz` are compressed FASTQ files.

Illumina **paired-end** sequencing reads a DNA fragment from both ends, typically producing two files (**R1** and **R2**). Oxford Nanopore sequencing can produce much longer reads, which are useful for genome assembly.

Public sequencing datasets are identified by unique **accession numbers**, allowing researchers to locate and retrieve them.

For example, we can use the following T7 datasets:

| Type | Accession | Sequencing technology | Files |
|---|---|---|---|
| Short reads | [SRR831092](https://www.ebi.ac.uk/ena/browser/view/SRR831092) | Illumina, paired-end | `_1.fastq.gz` and `_2.fastq.gz` |
| Long reads | [SRR27064712](https://www.ebi.ac.uk/ena/browser/view/SRR27064712) | Oxford Nanopore, MinION | `_1.fastq.gz` |
| Reference genome | [NC_001604.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_001604.1) | Published T7 genome | FASTA |

> **FASTQ vs FASTA:** FASTQ contains sequencing reads and their quality scores, whereas FASTA contains nucleotide or protein sequences without quality scores.

## 2.3 Option A — Use prepared workshop data (recommended)

The sequencing datasets are already available in a shared directory on CLIMB. Rather than copying the files, we can create a **symbolic link (shortcut)** to access them from our own workspace.

First, navigate to your workspace:

```bash
cd "$WSUSER"
```

Create a symbolic link to the shared data:

```bash
ln -s /shared/team/masterclass/viral_genomics/raw_reads/ raw_reads
```

This creates a shortcut named `raw_reads` in your workspace without duplicating the sequencing files.

Check the available datasets:

```bash
ls -lh "$WSUSER/raw_reads/"
```

> **Note:** You only need to create the symbolic link once. If `raw_reads` already exists, check its contents rather than creating it again.

## 2.4 Option B — Download reads from public databases (optional)

Public repositories such as the [NCBI Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra) and [European Nucleotide Archive (ENA)](https://www.ebi.ac.uk/ena/browser/home) provide sequencing datasets that can be used to practise genome assembly.

We can search for datasets using [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra), [SRA Explorer](https://sra-explorer.info/) or [ENA](https://www.ebi.ac.uk/ena/browser/home).

For example:

1. Open [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra) and search for *Escherichia phage T7*.
2. Explore the results and identify the **sequencing platform**, **library layout** and **run accession**.
3. Search for the accession in [ENA](https://www.ebi.ac.uk/ena/browser/home).
4. Find the **FASTQ download links** associated with the run.

You can practise using the T7 short-read and long-read accessions listed in Section 2.2.

### Download FASTQ files using ENA

First, enter your workspace and create directories for the sequencing data:

```bash
cd "$WSUSER"
mkdir -p Input/phage_T7_short_read Input/phage_T7_long_read
```

We can use `curl` to download FASTQ files directly from ENA.

**Illumina paired-end reads (SRR831092):**

```bash
curl -L --fail --show-error --progress-bar \
  'https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR831/SRR831092/SRR831092_1.fastq.gz' \
  -o Input/phage_T7_short_read/SRR831092_1.fastq.gz

curl -L --fail --show-error --progress-bar \
  'https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR831/SRR831092/SRR831092_2.fastq.gz' \
  -o Input/phage_T7_short_read/SRR831092_2.fastq.gz
```

**Oxford Nanopore long reads (SRR27064712):**

```bash
curl -L --fail --show-error --progress-bar \
  'https://ftp.sra.ebi.ac.uk/vol1/fastq/SRR270/012/SRR27064712/SRR27064712_1.fastq.gz' \
  -o Input/phage_T7_long_read/SRR27064712_1.fastq.gz
```

Here:

- `curl` downloads files from a web address.
- `-L` follows redirects.
- `--fail` and `--show-error` report download errors.
- `--progress-bar` displays download progress.
- `-o` specifies the output filename.

**Check the downloaded files:**

```bash
ls -lh Input/phage_T7_short_read Input/phage_T7_long_read
```

Test whether the compressed FASTQ files can be decompressed:

```bash
gzip -t Input/phage_T7_short_read/*.fastq.gz Input/phage_T7_long_read/*.fastq.gz \
  && echo "FASTQ files OK"
```

If the files pass the test, the message `FASTQ files OK` will appear.

> **Tip:** When downloading other datasets, copy the current FASTQ FTP links from their ENA accession pages rather than guessing the file paths. See the [ENA download documentation](https://ena-docs.readthedocs.io/en/latest/retrieval/file-download.html).

## 2.5 Option C — Download reads using NCBI SRA Toolkit (optional)

Alternatively, we can use the [NCBI SRA Toolkit](https://github.com/ncbi/sra-tools) to retrieve sequencing data using their accession numbers.

First, create and activate a Conda environment containing SRA Toolkit:

```bash
mamba create -n sra -c conda-forge -c bioconda sra-tools
conda activate sra
```

Then download the T7 Illumina dataset:

```bash
cd "$WSUSER"
mkdir -p Input/phage_T7_short_read

prefetch SRR831092

fasterq-dump --split-files SRR831092 \
  -O Input/phage_T7_short_read
```

Here, `prefetch` retrieves the sequencing run, while `fasterq-dump --split-files` converts it to FASTQ format and separates paired-end reads.

Unlike downloading compressed FASTQ files from ENA, `fasterq-dump` produces **uncompressed FASTQ files**, which require additional disk space.

The older `fastq-dump` method can also be used:

```bash
fastq-dump --split-3 --gzip SRR831092 \
  -O Input/phage_T7_short_read
```

The `--split-3` option separates paired reads where applicable, and `--gzip` compresses the FASTQ output.

For more information, see the [SRA Toolkit documentation](https://github.com/ncbi/sra-tools/wiki).

> **Remember:** All sequencing datasets needed for this workshop are already available on CLIMB (Option A). Options B and C are for independent practice and are not required to complete the genome assembly exercises.


**Practice** — Find and download phage T4 sequencing data (Optional)

Now it's your turn! Using what you have learned, try to find and download publicly available sequencing reads for **bacteriophage T4**.

1. Visit [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra), [SRA Explorer](https://sra-explorer.info/) or [ENA](https://www.ebi.ac.uk/ena/browser/home).
2. Search for *Escherichia phage T4*.
3. Identify a suitable sequencing dataset and record its **run accession**, **sequencing platform** and **library layout**.
4. Find the corresponding FASTQ download links in ENA.
5. Download the reads into a new directory in your CLIMB workspace.

**Hint:** You can start by exploring accession [SRR1714822](https://www.ebi.ac.uk/ena/browser/view/SRR1714822), which was used in the original workshop.

> **Remember:** This is an optional exercise!

---

---

## :three:  Installing and activating Tools on the Notebook Server

Most bioinformatics tools rely on other programs and software libraries to work correctly. These are called dependencies.
Different tools may require different versions of the same dependency, which can sometimes cause conflicts.

For example:
Program X may require samtools v1.2.0.
Program Y may require samtools v0.9.3 and may not work with version 1.2.0.

To avoid these conflicts, we use package managers such as Conda and Mamba. They help install bioinformatics tools together with the compatible versions of their dependencies.

The software is organised into separate spaces called environments. Each environment can contain its own tools and dependencies without interfering with those in other environments. We can then activate an environment to tell the system which software and dependencies to use with conda/mamba. For more information, see the [Conda guide to managing environments](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment).

💡 You may notice later that the name of the active environment appears at the beginning of your terminal prompt.


### A note about operating systems and the terminal

Throughout this workshop, we will use the **Terminal in CLIMB JupyterLab**, which runs on a Linux environment (Ubuntu).

Although you may access CLIMB from a Mac, Windows or Linux computer, the commands in this guide should be entered into the **CLIMB terminal**, not your computer's local terminal.

Linux and macOS both use Unix-like command-line environments, so many basic commands (such as `cd`, `ls` and `mkdir`) work similarly. However, software installation, file locations and some commands can differ between operating systems.

**For this workshop, follow the Linux commands provided in the guide.**

> **Tip:** When installing software, we generally use Conda/Mamba environments, which allow us to manage tools without manually adding their installation directories to the system `PATH`.
>
> If you would like to learn more, see [How to add a directory to PATH in Ubuntu](https://askubuntu.com/questions/60218/how-to-add-a-directory-to-the-path).


## :four: Preliminary checks and Quality Control

The programmes we want to use haven't yet been installed, but the package managers [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) and [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) are already installed, so we can use them immediately.

Let's create our first environment as such:

```{bash}
mamba create -n qc_env seqfu multiqc kraken2 fastp filtlong nanoplot
``` 

The above command creates an environment named `qc_env` that contains the programmes [SeqFu](https://telatin.github.io/seqfu2/), [multiqc](https://github.com/MultiQC/MultiQC), [kraken2](https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown), [fastp](https://github.com/OpenGene/fastp), [FiltLong](https://github.com/rrwick/Filtlong), and [NanoPlot](https://github.com/wdecoster/NanoPlot).

As with any conda/mamba environment, you will need to activate the environment to use the programmes within:

```{bash}
conda activate qc_env
```  
**What is SeqFu?** A set of small programs for working with FASTA and FASTQ files. Its `stats` command tells us **how much sequencing data we have** and how long the reads are, before any filtering. Before quality filtering or genome assembly, we will use SeqFu to summarise our raw sequencing reads. This gives us an overview of the dataset and allows us to compare the reads before and after quality control.

Let's run SeqFu stats to get some info on the reads (note that you may need to modify the paths as appropriate for your own data organisation and file names...):

SeqFu produces read statistics, while the --multiqc option saves a report that can be incorporated into MultiQC later.

```{bash}
seqfu stats --multiqc data/stats_mqc.txt raw_reads/*/*gz
```
(note that if `data` doesn't exist, you may need to make it with mkdir!)

**Tip**: You can explore the available SeqFu commands and examples in the [official SeqFu documentation](https://telatin.github.io/seqfu2/).

**Short reads: trim paired-end reads with fastp**

**What are we doing?** Remove adapters and low-quality bases from Illumina reads. **Why?** Errors and adapter contamination can complicate genome assembly. **What is fastp?** A read-quality and trimming tool that can process paired reads together and create HTML/JSON reports.

```{bash}
mkdir -p trimmed

# This is a single command split across multiple lines! Copy/paste the full command!

fastp --detect_adapter_for_pe --json trimmed/T4.fastp.json -w 4 -q 20 \
  -i raw_reads/illumina/T4_R1.fastq.gz -I  raw_reads/illumina/T4_R2.fastq.gz \
  -o  trimmed/T4_trimmed_R1.fastq.gz -O trimmed/T4_trimmed_R2.fastq.gz 
```
💡 <html><head></head><body><p><strong><span>What do the commands and options mean?</span></strong></p>
Command / option | Explanation
-- | --
time | Measures how long the analysis takes to run.
fastp | Runs the program that checks sequencing-read quality, removes adapters and filters reads.
\ | Indicates that the command continues on the next line, making longer commands easier to read.
--detect_adapter_for_pe | Automatically detects adapter sequences in paired-end reads.
--json | Saves the quality-control results in JSON format for further analysis.
--html | Creates an HTML report containing graphs and summaries of read quality before and after filtering.
-w 4 | Uses four CPU threads to process the reads.
-q 20 | Sets the Phred quality threshold to Q20 for quality-based trimming.
-i | Specifies the input file containing forward reads (R1).
-I | Specifies the input file containing reverse reads (R2).
-o | Specifies the output file for processed forward reads (R1).
-O | Specifies the output file for processed reverse reads (R2).

<p><strong><span>Note:</span></strong><span> Command-line options are case-sensitive. In </span><code><span>fastp</span></code><span>, lowercase </span><code><span>-i</span></code><span> and </span><code><span>-o</span></code><span> refer to Read 1 (R1), while uppercase </span><code><span>-I</span></code><span> and </span><code><span>-O</span></code><span> refer to Read 2 (R2). Make sure you use the correct letters when running the command.</span></p></body></html>

💡 Note that the json file must end with `.fastp.json` to be recognised by fastp

**Inspect a concise report (avoid dumping huge files):**

```bash
python -c 'import json; d=json.load(open("Results/T7/fastp/T7.fastp.json")); print("BEFORE:", d["summary"]["before_filtering"]); print("AFTER:", d["summary"]["after_filtering"])'
gzip -t Results/T7/fastp/T7_trimmed_R*.fastq.gz
seqfu stats -n --gc Results/T7/fastp/T7_trimmed_R*.fastq.gz
```

As fastp was written for short reads, we will handle our** Nanopore data** slightly differently. First using NanoPlot:

```{bash}
NanoPlot -t 4 --fastq raw_reads/nanopore/T4-ONT.fastq.gz --prefix T4 -o nanoplots
```

Nanopore assemblies typically perform best around 100x coverage (i.e. a depth of 100 reads mapping to the genome). This means for a genome of 40,000 bases such as T7, we would want 4,000,000 bases of reads. We can downsample our Nanopore data using FiltLong as such:

```{bash}
filtlong --target_bases 4000000 raw_reads/nanopore/T7-ONT.fastq.gz | gzip > trimmed/T7-ONT_filtered.fastq.gz
```

T4 has a genome of ~168,000 bases (I'll let you work that one out)...

**classify reads with Kraken2**


### Taxonomic classification using Kraken2

[Kraken2](https://github.com/DerrickWood/kraken2) is a taxonomic classification tool that compares sequencing reads against a reference database to identify their likely taxonomic origins.

Although Kraken2 may not identify all phage reads, we can use it to explore the taxonomic composition of our T7 datasets.

First, create a directory to store the results:

```bash
mkdir -p Results/T7/Kraken2
```

**Classify the Illumina paired-end reads:**

```bash
kraken2 --db /shared/public/db/kraken2/standard_8gb/2024-01-12 \
  --threads 4 --paired \
  --report Results/T7/Kraken2/T7_Illumina.report \
  --output Results/T7/Kraken2/T7_Illumina.output \
  Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  Results/T7/fastp/T7_trimmed_R2.fastq.gz
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `kraken2` | Runs the taxonomic classification program |
| `--db` | Specifies the location of the Kraken2 reference database |
| `--threads 4` | Uses four CPU threads |
| `--paired` | Indicates paired-end sequencing reads |
| `--report` | Saves a summary of the taxonomic classifications |
| `--output` | Saves the classification results for individual reads |
| `.fastq.gz` | The compressed sequencing files used as input |

**Examine the Kraken2 report:**

```bash
cat Results/T7/Kraken2/T7_Illumina.report
```

The report summarises how many reads were assigned to each taxonomic group.

**How to interpret the results**

- **Classified reads:** Reads assigned to a taxonomic group represented in the database.
- **Unclassified reads:** Reads for which Kraken2 could not identify a sufficiently supported taxonomic match.
- **Taxonomic assignments:** The organisms or groups that Kraken2 predicts are represented in the sample.

> **Important:** Kraken2 results depend on the reference database. Phage genomes may be missing or poorly represented, so unclassified reads do not necessarily indicate poor sequencing quality. Taxonomic assignments are computational predictions, not experimental confirmation of identity.

**Do not `cat` the `.output` file:** it can contain very long k-mer information. The `.report` is the right file to read first.


### Summarising quality-control results using MultiQC

We can now use [MultiQC](https://multiqc.info/) to combine our short-read quality-control and taxonomic classification results into a single interactive HTML report.

First, create a directory to store the report:

```bash
mkdir -p Results/T7/MultiQC
```

Run MultiQC on the FastP and Kraken2 results:

```bash
multiqc \
  Results/T7/fastp/ \
  Results/T7/Kraken2/ \
  -o Results/T7/MultiQC/
```

The main output is:

`Results/T7/MultiQC/multiqc_report.html`

We can then download the report file using the file browser (top left of screen), and open the report using an internet browser (e.g. Chrome). Take some time to play around with this.

---

---
## 5️⃣ Short-Read Assembly – de novo assembly


**What is a de novo assembly?** Rebuilding longer DNA sequences from overlapping reads **without using the reference to dictate their order**. A **contig** is one continuous assembled sequence.

There are several tools for the de novo assembly of short and long reads. For short reads, the two most commonly used assemblers are [Megahit](https://github.com/voutcn/megahit) and [SPAdes](https://ablab.github.io/spades/installation.html).


**What is Shovill, and why have we chosen it?**

[Shovill](https://github.com/tseemann/shovill) is a genome assembly pipeline designed for Illumina short reads. It acts as a **wrapper** around genome assemblers such as [SPAdes](https://github.com/ablab/spades), meaning that it combines several processing steps into a single workflow.

We have chosen Shovill because it **simplifies the genome assembly process**, making it particularly suitable for beginners. Rather than running multiple tools separately, Shovill automates read preparation, assembly and refinement, while allowing us to adjust important parameters.

Shovill prepares the sequencing reads, reduces excessive sequencing coverage (**downsampling**) to improve computational efficiency, and uses SPAdes to reconstruct longer DNA sequences called **contigs**. It then performs additional steps to refine the final assembly.

Although Shovill was originally developed for bacterial genomes, we can adjust its settings to accommodate the much smaller **T7 phage genome (~40 kb)**.

Let's start by assembling our T7 Illumina reads using Shovill.

#Create a directory to store the assemblies

mkdir -p Results/T7/Assemblies

#Create a Conda environment for Shovill

mamba create -n shovill -c conda-forge -c bioconda shovill

#Activate the environment

conda activate shovill

#Run Shovill

shovill \
  --outdir Results/T7/Assemblies/T7_shovill \
  --R1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  --R2 Results/T7/fastp/T7_trimmed_R2.fastq.gz


**Alternative short-read genome assemblers (optional)**

Although we are using Shovill for our T7 genome assembly, other assemblers are available, including [MEGAHIT](https://github.com/voutcn/megahit) and [SPAdes](https://github.com/ablab/spades).

**MEGAHIT** is a fast, memory-efficient assembler primarily developed for metagenomic datasets, although it can also assemble individual genomes.

**SPAdes** is widely used for assembling bacterial and viral genomes from Illumina reads. In our earlier analysis, Shovill used SPAdes as its underlying assembler.

We can install and run these tools independently to compare assembly results.

**Option 1 — Install MEGAHIT**

```bash
mamba create -n megahit -c conda-forge -c bioconda megahit
conda activate megahit
```

Check the installation:

```bash
megahit --version
```

**Option 2 — Install SPAdes**

```bash
mamba create -n spades -c conda-forge -c bioconda spades
conda activate spades
```

Check the installation:

```bash
spades.py --version
```

> **Note:** The latest stable SPAdes release on GitHub is version 4.3.0 (October 2026). The installed version may differ depending on Bioconda availability. See the [official SPAdes releases](https://github.com/ablab/spades/releases) and [installation guide](https://ablab.github.io/spades/installation.html).

Both tools can assemble Illumina paired-end reads, but they use different assembly strategies and optimisations. Comparing their outputs can help us understand how the choice of assembler influences genome assembly.

**If you want to retain the manual SPAdes installation**

#Download SPAdes 4.3.0 for Linux

wget https://github.com/ablab/spades/releases/download/v4.3.0/SPAdes-4.3.0-Linux.tar.gz

#Extract the archive**

tar -xzf SPAdes-4.3.0-Linux.tar.gz

#Enter the SPAdes executable directory

cd SPAdes-4.3.0-Linux/bin/

#Check the installation
./spades.py --version

[How to add a directory to the path in Ubuntu?](https://askubuntu.com/questions/60218/how-to-add-a-directory-to-the-path)

#Run MEGAHIT
```bash
megahit \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -o Results/T7/Assemblies/T7_megahit
```

#Run SPAdes (in the SPAdes environment)
```bash
spades.py \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -o Results/T7/Assemblies/T7_spades \
  -t 4 -m 8
```
















# _De novo_ assembly of a phage genome



:bulb: These datasets are on our server in a shared directory:

`/shared/team/masterclass/viral_genomics/raw_reads`

The sequencing files are already available in a shared directory on CLIMB. To make them easy to access from your own workspace, you can create a symbolic link (shortcut) using the following command:
```bash

`ln -s /shared/team/masterclass/viral_genomics/raw_reads/ /shared/team/users/{your_name}/`

# _ls (list): View the available sequencing datasets_

ls "$WSUSER/raw_reads/"
```
A symbolic link works like a shortcut on your computer. It lets you access the original files without having to copy them into your workspace.

### [Optional] From public datasets

It can be convenient to download datasets to test our methods on publicly
available repositories. In our case we might want to fish some reads for 
phages T4 and T7.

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
mamba create -n sra -c bioconda -c conda-forge sra-tools
conda activate sra
```

Finally, we can download the raw reads providing the accession number.
The `--split-3` switch will tell the program to save the forward
and the reverse reads in two separate files (if they are paired-end
or mate-paired reads), and `--gzip` will produce a compressed output,
that is a good way not to waste space in our system:

```bash
fastq-dump --split-3 --gzip SRR1714822 -O ./raw_reads
```

## :three: Installing and Running Tools on the Notebook Server

Most bioinformatic programmes aren't a single stand alone tool, they're built on top of other programmes and libraries.
Because these additional programmes/libraries are essential for the programme to run, they're called "dependencies".
The version of these dependencies can vary from programme to programme.

For example, programme x may need samtools v1.2.0 to be able to run,
but programme y may need samtools v0.9.3 and programme y may be unable to run with samtools v1.2.0.

For this reason, many bioinformatic tools are installed using a package manager.
The most widely used are conda and mamba. These are helpful managers which install
the specific versions you need and save them into their own space (an "environment").
We can then "activate" this environment, so our system knows where to grab the correct versions of the dependencies.

This is a very important concept in managing the installation/usage of different bioinformatic tools and it may be worth [reading further on this](https://conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#activating-an-environment).

## :four: Preliminary checks and Quality Control

The programmes we want to use haven't yet been installed, but the package managers [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html) and [mamba](https://mamba.readthedocs.io/en/latest/user_guide/mamba.html) are already installed, so we can use them immediately.

Let's create our first environment as such:

```{bash}
mamba create -n qc_env seqfu multiqc kraken2 fastp filtlong nanoplot
``` 

The above command creates an environment named `qc_env` that contains the programmes [SeqFu](https://telatin.github.io/seqfu2/), [multiqc](https://github.com/MultiQC/MultiQC), [kraken2](https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown), [fastp](https://github.com/OpenGene/fastp), [FiltLong](https://github.com/rrwick/Filtlong), and [NanoPlot](https://github.com/wdecoster/NanoPlot).

As with any conda/mamba environment, you will need to activate the environment to use the programmes within:

```{bash}
conda activate qc_env
```  

Let's run SeqFu stats to get some info on the reads (note that you may need to modify the paths as appropriate for your own data organisation and file names...):

Checking sequencing read statistics with SeqFu
Before quality filtering or genome assembly, we will use SeqFu to summarise our raw sequencing reads. This gives us an overview of the dataset and allows us to compare the reads before and after quality control.
The command should point to the location of your own FASTQ files. Remember that relative paths depend on your current working directory.

SeqFu produces read statistics, while the --multiqc option saves a report that can be incorporated into MultiQC later.

```{bash}
seqfu stats --multiqc data/stats_mqc.txt raw_reads/*/*gz
```
(note that if `data` doesn't exist, you may need to make it with mkdir!)

Tip: You can explore the available SeqFu commands and examples in the [official SeqFu documentation](https://telatin.github.io/seqfu2/).

We can then use FastP to trim our Illumina reads, removing adapter sequences and low-quality reads:

```{bash}
mkdir -p trimmed

# This is a single command split across multiple lines! Copy/paste the full command!

fastp --detect_adapter_for_pe --json trimmed/T4.fastp.json -w 4 -q 20 \
  -i raw_reads/illumina/T4_R1.fastq.gz -I  raw_reads/illumina/T4_R2.fastq.gz \
  -o  trimmed/T4_trimmed_R1.fastq.gz -O trimmed/T4_trimmed_R2.fastq.gz 
```

💡 Note that the json file must end with `.fastp.json` to be recognised by fastp

As fastp was written for short reads, we will handle our Nanopore data slightly differently. First using NanoPlot:

```{bash}
NanoPlot -t 4 --fastq raw_reads/nanopore/T4-ONT.fastq.gz --prefix T4 -o nanoplots
```

Nanopore assemblies typically perform best around 100x coverage (i.e. a depth of 100 reads mapping to the genome). This means for a genome of 40,000 bases such as T7, we would want 4,000,000 bases of reads. We can downsample our Nanopore data using FiltLong as such:

```{bash}
filtlong --target_bases 4000000 raw_reads/nanopore/T7-ONT.fastq.gz | gzip > trimmed/T7-ONT_filtered.fastq.gz
```

T4 has a genome of ~168,000 bases (I'll let you work that one out)...

And kraken2?
Results won't likely tell us much, but let's have a look as we already have it installed...

```{bash}
# Create a directory to store Kraken2 reports
mkdir -p kraken

# Run Kraken2 for your sample
kraken2 --db /shared/public/db/kraken2/standard_8gb/2024-01-12 --threads 4 --paired --report kraken/T4_illumina.tsv trimmed/T4_trimmed_R{1,2}.fastq.gz > /dev/null
```
Similarly for the long reads...

```{bash}
kraken2 --db /shared/public/db/kraken2/standard_8gb/2024-01-12 --threads 4 --report kraken/T4_ONT.tsv trimmed/T4-ONT_filtered.fastq.gz > /dev/null
```

We can now make a quick MultiQC report to look at some of what we've done so far. This will need the directories where the SeqFu, FastP, Kraken and NanoPlot outputs are found:

```{bash}
multiqc -o report data/ trimmed/ kraken/ nanoplots/
```

We can then download the report file using the file browser (top left of screen), and open the report using an internet browser (e.g. Chrome). Take some time to play around with this (and the individual NanoPlot outputs, as they contain lots of information and figures).


## :five:  Short-Read Assembly 

There are several tools for the _de novo_ assembly of short and long reads. For short reads, the two most commonly used assemblers are [Megahit](https://github.com/voutcn/megahit) and [SPAdes](https://ablab.github.io/spades/installation.html). As a first choice, I typically use [Shovill](https://github.com/tseemann/shovill) which is a "wrapper" around SPAdes. In brief, Shovill downsamples reads to a sensible depth and then tries to optimise an assembly using SPAdes. This is what we will start with:

```{bash}
# Create a directory to store the assemblies
mkdir -p assemblies

#Create a new environment for shovill!
mamba create -n shovill -c conda-forge -c bioconda -c defaults shovill

#Activate said environment...
conda activate shovill

#And run Shovill!
shovill --outdir assemblies/T4_shovill --R1 trimmed/T4_trimmed_R1.fastq.gz --R2 trimmed/T4_trimmed_R2.fastq.gz
```

Alternatively, we can use [Megahit](https://github.com/voutcn/megahit) one of the most popular assemblers for Illumina reads:

```bash
# installation of tools
mamba create -n megahit -c bioconda megahit
```
Or... [SPAdes](https://ablab.github.io/spades/installation.html) which is very good at assembling phage genomes. 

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
#Usage looking like this
megahit -1 trimmed/T4_trimmed_R1.fastq.gz -2 trimmed/T4_trimmed_R2.fastq.gz -o assemblies/T4_megahit
spades.py -1 trimmed/T4_trimmed_R1.fastq.gz -2 trimmed/T4_trimmed_R2.fastq.gz -o assemblies/T4_spades

```

## :six: Assembly Quality-Control
You can check the statistics of the resulting assembly using the following command:

```bash
seqfu stats -n assemblies/T4_shovill/contigs.fa 
```

After completing your short-read assembly (for example, using Shovill, SPAdes, or Megahit), you may want to visualize the assembly graph to understand how the assembly is structured and to explore unresolved contigs or connections. For this, we will use [Bandage](https://rrwick.github.io/Bandage/), a tool designed to visualise assembly graphs in an intuitive way.

First, you'll need to install Bandage. Since Bandage is a graphical tool, you'll need to run it on your local machine. It can be installed from [Bandage](https://rrwick.github.io/Bandage/).

The assembly graph is typically generated during the assembly process and is output as a .gfa file. For example, if you used Shovill, the assembly graph will be saved as contigs.gfa in the output directory.

You can check for the presence of this file:
```bash
# Check the output directory for the .gfa file
ls assemblies/T4_shovill/
```
To visualise the assembly graph, open Bandage on your local machine:

1. Launch Bandage from your terminal or desktop menu.
2. In the Bandage interface, click on File and then Load Graph.
3. Select the .gfa file from your assembly.
4. Once loaded, the assembly graph will appear. You can zoom in/out, drag to pan, and explore individual nodes (representing contigs) and edges (connections between contigs).

## :seven:  Long-Read Assembly

For long-read assemblies, we will use [Flye](https://github.com/fenderglass/Flye), which is a reliable tool for assembling long reads from Nanopore or PacBio sequencing technologies. Let's begin by creating a new environment for Flye and installing it via conda.

```bash
# Install Flye in a new environment
mamba create -n flye -c bioconda flye

# Activate the Flye environment
conda activate flye
```

Now, we can run Flye to assemble our Nanopore reads.

```bash
# Run Flye on the Nanopore reads
flye --nano-raw trimmed/T4-ONT_filtered.fastq.gz --genome-size 168k --threads 8 --out-dir assemblies/T4_flye
```

You can modify the `--genome-size` parameter based on the expected genome size (for example, 40k for T7 or 168k for T4). Once Flye has finished, you should have a directory with the assembly and associated log files.

Try running Seqfu and Bandage on these long-read assemblies to see how they compare to the short reads. Are there any differences? If so, why?

There are loads of other long-read assemblers that are worth trying if your first pass with Flye ever fails. There is: [canu](https://github.com/marbl/canu), [Raven](https://github.com/lbcb-sci/raven), [redbean/wtdbg2](https://github.com/ruanjue/wtdbg2), and [Unicyler](https://github.com/rrwick/Unicycler) that uses [miniasm](https://github.com/lh3/miniasm) and [racon](https://github.com/isovic/racon). There are many others too, these are the first few that come to Ryan's mind.

If a single long-read assembler isn't resolving your chromosome/genome into a single contig, you can try [trycycler](https://github.com/rrwick/Trycycler)! This isn't a single assembler, rather a workflow that creates a consensus assembly out of multiple assemblies. If you're struggling to resolve a bacterial genome with a single tool, this is probably the way to go. However, there are many manual steps- so it's probably not scalable if you have 100's of genomes.

It's worth noting as well that long-read assemblies are still noisier/messier than short read, with higher rates of errors. Although this is getting better all the time. It's typical to polish long-read assemblies with the long reads using a tool such as [medaka](https://github.com/nanoporetech/medaka).

Long-read assemblies can also be "polished" with short reads, assuming the same material/genome(s) have been sequenced. This can be done with [polypolish](https://github.com/rrwick/Polypolish) and [pypolca](https://github.com/gbouras13/pypolca).

## :eight: Hybrid-Assembly

For hybrid assemblies, which combine both short and long reads, we will use [Unicycler](https://github.com/rrwick/Unicycler), a powerful tool that integrates both types of data to produce high-quality assemblies.

```bash
# Install Unicycler in a new environment
mamba create -n unicycler -c bioconda unicycler

# Activate the Unicycler environment
conda activate unicycler
```

Assembly then requires both read types:
```bash
unicycler -1 trimmed/T4_trimmed_R1.fastq.gz -2 trimmed/T4_trimmed_R2.fastq.gz \
  -l trimmed/T4-ONT_filtered.fastq.gz --out assemblies/T4_unicycler --threads 8
```
Seqfu and Bandage again!

## :nine: Basically all of the above but in one command? Yes, please

If you want to streamline the entire assembly process for both short and long reads (including quality control, assembly, and basic visualisation), you can use a tool like [Hybracter](https://github.com/dcarrolls/hybracter). Hybracter automates hybrid assemblies by integrating both short and long reads, performing quality control, assembly, and even post-assembly visualisation all in one command.

First, let’s install Hybracter:
```bash
# Install Hybracter using conda
mamba create -n hybracterENV -c bioconda -c conda-forge hybracter --channel-priority flexible

# Activate the Hybracter environment
conda activate hybracterENV

hybracter install
```

Once Hybracter is installed, running it is simple. You only need to provide the paths to your short-read (Illumina) and long-read (Nanopore) data.

```bash
# Run Hybracter for hybrid assembly
hybracter hybrid-single -1 raw_reads/illumina/T4_R1.fastq.gz -2 raw_reads/illumina/T4_R2.fastq.gz \
  -l raw_reads/nanopore/T4-ONT.fastq.gz -o assemblies/T4_hybracter --threads 8
```

If you can't install this on the notebook (which I suspect we can't because of an annoying conda admin issue), you can run this online using Colab which is pretty cool! [Find it here](https://colab.research.google.com/github/gbouras13/hybracter/blob/main/run_hybracter.ipynb)

## :one: :zero: Extracting Phage Genome Only

Does your assembly have more than one contig? If so, you will need to extract the contig which corresponds to your genome only. This can be done with a combination of bash and seqfu as such:

```bash
#Create a text file with the name of my contig
echo "my_tasty_phage" >phage_contig_name.txt

#Use seqfu list to extract the contig
seqfu list phage_contig_name.txt assembly.fasta >my_phage_contig.fa
```

## :one: :one: [Optional] PhageTerm analysis

[PhageTerm](https://pubmed.ncbi.nlm.nih.gov/28811656/) will analyse the coverage of the raw reads across 
the assembly to evaluate the phage genome structure.

See the [Installation instructions for PhageTerm](https://github.com/quadram-institute-bioscience/phage-annotation-workshop/wiki/PhageTerm-installation-notes) for how to install.

```bash
python2 {path-to}/PhageTerm.py -f trimmed/T7_trimmed_R1.fastq.gz \
   -p  trimmed/T7_trimmed_R2.fastq.gz \
   -r assemblies/T7_shovill/contigs.fa \
   -c 4 -n T7

python2 {path-to}/PhageTerm.py -f trimmed/T4_trimmed_R1.fastq.gz \
   -p  trimmed/T4_trimmed_R2.fastq.gz \
   -r assemblies/T4_shovill/contigs.fa \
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

## :one: :two: Reorienting the genome based on PhageTerm
You can use `seqfu` to reverse complement, restart or both. 

```bash
# to make the reverse complement, if it is necessary
seqfu rc T7.fasta > T7_rc.fasta

# to change the start
seqfu rotate -i {coordinate_of_new_start} T7.fasta > T7_restart.fasta
```


