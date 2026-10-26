# Day 1 — Phage Genome Assembly

## Theory

📽️ Presentation by Evelien. Slides...

:movie_camera: Reminder [quick introduction to the command line, YouTube](https://www.youtube.com/watch?v=SIMKZF2oNnU&ab_channel=AndreaTelatin)


### External resources
📁 [Slides on genome assembly by Torsten Seeman](https://www.slideshare.net/torstenseemann/de-novo-genome-assembly-imb-winter-school-7-july-2015?qid=bf58d95f-5943-457b-a97c-1d2af3829974&v=&b=&from_search=8#4)

Support for the workshop was provided by [CLIMB-BIG-DATA](https://www.climb.ac.uk/getting-started/).

CLIMB BIG DATA allows us to run the entire workshop from your browser, using
Linux terminals (but Jupyter notebooks and R Studio are available too). To learn
more about the system, you can [check their documentation](https://docs.climb.ac.uk/).

**A hands-on, beginner-friendly phage genome assembly**

This workshop workflow was originally developed by Professor Evelien Adriaenssens, in collaboration with Dr Andrea Telatin. Dr Ryan Cook (a former member of Adriaenssens’ lab) has also previously contributed to the workshop. The material has since been revised and updated by me (Arezoo) for the 2026 MMB DTP training.


> **Today's goal:** First analyse Illumina short reads from beginning to end, then analyse Nanopore long reads, and finally compare the two assembly approaches to reconstruct the genome of bacteriophage T7, assess the assemblies and learn how to interpret what the software tells us. Follow the **Main workshop** steps in order. Material marked **Optional** is for further practice.

### What is phage T7?

T7 is a bacteriophage that infects *Escherichia coli*. It has a **linear double-stranded DNA genome**, approximately **40 kb** long. The published reference we will use, **NC_001604.1**, is **39,937 bp**. T7 has **direct terminal repeats**, which means some sequence occurs at both physical ends. This matters when an assembler represents the genome as a single contig or a circular-looking graph.



## 1. Setting up your CLIMB workspace

### What are we doing, and why?

We will use the shared `Input_2026` files without modifying them, and save each analysis under `Results/T7/` in our personal workspace. Create each results directory when you reach that step.

Open **JupyterLab → Terminal**, then run:

### Making our own Private Space...

Create a directory for your output files in /shared/team/users/. To easily recall your path, we will set a bash variable called WSUSER (for Workshop User), and then use it to create the directory:

**What is $WSUSER?**
WSUSER is a variable that stores the location of your personal working directory on CLIMB under your name. 

```bash
# Set your personal workspace using your Linux username
export WSUSER="/shared/team/users/{your_name}"

# Create your workspace directory 
mkdir -p "$WSUSER"

# List the directory and check that it exists
ls -ld "$WSUSER"
```

Reminder: let's explore how to navigate between directories.

```bash
# pwd = Print Working Directory: shows where you are
pwd

# cd = Change Directory: moves you into your workspace
cd "$WSUSER"

# Check your current location again
pwd

# echo = Display Text: shows the path saved in WSUSER
echo "$WSUSER"
```

The sequencing files are shared. Save their location in a variable for shorter commands later:

```bash
export INPUT="/shared/team/masterclass/viral_genomics/raw_reads/Input_2026"
```

💡 We can create a symbolic link to these reads in my own directory as such:

```bash
ln -s /shared/team/masterclass/viral_genomics/raw_reads/Input_2026

```
## 2. Obtaining raw sequencing data

For this workshop, we will use bacteriophage sequencing datasets prepared by our laboratory. Alternatively, sequencing reads can be downloaded from public repositories.

### 2.1 From our kitchen

Dr Teagan Brown (formerly from Evelien's lab) prepared DNA for sequencing from both [phage T4](https://en.wikipedia.org/wiki/Escherichia_virus_T4) and [phage T7](https://en.wikipedia.org/wiki/T7_phage). The raw sequencing data are [**available on Zenodo**](https://doi.org/10.5281/zenodo.5702366).

### 2.2 Option A — Use prepared workshop data **(recommended)**

The sequencing datasets are already available in a shared CLIMB directory. We will access the shared files using their paths, without copying them.

All sequencing datasets and reference files required for this workshop are already available in the shared CLIMB directory:

```bash
cd "$WSUSER"

export INPUT="/shared/team/masterclass/viral_genomics/raw_reads/Input_2026"

ls -lh "$INPUT"
```

🛑 Important: These are shared input files. There is no need to download or copy them. Save your analysis outputs in your own workspace to avoid modifying the original datasets.

💡  **What are FASTQ files and accession numbers?**

A **FASTQ** file contains sequencing reads (DNA sequences), their identifiers and quality scores. Files ending in `.fastq.gz` are compressed FASTQ files.

Illumina paired-end sequencing reads a DNA fragment from both ends, typically producing two files (R1 and R2). Oxford Nanopore sequencing can produce much longer reads, which are useful for genome assembly.

Public sequencing datasets are identified by unique accession numbers, allowing researchers to locate and retrieve them.



For example, we can use the following T7 datasets:

| Type | Accession | Sequencing technology | Files |
|---|---|---|---|
| Short reads | [SRR831092](https://www.ebi.ac.uk/ena/browser/view/SRR831092) | Illumina, paired-end | `_1.fastq.gz` and `_2.fastq.gz` |
| Long reads | [SRR27064712](https://www.ebi.ac.uk/ena/browser/view/SRR27064712) | Oxford Nanopore, MinION | `_1.fastq.gz` |
| Reference genome | [NC_001604.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_001604.1) | Published T7 genome | FASTA |

> **FASTQ vs FASTA:** FASTQ contains sequencing reads and their quality scores, whereas FASTA contains nucleotide or protein sequences without quality scores.

### 2.3 💡 Option B — Download reads from public databases (optional)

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

### 2.4 💡 Option C — Download reads using NCBI SRA Toolkit (optional)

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


### 💡 Independent practice — Find and download phage T4 sequencing data – Optional

Now it's your turn! Using what you have learned, try to find and download publicly available sequencing reads for **bacteriophage T4**.

1. Visit [NCBI SRA](https://www.ncbi.nlm.nih.gov/sra), [SRA Explorer](https://sra-explorer.info/) or [ENA](https://www.ebi.ac.uk/ena/browser/home).
2. Search for *Escherichia phage T4*.
3. Identify a suitable sequencing dataset and record its **run accession**, **sequencing platform** and **library layout**.
4. Find the corresponding FASTQ download links in ENA.
5. Download the reads into a new directory in your CLIMB workspace.

**Hint:** You can start by exploring accession [SRR1714822](https://www.ebi.ac.uk/ena/browser/view/SRR1714822), which was used in the original workshop.

> **Remember:** This is an optional exercise!

---

## 3. Installing and managing bioinformatics tools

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


## 4. Short-read quality control

Before analysing our sequencing reads, we need to prepare the software environment.

We will use **Mamba** to create a Conda environment containing the quality-control tools required for this workshop.

**Step 1 — Create the environment**

```bash
mamba create -n qc_env seqfu multiqc kraken2 fastp filtlong nanoplot

#OR

mamba create -n qc_env -c conda-forge -c bioconda \
  seqfu multiqc kraken2 fastp filtlong nanoplot
```

This installs SeqFu, MultiQC, Kraken2, fastp, Filtlong and NanoPlot, together with their required dependencies.

**Step 2 — Activate the environment**

```bash
conda activate qc_env
```

**Step 3 — Check the installation**

```bash
seqfu --version
fastp --version
```

### Troubleshooting: Mamba installation issues on CLIMB

When installing software on CLIMB, you may encounter errors because multiple users share the same Conda package directory.

#### 🛑 Issue 1 — Mamba is waiting for another process

You may see:

```text
error libmamba Could not set lock (Resource temporarily unavailable)
warning libmamba Cannot lock '/shared/team/conda/pkgs'
Waiting for other mamba process to finish
```

**What does this mean?**

Another Mamba or Conda process may be accessing the shared package directory. Mamba cannot proceed until the lock is released.

**Solution:**

1. Give Mamba an opportunity to finish waiting.
2. If it remains blocked, press `Ctrl + C` to stop the installation.
3. If `Ctrl + C` does not work, open a new JupyterLab terminal (**File → New → Terminal**).

Check for Mamba processes running under your account:

```bash
pgrep -a -u "$(whoami)" -x mamba
```

Example output:

```text
1254 mamba create -n qc_env ...
1406 mamba create -n qc_env ...
```

Stop the stuck processes using their process IDs (PIDs):

```bash
kill 1254 1406
```

**Important:** Replace `1254` and `1406` with the actual PIDs shown in your terminal. Only stop your own processes that you recognise as stuck.

Check again:

```bash
pgrep -a -u "$(whoami)" -x mamba
```

#### Issue 3 — Environment does not exist

If you see:

```text
Environment must first be created with "mamba create -n {env_name} ..."
```

This means you are trying to install packages into an environment that has not yet been created.

Use `mamba create` to create a new environment:

```bash
mamba create -n qc_env -c conda-forge -c bioconda \
  seqfu multiqc kraken2 fastp fastqc filtlong nanoplot
```

If the environment already exists and you only need to add a package, use `mamba install` instead:

```bash
mamba install -n qc_env -c conda-forge -c bioconda fastqc
```

**Remember:**

- `mamba create` creates a new environment.
- `mamba install` installs packages into an existing environment.
- Do not launch multiple installation commands simultaneously.
- Do not manually delete lock files from shared CLIMB directories.
- If installation problems persist, contact the workshop instructors or CLIMB support.


> 💡 **Alternative — Use the prepared CLIMB environment**
>
> If installation fails or takes too long, an environment containing all the required QC tools is already available:
>
> ```bash
> conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
> ```
>
> This is a shared environment. Please do not install, update or remove packages within it.

🛑 Note: This is a shared environment. Please do not install, update or remove packages within it.

### 4.1 Examining raw reads using SeqFu

**What is SeqFu?** A set of small programs for working with FASTA and FASTQ files. Its `stats` command tells us how much sequencing data we have and how long the reads are, before any filtering. Before quality filtering or genome assembly, we will use SeqFu to summarise our raw sequencing reads. This gives us an overview of the dataset and allows us to compare the reads before and after quality control. SeqFu was developed by Dr Andrea Telatin.

Let's run SeqFu stats to get some info on the reads (note that you may need to modify the paths as appropriate for your own data organisation and file names...):

SeqFu produces read statistics, while the --multiqc option saves a report that can be incorporated into MultiQC later.
```bash

# Return to your workspace
cd "$WSUSER"

# Create a directory for SeqFu results
mkdir -p Results/T7/SeqFu

# Examine read statistics
seqfu stats -n --gc \
  "$INPUT"/phage_T7_short_read_illumina/*.fastq.gz

# Save statistics in MultiQC-compatible format
seqfu stats --multiqc Results/T7/SeqFu/stats_mqc.txt \
  "$INPUT"/phage_T7_short_read_illumina/*.fastq.gz
```
**What do the commands and options mean?**

| **Command / Option** | **Explanation** |
|---|---|
| `seqfu stats` | Calculates basic statistics for sequencing reads, including read counts, lengths and GC content. |
| `--multiqc` | Generates a report compatible with MultiQC. |
| `Results/T7/SeqFu/stats_mqc.txt` | Specifies the output report file. |
| `*.fastq.gz` | Selects all compressed FASTQ files in the specified directory. |
| `\` | Indicates that the command continues on the next line. |

**Check the output:**

```bash
cat Results/T7/SeqFu/stats_mqc.txt
```

💡 **Why is this important?**

Examining raw sequencing reads helps us understand the amount and characteristics of the sequencing data before quality trimming and genome assembly.

**Tip**: You can explore the available SeqFu commands and examples in the [official SeqFu documentation](https://telatin.github.io/seqfu2/).



## FastQC – Quality assessment of sequencing reads

[FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) is a quality-control tool used to assess raw sequencing data, particularly Illumina reads, before downstream analysis.

FastQC generates reports that help identify potential sequencing problems, including:

- **Per-base sequence quality:** Shows how sequencing quality (Phred scores) changes across reads.
- **Per-sequence quality scores:** Identifies reads with consistently low quality.
- **Per-base sequence content:** Shows the proportions of A, T, G, and C at each position.
- **Per-sequence GC content:** Examines GC content distribution and identifies unusual patterns.
- **Sequence length distribution:** Shows the lengths of sequencing reads.
- **Sequence duplication levels:** Identifies repeated sequences.
- **Adapter content:** Detects potential adapter contamination.

FastQC highlights potential quality issues using **pass (green), warning (orange), and fail (red)** indicators. These results should be interpreted in the context of the sequencing data.

**Note:** FastQC does not trim, filter, or modify sequencing reads. It only assesses their quality.

### Installing FastQC- 🛑 **Issue** – sorry seems not a good day for insatlling tools as I also keep getting errors!

**Option 1: Install using Mamba (recommended for CLIMB)**

Install FastQC into your existing `qc_env` environment:

```bash
mamba install -n fastqc_env -c conda-forge -c bioconda fastqc

```

Activate the environment:

```bash
mamba activate fastqc
```

Check the installation:

```bash
fastqc --version
```

**Option 2: Download from the official website**

FastQC can also be downloaded directly from the Babraham Bioinformatics website:

- [FastQC – Official website and download](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
- [FastQC – Documentation](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/)

The official website provides downloadable versions and installation information. Manual installation may require a suitable Java Runtime Environment.

### Running FastQC on Illumina reads

First, create a directory for the results:

```bash
mkdir -p /shared/team/users/arezoo/Results/T7/FastQC
```

Run FastQC on the paired-end Illumina reads:

```bash
fastqc \
  /shared/team/masterclass/viral_genomics/raw_reads/Input_2026/phage_T7_short_read_illumina/SRR831092_1.fastq.gz \
  /shared/team/masterclass/viral_genomics/raw_reads/Input_2026/phage_T7_short_read_illumina/SRR831092_2.fastq.gz \
  --outdir /shared/team/users/arezoo/Results/T7/FastQC \
  --threads 4
```

**What do the commands and options mean?**

| Command / Option | Explanation |
|---|---|
| `fastqc` | Runs FastQC to assess sequencing quality. |
| `.fastq.gz` | Compressed FASTQ file containing sequencing reads and quality scores. |
| `--outdir` | Specifies the directory where results are saved. |
| `--threads 4` | Uses four CPU threads for processing. |
| `\` | Indicates that the command continues on the next line. |

### Expected outputs

For each FASTQ file, FastQC generates:

- `*_fastqc.html` – An HTML report containing graphs and quality summaries.
- `*_fastqc.zip` – A compressed archive containing detailed quality-control results.

You can open the HTML reports in JupyterLab to examine the sequencing quality.

**Tip 💡 Additional concept — What is downsampling?**

Sometimes sequencing produces more reads than we need for genome assembly. Processing excessive coverage can increase computational requirements without necessarily improving the results. Downsampling (or subsampling) reduces the amount of sequencing data by selecting a subset of reads.

For example, we might reduce a dataset from 500× to approximately 100× coverage to make an analysis more computationally efficient.

Tools such as [BBNorm](https://github.com/BioInfoTools/BBMap/blob/master/sh/bbnorm.sh) can perform coverage normalisation using k-mers (short DNA sequences of length k) to preferentially reduce reads from highly covered regions.


However, downsampling must be applied carefully:

- **Purified phage samples:** Very high coverage may make downsampling useful.
- **Environmental or virome samples:** Reads originate from many different genomes, often with uneven abundance. Downsampling may remove important low-abundance sequences and is generally not appropriate without a specific reason.

> **For this workshop:** We will not perform an additional short-read downsampling exercise. Our aim is to understand sequencing coverage and how it can influence genome assembly. Shovill includes coverage-reduction functionality as part of its assembly workflow.


### 4.2 Trimming Illumina paired-end reads with fastp

**What are we doing?** Removing adapter sequences and filtering low-quality reads.

**Why?** Sequencing errors and adapter contamination can affect genome assembly.

**What is fastp?** [fastp](https://github.com/OpenGene/fastp) is a tool for processing sequencing reads and generating quality-control reports.

First, create a directory for the processed reads and reports:

```bash

mkdir -p Results/T7/fastp

time fastp \
  --detect_adapter_for_pe \
  --json Results/T7/fastp/T7.fastp.json \
  --html Results/T7/fastp/T7.fastp.html \
  -w 4 -q 20 \
  -i "$INPUT/phage_T7_short_read_illumina/SRR831092_1.fastq.gz" \
  -I "$INPUT/phage_T7_short_read_illumina/SRR831092_2.fastq.gz" \
  -o Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -O Results/T7/fastp/T7_trimmed_R2.fastq.gz

```

💡 **What do the commands and options mean?**

| Command / option | Explanation |
|---|---|
| `time` | Measures how long the analysis takes. |
| `fastp` | Runs the read-processing program. |
| `\` | Continues the command on the next line. |
| `--detect_adapter_for_pe` | Enables adapter detection for paired-end reads. |
| `--json` | Saves a machine-readable QC report. |
| `--html` | Creates a visual QC report with graphs. |
| `-w 4` | Uses four CPU threads. |
| `-q 20` | Sets the qualified-base quality threshold to Q20 for filtering. |
| `-i` / `-I` | Input files for R1 / R2. |
| `-o` / `-O` | Output files for processed R1 / R2. |

> 🛑 **Important:** Options are case-sensitive! Lowercase `-i` and `-o` refer to R1, while uppercase `-I` and `-O` refer to R2. The `-q 20` option does not automatically trim every base below Q20.

#### Check the results

List the generated files:

```bash
ls -lh Results/T7/fastp/
```

Check that the compressed FASTQ files are readable:

```bash
gzip -t Results/T7/fastp/T7_trimmed_R*.fastq.gz
```

Compare the processed reads using SeqFu:

```bash
seqfu stats -n --gc \
  Results/T7/fastp/T7_trimmed_R*.fastq.gz
```

Open `T7.fastp.html` using the JupyterLab file browser to examine the quality-control graphs. Alternatively, right-click the file, select **Download**, and open it in a web browser on your computer.

> 🔍 **Check:** Compare the raw and processed reads. Did the number of reads or their average length change? Why might this happen?




---

### 4.3 Taxonomic classification using Kraken2

[Kraken2](https://github.com/DerrickWood/kraken2) is a taxonomic classification tool that compares sequencing reads against a reference database to identify their likely taxonomic origins.

Although Kraken2 may not identify all phage reads, we can use it to explore the taxonomic composition of our T7 datasets.

First, create a directory to store the results:

```bash
mkdir -p Results/T7/Kraken2/Illumina
```

**Classify the processed Illumina paired-end reads:**

```bash
time kraken2 \
  --db /shared/public/db/kraken2/standard_8gb/2024-01-12 \
  --threads 4 \
  --paired --gzip-compressed \
  --report Results/T7/Kraken2/Illumina/T7_Illumina.report \
  --output Results/T7/Kraken2/Illumina/T7_Illumina.output \
  Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  Results/T7/fastp/T7_trimmed_R2.fastq.gz
```

💡 **What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `time` | Measures how long the analysis takes. |
| `kraken2` | Runs the taxonomic classification program. |
| `--db` | Specifies the reference database directory. |
| `--threads 4` | Uses four CPU threads. |
| `--paired` | Processes paired-end reads together. |
| `--gzip-compressed` | Indicates that the FASTQ inputs are gzip-compressed. |
| `--report` | Saves a summary of taxonomic assignments. |
| `--output` | Saves classification details for individual read pairs. |

**Examine the Kraken2 report:**

```bash
head -n 20 Results/T7/Kraken2/Illumina/T7_Illumina.report

#OR

less Results/T7/Kraken2/Illumina/T7_Illumina.report
```

The report summarises how many reads were assigned to each taxonomic group.

**How do we interpret the results?**

- **Classified:** Reads assigned to a taxonomic group represented in the database.
- **Unclassified:** Reads without a sufficiently supported taxonomic assignment.
- **Taxonomic ranks:** Assignments are organised hierarchically, from broad groups to more specific taxa.

For example, our T7 dataset produced the following results:

| Classification | Percentage |
|---|---:|
| Classified | 97.79% |
| Unclassified | 2.21% |
| Assigned to Viruses | 84.73% |
| Assigned to *Escherichia phage T7* | 55.62% |

> 🛑 **Important:** Taxonomic classification depends on the reference database. Some phage sequences may be absent or poorly represented. Unclassified reads do not necessarily indicate poor sequencing quality, and assignments are computational predictions rather than experimental confirmation.

> 🔍 **Check:** Why might some reads be classified as *Escherichia phage T7*, while others are assigned only to broader viral groups?

**Note:** Avoid using `cat` on the `.output` file, as it can be very large. Start with the `.report` file instead.


### 4.4 Summarising quality-control results using MultiQC

[MultiQC](https://multiqc.info/) combines supported reports from multiple tools into one interactive HTML summary. Here we will combine the SeqFu and fastp results and check whether our Kraken2 report is recognised by the installed MultiQC version.

Create the Illumina report directory **at this step** and run:

```bash
cd "$WSUSER"
mkdir -p Results/T7/MultiQC/Illumina

multiqc \
  Results/T7/SeqFu/ \
  Results/T7/fastp/ \
  Results/T7/Kraken2/Illumina/ \
  -o Results/T7/MultiQC/Illumina/
```

Check the output:

```bash
ls -lh Results/T7/MultiQC/Illumina/
```

The main report should be `Results/T7/MultiQC/Illumina/multiqc_report.html`. Open it in JupyterLab, or right-click it in the file browser to **Download** and open it locally in a web browser.

> 🔍 **Check:** Which tools appear in the report? MultiQC only includes supported formats, so check which modules are detected. 

---

## 5. Short-read genome assembly and assessment


**What is a de novo assembly?** Rebuilding longer DNA sequences from overlapping reads **without using the reference to dictate their order**. A **contig** is one continuous assembled sequence.

There are several tools for the de novo assembly of short and long reads. For short reads, the two most commonly used assemblers are [Megahit](https://github.com/voutcn/megahit) and [SPAdes](https://ablab.github.io/spades/installation.html).


### 5.1 Assembling Illumina reads using Shovill

**What is Shovill, and why have we chosen it?**

[Shovill](https://github.com/tseemann/shovill) is a genome assembly pipeline designed for Illumina short reads. It acts as a **wrapper** around genome assemblers such as [SPAdes](https://github.com/ablab/spades), meaning that it combines several processing steps into a single workflow.

We have chosen Shovill because it **simplifies the genome assembly process**, making it particularly suitable for beginners. Rather than running multiple tools separately, Shovill automates read preparation, assembly and refinement, while allowing us to adjust important parameters.

Shovill prepares the sequencing reads, reduces excessive sequencing coverage (**downsampling**) to improve computational efficiency, and uses SPAdes to reconstruct longer DNA sequences called **contigs**. It then performs additional steps to refine the final assembly.

Although Shovill was originally developed for bacterial genomes, we can adjust its settings to accommodate the much smaller **T7 phage genome (~40 kb)**.

Let's start by assembling our T7 Illumina reads using Shovill.

```bash
#Create a directory to store the assemblies

mkdir -p Results/T7/Assemblies

#Create a Conda environment for Shovill

mamba create -n shovill -c bioconda shovill

#Activate the environment

conda activate shovill


#Alternative: 

🛑  conda activate  /shared/team/conda/evelien.mmb-dtp/shovill


#Run Shovill

shovill \
  --outdir Results/T7/Assemblies/T7_shovill \
  --R1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  --R2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  --gsize 40k --cpus 4
```


### 💡 Optional exercise — Alternative short-read assemblers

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

```bash
#Download SPAdes 4.3.0 for Linux

wget https://github.com/ablab/spades/releases/download/v4.3.0/SPAdes-4.3.0-Linux.tar.gz

#Extract the archive**

tar -xzf SPAdes-4.3.0-Linux.tar.gz

#Enter the SPAdes executable directory

cd SPAdes-4.3.0-Linux/bin/

#Check the installation
./spades.py --version
```

[How to add a directory to the path in Ubuntu?](https://askubuntu.com/questions/60218/how-to-add-a-directory-to-the-path)

**Run MEGAHIT**

```bash
megahit \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -o Results/T7/Assembly/T7_megahit
```

**Run SPAdes (in the SPAdes environment)**

```bash
spades.py \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -o Results/T7/Assemblies/T7_spades \
  -t 4 -m 8
```

### 5.2 Assessing the Shovill assembly

You can check the statistics of the resulting assembly using the following command:

```bash
seqfu stats -n --gc Results/T7/Assemblies/T7_shovill/contigs.fa
```

After completing your short-read assembly (for example, using Shovill, SPAdes, or Megahit), you may want to visualize the assembly graph to understand how the assembly is structured and to explore unresolved contigs or connections. For this, we will use [Bandage](https://rrwick.github.io/Bandage/), a tool designed to visualise assembly graphs in an intuitive way.

First, you'll need to install Bandage. Since Bandage is a graphical tool, you'll need to run it on your local machine. It can be installed from [Bandage](https://rrwick.github.io/Bandage/).

The assembly graph is typically generated during the assembly process and is output as a .gfa file. For example, if you used Shovill, the assembly graph will be saved as contigs.gfa in the output directory.


#### Checking the Shovill assembly output

Let's examine the files generated by Shovill:

```bash
# List the assembly output files
ls -lh Results/T7/Assemblies/T7_shovill/
```

The main output is `contigs.fa`, which contains the assembled genome sequences in FASTA format.

```bash
# View the beginning of the assembled contigs
head Results/T7/Assemblies/T7_shovill/contigs.fa
```

We can also check whether an assembly graph (`.gfa` file) is available:

```bash
# Look for GFA assembly graph files
find Results/T7/Assemblies/T7_shovill/ -name "*.gfa"
```

> **Note:** Shovill does not always retain the assembly graph in its final output directory. If no `.gfa` file is found, this does not mean the assembly failed.


### 💡 Visualising the assembly graph using Bandage

[Bandage](https://rrwick.github.io/Bandage/) is a graphical tool for exploring genome assembly graphs. It helps us visualise how assembled DNA sequences are connected and identify potential gaps, repeats or ambiguities in the assembly.

To visualise an assembly graph:

1. **Locate the graph file:** Check whether your assembler produced a `.gfa` file. If it is stored on CLIMB, download it to your local computer.
2. **Open Bandage:** Launch Bandage on your computer.
3. **Load the graph:** Select **File → Load Graph** and choose your `.gfa` file.
4. **Draw the graph:** Click **Draw Graph** to display the assembly graph.
5. **Explore:** Zoom in or out, move around the graph and examine the connections between sequences.

**Understanding the graph:**

- **Nodes:** Represent assembled DNA sequences (segments).
- **Edges:** Represent connections between sequences.
- **Branches:** May indicate repetitive regions, alternative assembly paths or unresolved sequences.

> **Note:** A simple, continuous assembly graph may suggest an uncomplicated assembly, but it does not necessarily confirm that the genome is complete or error-free. 


### 💡 Optional exercise — Comparing Shovill with the T7 reference using minimap2

After assembling our T7 genome, we can compare it with a published reference sequence to investigate how closely they match.

**What is sequence alignment, and why do we use it?**

Sequence alignment compares DNA sequences to identify matching regions, differences and their relative positions. By aligning our assembled contigs to a reference genome, we can examine how much of the reference is covered by our assembly and investigate potential differences or assembly inconsistencies.

**What is minimap2?**

[minimap2](https://github.com/lh3/minimap2) is a fast DNA sequence alignment tool. Here, we will use it to compare our **Shovill contigs** against the published T7 reference genome. It does not modify the assembly.

#### Step 1 — Locate the T7 reference genome

The reference is already available in the shared `Input_2026/References/` directory, so there is no need to download it:

```bash
ls -lh "$INPUT/References/"
```


#### Step 2 — Activate minimap2

Activate the existing Conda environment containing minimap2 on CLIMB. No installation is required.

```bash
conda activate /shared/team/users/arezoo/conda/alignment_env
```

Check that minimap2 is available:

```bash
minimap2 --version
```

**Expected version:** `2.31-r1302`


#### Step 3 — Align our assembly to the reference

Run minimap2 using the T7 reference genome and our Shovill contigs:



```bash
time minimap2 -x asm5 -c \
  INPUT/References/T7_NC_001604.1.fasta \
  Results/T7/Assemblies/T7_shovill/contigs.fa \
  > Results/T7/Assemblies/T7_shovill_vs_reference.paf
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `minimap2` | Runs the DNA sequence aligner |
| `-x asm5` | Uses settings suitable for closely related assembled sequences |
| `-c` | Adds CIGAR information describing the alignment |
| First FASTA | The published T7 reference genome |
| Second FASTA | Our assembled contigs (query sequences) |
| `>` | Saves the output into a file |
| `.paf` | Pairwise Alignment Format, a tab-separated file describing alignments |

#### Step 4 — Examine the alignment results

Display the first 12 columns of the alignment file:

```bash
cut -f 1-12 Results/T7/Assemblies/T7_shovill_vs_reference.paf
```

A split alignment may occur because of differences in sequence starting positions, terminal repeats or other structural differences. Further investigation is needed to determine the cause.

> **Remember:** Reference-based alignment helps us assess the similarity of our assembly to a known genome, but does not independently confirm genome completeness or the absence of assembly errors.
>



### 💡 Understanding sequencing coverage

**What is sequencing coverage, and why is it important?**

Sequencing coverage (or **depth of coverage**) describes how many times a particular position in a genome is represented by sequencing reads.

For example:

- **1× coverage** — A genome position is covered by one read.
- **10× coverage** — A genome position is covered by ten reads.
- **100× coverage** — A genome position is covered by one hundred reads.

However, coverage is not always uniform across the genome. Some regions may have higher coverage, while others may have lower coverage or no reads at all.

**Average coverage** describes the average sequencing depth across the entire genome.

Higher coverage generally provides more information for genome assembly and can help distinguish genuine sequences from sequencing errors. However, excessive coverage does not necessarily improve assembly quality.

**How do we calculate average sequencing coverage?**

<img src="https://github.com/user-attachments/assets/aefa3041-d287-4d54-8e4c-6c63dc102a5a"
     alt="Illustration of sequencing read depth, showing 6× and 1× coverage"
     width="900">

We can estimate coverage using the following formula:

**Coverage (×) = (Number of reads × Average read length) / Expected genome size**

For **paired-end Illumina sequencing**, we must include the bases from both forward (R1) and reverse (R2) reads.

If both reads have the same average length:

**Coverage (×) = (Number of read pairs × 2 × Average read length) / Expected genome size**

#### Example — Calculating coverage for a 100 kb genome

Imagine we have the following sequencing data:

| Parameter | Value |
|---|---|
| Expected genome size | 100,000 bp (100 kb) |
| Number of read pairs | 20,000 |
| Average read length | 150 bp per read |
| Sequencing type | Illumina paired-end |

**Step 1 — Calculate the total number of sequenced bases**

`20,000 × 2 × 150 = 6,000,000 bases`

**Step 2 — Calculate the estimated coverage**

`6,000,000 / 100,000 = 60×`

Therefore, our estimated coverage is **60×**. This means we have generated enough sequencing data to represent each position in the genome approximately 60 times **on average**.

In practice, some positions may be covered more than 60 times, others less, and some may not be covered at all.

> **Remember:** Estimated coverage assumes that all the reads originate from our target genome. If the sample contains contaminating DNA, the actual coverage of the target genome will be lower.


#### How can we find the number of reads?

We can use [SeqFu](https://github.com/telatin/seqfu2), introduced earlier, to examine the number and length of reads in our FASTQ files.

Run the following command:

```bash
seqfu stats -n --gc \
  /shared/team/masterclass/viral_genomics/raw_reads/Input_2026/phage_T7_short_read_illumina/*.fastq.gz
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `seqfu stats` | Calculates statistics for sequencing reads. |
| `-n` | Displays the results in a formatted table. |
| `--gc` | Includes GC content in the results. |
| `*.fastq.gz` | Selects all compressed FASTQ files in the specified directory. |
| `\` | Indicates that the command continues on the next line. |

**How do we interpret the results?**

The table below shows the results obtained from our T7 Illumina dataset:

| Measurement | R1 | R2 |
|---|---:|---:|
| Number of reads (`#Seq`) | 1,134,150 | 1,134,150 |
| Total bases (`Total bp`) | 283,537,500 | 283,537,500 |
| Average read length (`Avg`) | 250 bp | 250 bp |
| Minimum length (`Min`) | 250 bp | 250 bp |
| Maximum length (`Max`) | 250 bp | 250 bp |
| GC content | 0.46 | 0.46 |

The GC value of `0.46` corresponds to approximately **46% GC content**.

Our dataset contains **1,134,150 read pairs**, with each pair consisting of two 250 bp reads.

💡 **Remember:** Each FASTQ read consists of four lines: a read identifier beginning with `@`, a DNA sequence, a `+` separator and quality scores. SeqFu automatically counts the reads for us.

> 🔍 **Check:** Do R1 and R2 contain the same number of reads? Why is this important before genome assembly?


#### 💡 Practice — Calculate sequencing coverage for T7

Now that we know how many reads are in our FASTQ files, let's estimate the sequencing coverage of the T7 genome.

The T7 phage genome is approximately 40,000 bp (40 kb).

**Your task:**

Using the results from `seqfu stats`, calculate the estimated sequencing coverage of our T7 Illumina dataset.

> **Remember:** This is a theoretical estimate based on raw sequencing reads. It assumes that all reads originate from T7 and does not account for contamination, trimming or uneven sequencing coverage.


#### 💡 Optional — Measuring coverage from aligned reads

So far, we have estimated coverage using read counts and lengths. However, this does not tell us how evenly reads cover different positions in the genome.


After aligning reads to a reference genome, tools developed by Dr Andrea Telatin, such as [BamToCov](https://telatin.github.io/bamtocov/), can measure coverage across genomic positions, helping identify regions with high, low or zero coverage. You can also explore [BamToCounts](https://telatin.github.io/bamtocov/commands/bamtocounts/), which counts reads overlapping selected genomic regions.

**Note:** These tools require aligned sequencing reads, typically stored in BAM files, rather than raw FASTQ files.



## 6. Long-read quality control

Unlike Illumina short reads, Oxford Nanopore reads can vary considerably in length and quality. Since FastP was primarily developed for short-read sequencing, we will use **NanoPlot** and **Filtlong** to assess and prepare our long reads for genome assembly.

### 6.1 Preparing the environment

We will continue using the `qc_env` environment created during the short-read exercises.

```bash
cd "$WSUSER"
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```
**💡 Good Practice:** Before proceeding, check the available T7 Nanopore sequencing files:

```bash
ls -lh "$INPUT/phage_T7_long_read_nanopore/"
```

The shared QC environment already contains NanoPlot and Filtlong. Do not install or modify packages inside it.

### 6.2 Assessing read quality using NanoPlot

[NanoPlot](https://github.com/wdecoster/NanoPlot) generates summary statistics and visualisations of long-read sequencing data, including read lengths, quality scores and read-length N50.

First, create a directory for the results:

```bash
mkdir -p Results/T7/NanoPlot
```

Run NanoPlot on our T7 Nanopore reads:

```bash

NanoPlot -t 4 \
  --fastq Input/phage_T7_long_read_nanopore/SRR27064712_1.fastq.gz \
  --prefix T7 \
  -o Results/T7/NanoPlot
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `NanoPlot` | Runs the long-read quality-control tool |
| `-t 4` | Uses four CPU threads |
| `--fastq` | Specifies the input FASTQ file |
| `--prefix T7` | Adds T7 to the output filenames |
| `-o` | Specifies where the results are saved |

Explore the generated HTML report using JupyterLab.

### 6.3 Filtering and downsampling using Filtlong

[Filtlong](https://github.com/rrwick/Filtlong) selects reads based on their length and estimated quality. It can also reduce excessive sequencing data (**downsampling**) to make assembly more computationally efficient.

For this exercise, we will aim for approximately **100× coverage**.

**What is sequencing coverage?**

Coverage describes the average number of times each position in a genome is represented by sequencing reads.

For T7, with a genome of approximately 40,000 bp:

`40,000 bp × 100 = 4,000,000 bases`

We can therefore use four million bases as our downsampling target.

First, create a directory for the filtered reads:

```bash
mkdir -p Results/T7/Filtlong
```

Run Filtlong:

```bash
filtlong --target_bases 4000000 \
  INPUT/phage_T7_long_read_nanopore/SRR27064712_1.fastq.gz \
  | gzip > Results/T7/Filtlong/T7_ONT_filtered.fastq.gz
```
 Check the output
```bash
ls -lh Results/T7/Filtlong/

```

| Command or option | Explanation |
|---|---|
| `filtlong` | Selects reads based on length and quality |
| `--target_bases 4000000` | Aims to retain approximately four million bases |
| `\|` | Passes the output of one command to another |
| `gzip` | Compresses the selected reads |
| `>` | Saves the compressed reads to a new file |

> **Note:** 100× is a convenient target for this exercise, not a universal optimal coverage for Nanopore assembly. The calculation assumes the reads originate from T7; contaminating reads would reduce the effective coverage.

### 6.4 Classifying Nanopore reads using Kraken2

We can also use [Kraken2](https://github.com/DerrickWood/kraken2), which we previously used for Illumina reads, to explore the taxonomic composition of our filtered Nanopore reads.

```bash
mkdir -p Results/T7/Kraken2/Nanopore
```

```bash
kraken2 \
  --db /shared/public/db/kraken2/standard_8gb/2024-01-12 \
  --threads 4 --gzip-compressed \
  --report Results/T7/Kraken2/Nanopore/T7_ONT.report \
  --output Results/T7/Kraken2/Nanopore/T7_ONT.output \
  Results/T7/Filtlong/T7_ONT_filtered.fastq.gz
```

:bulb: Unlike the Illumina analysis, we do not use `--paired` because the Nanopore reads are supplied as a single read file.

Examine the classification report:

```bash
head -n 20 Results/T7/Kraken2/Nanopore/T7_ONT.report
```

> **Remember:** Kraken2 classifications depend on which reference sequences are represented in the database. Unclassified reads are not necessarily poor-quality reads.

### 6.5 Creating a combined quality-control report

After completing Nanopore QC, use [MultiQC](https://multiqc.info/) to combine the supported short-read and long-read reports.

```bash
mkdir -p Results/T7/MultiQC/Combined

multiqc \
  Results/T7/SeqFu/ \
  Results/T7/fastp/ \
  Results/T7/Kraken2/ \
  Results/T7/NanoPlot/ \
  -o Results/T7/MultiQC/Combined/
```

The main output should be `Results/T7/MultiQC/Combined/multiqc_report.html`. Explore it in JupyterLab or download it to your computer. Some NanoPlot figures may need to be viewed in NanoPlot's own HTML report.

> **Note:** Only supported and recognised report formats will appear. This command has not yet been tested with the current shared environment.

---

## 7. Long-read genome assembly using Flye

Now that we have assessed and filtered our Oxford Nanopore reads, we can use them to assemble the T7 phage genome.

**What is Flye, and why have we chosen it?**

[Flye](https://github.com/mikolmogorov/Flye) is a genome assembler designed for long sequencing reads generated by technologies such as Oxford Nanopore and PacBio.

Unlike short-read assemblers, Flye uses overlaps between long reads to reconstruct genomic sequences. Long reads can span repetitive regions and other difficult-to-assemble sequences, potentially producing more continuous assemblies.

We have chosen Flye because it is widely used for long-read assembly, supports Nanopore data and generates an **assembly graph** that we can explore using Bandage.

**Step 1 — Install Flye**

First, return to your workspace:

```bash
cd "$WSUSER"
```

Create a new Conda environment containing Flye:

```bash
conda create -n flye -c conda-forge -c bioconda flye
```

Activate the environment:

```bash
conda activate flye
```

Check the installation:

```bash
flye --version
```

**Step 2 — Assemble our T7 Nanopore reads**

Create a directory to store the assembly results:

```bash
mkdir -p Results/T7/Assemblies
```

Run Flye on the filtered Nanopore reads:

```bash
time flye \
  --nano-raw Results/T7/Filtlong/T7_ONT_filtered.fastq.gz \
  --genome-size 40k \
  --threads 4 \
  --out-dir Results/T7/Assemblies/T7_flye
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `flye` | Runs the long-read genome assembler |
| `--nano-raw` | Specifies regular or older, higher-error Nanopore reads |
| `--genome-size 40k` | Provides the approximate T7 genome size (40,000 bp) |
| `--threads 4` | Uses four CPU threads |
| `--out-dir` | Specifies where the assembly results will be saved |

> **Note:** For newer high-accuracy Nanopore reads, Flye recommends `--nano-hq` instead of `--nano-raw`. The appropriate setting depends on the sequencing chemistry and basecalling method. The `--genome-size` parameter is optional in recent Flye versions, but we include it here to illustrate the expected genome size.

**Step 3 — Examine the assembly results**

Once Flye has finished, explore the output directory:

```bash
ls -lh Results/T7/Assemblies/T7_flye/
```

Flye produces several important files:

| Output file | Description |
|---|---|
| `assembly.fasta` | The assembled genome sequences (contigs) |
| `assembly_graph.gfa` | The assembly graph, showing connections between sequence segments |
| `assembly_info.txt` | Information about assembled contigs, including length and estimated coverage |
| `flye.log` | Log file describing the assembly process |

Examine the assembly information:

```bash
cat Results/T7/Assemblies/T7_flye/assembly_info.txt
```

**Step 4 — Examine the assembly using SeqFu**

We can use SeqFu, introduced earlier in the workshop, to examine the assembled contigs.

Activate our quality-control environment:

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

Run SeqFu:

```bash
seqfu stats -n --gc \
  Results/T7/Assemblies/T7_flye/assembly.fasta
```

### 💡 Optional exercise — Visualising the Flye assembly graph

Flye generates an assembly graph that can be explored using [Bandage](https://rrwick.github.io/Bandage/).

Locate the graph file:

```bash
ls -lh Results/T7/Assemblies/T7_flye/assembly_graph.gfa
```

Download the `.gfa` file from CLIMB and open it in Bandage on your local computer.

Compare the long-read assembly graph with the short-read assembly.

> **Remember:** A single contig does not necessarily mean that the genome is complete or error-free. Assembly structure, sequence accuracy and genome termini may require further investigation.

### 🧠 Optional advanced reading — Other assemblers and polishing

Flye is not the only tool available for long-read assembly. Other assemblers include [Canu](https://github.com/marbl/canu), [Raven](https://github.com/lbcb-sci/raven) and [wtdbg2](https://github.com/ruanjue/wtdbg2).

[Trycycler](https://github.com/rrwick/Trycycler) is another approach that combines multiple long-read assemblies to generate a consensus assembly. It was primarily developed for bacterial genomes and involves additional manual steps.

**What is genome polishing?**

Even after assembly, the consensus sequence may contain errors, such as incorrect bases, insertions or deletions.

**Genome polishing** uses sequencing reads to identify and correct potential errors in the assembled sequence.

Examples include:

- [Medaka](https://github.com/nanoporetech/medaka) — Uses Oxford Nanopore reads to improve assembly consensus accuracy.
- [Polypolish](https://github.com/rrwick/Polypolish) — Uses Illumina short reads for assembly polishing.
- [Pypolca](https://github.com/gbouras13/pypolca) — Another tool for correcting assemblies using short-read data.

Short-read polishing is appropriate when the Illumina and Nanopore reads originate from the same biological sample or sufficiently equivalent genome population.

These approaches are not required for our main workshop, but they are useful to explore when working with more complex genomes or preparing high-quality genome assemblies.


### 💡 Optional exercise — Comparing Flye with the T7 reference

We previously introduced [minimap2](https://github.com/lh3/minimap2) to compare our Shovill short-read assembly against the published T7 reference genome.

We can now use the **same approach for our Flye long-read assembly** to investigate sequence similarity, reference coverage and genome orientation.

The reference sequence and alignment settings remain the same; only the input assembly and output filename change.

First, return to your workspace and activate the minimap2 environment:

```bash
cd "$WSUSER"
conda activate /shared/team/users/arezoo/conda/alignment_env
```

Align the Flye assembly to the T7 reference:

```bash
minimap2 -x asm5 -c \
  INPUT/References/T7_NC_001604.1.fasta \
  Results/T7/Assemblies/T7_flye/assembly.fasta \
  > Results/T7/Assemblies/T7_flye_vs_reference.paf
```
Check the alignment output
```bash
ls -lh Results/T7/Assemblies/T7_flye_vs_reference.paf
```
Examine the alignment:

```bash
cut -f 1-12 Results/T7/Assemblies/T7_flye_vs_reference.paf
```
> **Remember:** Reference alignment provides evidence of sequence similarity and coverage, but does not independently confirm the physical genome ends or the absence of assembly errors.

---



## 8. Hybrid genome assembly using Unicycler

So far, we have assembled our T7 genome using **Illumina short reads (Shovill)** and **Oxford Nanopore long reads (Flye)** separately.

Now, we will combine both sequencing datasets to perform a **hybrid assembly**.

**What is hybrid assembly, and why do we use it?**

Hybrid assembly combines the advantages of both sequencing technologies:

- **Illumina short reads:** Generally provide high base-level accuracy.
- **Nanopore long reads:** Can span repetitive regions and help resolve connections between assembled sequences.

Together, these reads can improve assembly continuity and sequence accuracy.

**What is Unicycler?**

[Unicycler](https://github.com/rrwick/Unicycler) is a genome assembly pipeline that combines short and long sequencing reads. It first builds an assembly graph using short reads and then uses long reads to help resolve connections and ambiguities.

Although Unicycler was primarily developed for bacterial genomes, we can also explore its performance on our **T7 phage genome (~40 kb)**.

**Step 1 — Install Unicycler**

First, return to your workspace:

```bash
cd "$WSUSER"
```

Create a new environment containing Unicycler:

```bash 
conda create -n unicycler -c conda-forge -c bioconda unicycler
```

Activate the environment:

```bash 
conda activate unicycler
```

Check the installation:

```bash 
unicycler --version
```

**Step 2 — Run the hybrid assembly**

We will use our trimmed Illumina paired-end reads and filtered Nanopore reads as inputs.

Create the assembly output directory:

```bash
mkdir -p Results/T7/Assemblies
```

Run Unicycler:

```bash
unicycler \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -l Results/T7/Filtlong/T7_ONT_filtered.fastq.gz \
  --out Results/T7/Assemblies/T7_unicycler \
  --threads 4 \
  --linear_seqs 1
```

**What do the commands and options mean?**

| Command or option | Explanation |
|---|---|
| `unicycler` | Runs the hybrid genome assembly pipeline |
| `-1` | Specifies the Illumina forward reads (R1) |
| `-2` | Specifies the Illumina reverse reads (R2) |
| `-l` | Specifies the Nanopore long reads |
| `--out` | Specifies the output directory |
| `--threads 4` | Uses four CPU threads |
| `--linear_seqs 1` | Indicates that we expect one linear sequence |

> **Note:** The `--linear_seqs 1` parameter reflects the linear T7 genome. It does not independently verify the physical genome ends. Unicycler was designed primarily for bacterial assemblies, so its output should be assessed carefully when applied to phages.

**Step 3 — Examine the assembly results**

Once Unicycler has completed, list the output files:

```bash 
ls -lh Results/T7/Assemblies/T7_unicycler/
```

The main output files include:

| Output file | Description |
|---|---|
| `assembly.fasta` | Assembled genome sequences |
| `assembly.gfa` | Assembly graph showing connections between sequences |
| `unicycler.log` | Information about the assembly process |

**Step 4 — Examine the assembly using SeqFu**

Activate the quality-control environment:

```bash 
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

Examine the assembled sequences:

```bash 
seqfu stats -n --gc \
  Results/T7/Assemblies/T7_unicycler/assembly.fasta
```

### 💡 Optional exercise — Visualising the hybrid assembly graph

Using Seqfu and Bandage again!

---

### 🧠 Optional advanced exercise — Automated assembly using Hybracter

**Can we combine all these steps into one workflow?**

Yes! Rather than running quality control, genome assembly and polishing separately, we can use automated bioinformatics pipelines.

[Hybracter](https://github.com/gbouras13/hybracter) is a genome assembly pipeline designed primarily for bacterial isolates. It integrates short- and long-read processing, genome assembly, polishing and quality assessment into an automated workflow.

**Why might we use Hybracter?**

Automated pipelines help simplify complex analyses, improve reproducibility and make it easier to process multiple samples using consistent settings.

**Step 1 — Install Hybracter**

Create a new Conda environment:

```bash
conda create -n hybracterENV -c conda-forge -c bioconda hybracter
```

Activate the environment:

```bash
conda activate hybracterENV
```

Install the required databases:

```bash
hybracter install
```

> **Note:** Hybracter requires additional databases and software dependencies. The installation may require substantial storage and internet access.

**Step 2 — Explore the hybrid assembly command**

Hybracter uses the `hybrid-single` command to process one sample containing both Illumina and Nanopore sequencing reads.

For example, the command structure is:

```bash
hybracter hybrid-single \
  -1 Results/T7/fastp/T7_trimmed_R1.fastq.gz \
  -2 Results/T7/fastp/T7_trimmed_R2.fastq.gz \
  -l Results/T7/Filtlong/T7_ONT_filtered.fastq.gz \
  -s T7 \
  -c 40000 \
  -o Results/T7/Assemblies/T7_hybracter \
  -t 4
```

**What do the commands and options mean?**

| Option | Explanation |
|---|---|
| `hybracter hybrid-single` | Runs hybrid assembly for one sample |
| `-1` and `-2` | Illumina paired-end reads |
| `-l` | Oxford Nanopore long reads |
| `-s T7` | Sample name |
| `-c 40000` | Approximate minimum chromosome length in base pairs |
| `-o` | Output directory |
| `-t 4` | Uses four CPU threads |

> **Important:** Hybracter was designed for bacterial genomes, and the example above has not been validated for T7. Its bacterial genome-size, completeness and reorientation assumptions may not be suitable for a small, linear phage genome. Therefore, this command is provided to illustrate an automated workflow rather than as a recommended T7 assembly method.

For a ready-made introduction, you can also explore the [Hybracter Google Colab notebook](https://colab.research.google.com/github/gbouras13/hybracter/blob/main/run_hybracter.ipynb).


## 9. 🧠 Comparing our three T7 genome assemblies

We have now assembled the T7 genome using three different approaches:

| Assembly approach | Tool | Sequencing data |
|---|---|---|
| Short-read assembly | Shovill | Illumina paired-end reads |
| Long-read assembly | Flye | Oxford Nanopore reads |
| Hybrid assembly | Unicycler | Illumina + Nanopore reads |

**Discussion questions:**

1. Which assembly produced the fewest contigs?
2. How do the assembly lengths compare?
3. What are the advantages and limitations of each approach?
4. Which assembly would you select for further analysis, and why?

> **Key point:** The best assembly is not necessarily the one with the fewest contigs. We should also consider sequence accuracy, expected genome size, assembly structure and supporting evidence.


## 10. Extracting the T7 phage genome

### 10.1 Extracting our T7 phage candidate using SeqFu

First examine the Shovill contigs to identify the T7 candidate. In the example below, we use `contig00001`; substitute the identifier from your own assembly if it differs.

```bash
grep "^>" Results/T7/Assemblies/T7_shovill/contigs.fa
```

We will use [SeqFu](https://github.com/telatin/seqfu2), a tool for manipulating FASTA and FASTQ files, to extract this contig into a separate FASTA file.

**Why do we do this?**

Extracting our candidate allows us to focus subsequent analyses on the putative T7 genome while keeping the original multi-contig assembly unchanged.

**Step 1 — Activate the SeqFu environment**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

**Step 2 — Create a list containing the contig identifier**

```bash
printf 'contig00001\n' > Results/T7/Assemblies/T7_shovill/phage_contig_name.txt
```

Check the contents:

```bash
cat Results/T7/Assemblies/T7_shovill/phage_contig_name.txt
```

**Step 3 — Extract the selected contig**

```bash
seqfu list \
  Results/T7/Assemblies/T7_shovill/phage_contig_name.txt \
  Results/T7/Assemblies/T7_shovill/contigs.fa \
  > Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta
```

**Step 4 — Check the extracted sequence**

```bash
seqfu stats -n --gc \
  Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta
```

If you selected the correct contig identifier, you should obtain a single FASTA sequence. Check its length and identity rather than assuming a specific assembly length.

**What do the commands mean?**

| Command | Explanation |
|---|---|
| `printf` | Writes the contig identifier into a text file |
| `cat` | Displays the contents of a file |
| `seqfu list` | Extracts sequences matching identifiers in a supplied list |
| `>` | Saves the extracted sequence into a new file |
| `seqfu stats -n --gc` | Displays sequence statistics, including length and GC content |

> **Important:** We should not identify a phage contig based on sequence length alone. Taxonomic evidence, reference alignment and assembly characteristics should also be considered.

#### Optional — Rename the FASTA sequence

FASTA sequences begin with a header line starting with `>`, followed by the sequence identifier.

We can rename our extracted sequence to make it easier to recognise in subsequent analyses, without changing its DNA sequence.

```bash
sed '1c\>T7_phage_student original_contig=contig00001' \
  Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta \
  > Results/T7/Assemblies/T7_shovill/T7_phage_student_named.fasta
```

Check the new FASTA header:

```bash
grep '^>' Results/T7/Assemblies/T7_shovill/T7_phage_student_named.fasta
```

Expected output:

```text
>T7_phage_student original_contig=contig00001
```

The original contig identifier is retained in the header description for traceability.

> **Remember:** Renaming a FASTA header changes only the sequence identifier, not the nucleotide sequence.

### 10.2 Extracting a contig from the hybrid assembly (if needed)

Our genome assemblies may contain more than one contig. Before proceeding with downstream analyses, we need to identify which contig corresponds to our T7 phage genome.

We previously used [SeqFu](https://github.com/telatin/seqfu2) to extract a selected contig from the Shovill assembly. We can apply the same approach to our hybrid assembly if necessary.

First, activate the SeqFu environment:

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

Check the assembled sequences:

```bash
seqfu stats -n --gc \
  Results/T7/Assemblies/T7_unicycler/assembly.fasta
```

If multiple contigs are present, identify the candidate phage contig and create a text file containing its sequence identifier:

```bash
# Replace the example identifier with your chosen contig name
echo "my_phage_contig" > Results/T7/Assemblies/T7_unicycler/phage_contig_name.txt
```

Extract the selected contig:

```bash
seqfu list \
  Results/T7/Assemblies/T7_unicycler/phage_contig_name.txt \
  Results/T7/Assemblies/T7_unicycler/assembly.fasta \
  > Results/T7/Assemblies/T7_unicycler/T7_phage_candidate.fasta
```

Check the extracted sequence:

```bash
seqfu stats -n --gc \
  Results/T7/Assemblies/T7_unicycler/T7_phage_candidate.fasta
```

> **Important:** Do not select a contig based on length alone. Consider its sequence identity, reference alignment and other supporting evidence. Keep the original assembly unchanged.

---

### 🧠 Optional advanced exercise — Exploring DNA strand orientation

A DNA sequence may align to a reference genome in the opposite orientation. We can use [SeqFu](https://github.com/telatin/seqfu2) to generate its **reverse complement** and explore how strand orientation affects sequence alignment.

```bash
# Activate the SeqFu environment
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env

# Generate the reverse complement
seqfu rc \
  Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta \
  > Results/T7/Assemblies/T7_shovill/T7_phage_reverse_complement.fasta
```

The `seqfu rc` command reverses the DNA sequence and replaces each nucleotide with its complementary base (A ↔ T, C ↔ G), without changing the sequence length.

**Question:** Does reverse-complementing a DNA sequence change its biological identity or simply how the sequence is represented?

> **Note:** The original FASTA file remains unchanged. The reverse-complemented sequence is saved as a separate file.

---

## 11. 🧠 Optional advanced analysis — Genome orientation and termini

After assembling and extracting our T7 phage genome, we can investigate how the genome is oriented and where its physical DNA ends might be located.

These exercises are optional and introduce three tools:

- **[DNAapler](https://github.com/gbouras13/dnaapler)** — Standardises genome orientation using a conserved gene.
- **[PhageTerm](https://github.com/avilella/phageterm)** — Investigates phage DNA termini and packaging mechanisms using sequencing reads.
- **[SeqFu](https://github.com/telatin/seqfu2)** — Allows us to reverse-complement or change the starting position of a sequence.

### 11.1 🧠 Exploring genome orientation using DNAapler

**What is DNAapler, and why do we use it?**

DNAapler is a tool for reorienting assembled microbial genomes. In its phage mode, it identifies the **terminase large subunit (TerL)** and attempts to place this gene at the beginning of the sequence.

This can help standardise genome sequences for comparison and annotation.

#### Step 1 — Activate DNAapler

DNAapler is already installed on CLIMB. Activate the existing Conda environment:

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

Check that DNAapler is available:

```bash
dnaapler --version
```

Run DNAapler on our extracted T7 candidate:

```bash
dnaapler phage \
  -i Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta \
  -o Results/T7/DNAapler \
  -p T7 \
  -t 4
```

Examine the output:

```bash
ls -lh Results/T7/DNAapler/
```

> **Important:** DNAapler identifies a gene-based starting position. It does not determine the physical DNA termini. For linear phages such as T7, reorientation may create an artificial junction, so retain the original sequence.


### 11.2 🧠 Investigating phage termini using PhageTerm

[PhageTerm](https://pubmed.ncbi.nlm.nih.gov/28811656/) analyses sequencing read-start positions and coverage to predict phage genome termini and DNA packaging mechanisms.

T7 has a linear double-stranded DNA genome with short direct terminal repeats (DTRs). However, genome assembly does not necessarily reveal the physical ends of the phage genome.


**1. Activate PhageTerm**

PhageTerm requires Python 2. A prepared environment and the PhageTerm script are available on CLIMB.

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/phageterm
```

Set the path to the existing PhageTerm script:

```bash
export PHAGETERM="/shared/team/users/arezoo/Tools/PhageTerm/phageterm-1.0.12/PhageTerm.py"
```

Check that the script is accessible:

```bash
python2 "$PHAGETERM" -h
```

**4. Run PhageTerm**

After preparing the single-contig reference and original Illumina reads:

```bash
cd "$WSUSER/Results/T7/PhageTerm"
# Find your path!

python2 "$PHAGETERM" \
  -f T7_R1.fastq \
  -p T7_R2.fastq \
  -r T7_reference.fasta \
  -c 4 -n T7
```

| Option | Explanation |
|---|---|
| `-f` / `-p` | Original forward and reverse Illumina reads |
| `-r` | Single-contig phage reference genome |
| `-c 4` | Uses four CPU cores |
| `-n T7` | Names the output files T7 |

**4. Examine the results**

PhageTerm generates a PDF report showing read-start peaks, genome coverage and predicted DNA packaging mechanisms.

In our T7 analysis, PhageTerm identified a 160 bp direct terminal repeat, consistent with the known genome structure of T7.

[T7_PhageTerm_report.pdf](https://github.com/user-attachments/files/33867107/T7_PhageTerm_report.pdf)

> **Important:** PhageTerm requires libraries prepared using suitable random-fragmentation methods. The preparation method of this dataset has not been verified, so the prediction should be interpreted cautiously. The report also flags a high proportion of unmapped reads, and its two classification methods differ.


### 11.3 🧠 Reorienting the genome based on PhageTerm results

After identifying phage genome termini using [PhageTerm](https://sourceforge.net/projects/phageterm/), we may need to adjust the orientation of our assembled sequence.

[SeqFu](https://github.com/telatin/seqfu2) provides commands to reverse-complement a sequence or change its starting position.

First, activate our quality-control environment:

```bash
cd "$WSUSER"
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

**1. Reverse-complement the sequence (if necessary)**

```bash
seqfu rc \
  Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta \
  > Results/T7/Assemblies/T7_shovill/T7_phage_RC.fasta
```

This reverses the DNA sequence and replaces each nucleotide with its complementary base (A ↔ T, C ↔ G).

**2. Change the starting position (only when biologically appropriate)**

```bash
# Replace POSITION with the chosen 1-based coordinate
seqfu rotate -i POSITION \
  Results/T7/Assemblies/T7_shovill/T7_phage_candidate.fasta \
  > Results/T7/Assemblies/T7_shovill/T7_phage_rotated_EXPERIMENTAL.fasta
```

The `rotate` command moves the selected nucleotide to the beginning of the sequence.

> **Important:** T7 has a linear genome with direct terminal repeats. Unlike circular genomes, rotating a linear genome can create an artificial junction between its physical ends. Do not rotate the T7 sequence simply to improve its reference alignment. The correct representation of its termini must be supported by additional evidence.

:bulb: Keep the original assembled sequence unchanged for comparison.

--------
--------


# Bioinformatics Tools and Conda Environments — October 2026

The following bioinformatics tools are available in the shared CLIMB Conda environments for the phage genomics workshop.

Each table provides the **tool name, installed version, and Conda environment path**.

## 1. Quality Control (QC)

**Environment:** `qc_env`

**Path:** `/shared/team/conda/evelien.mmb-dtp/qc_env`

| Tool | Version |
|---|---|
| SeqFu | 1.22.3 |
| fastp | 1.0.1 |
| Kraken2 | 2.1.6 |
| MultiQC | 1.32 |
| NanoPlot | 1.46.1 |
| Filtlong | 0.3.1 |
| BLAST | 2.17.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/qc_env
```

## 2. Short-Read Genome Assembly

**Environment:** `shovill`

**Path:** `/shared/team/conda/evelien.mmb-dtp/shovill`

| Tool | Version |
|---|---|
| Shovill | 1.1.0 |
| SPAdes | 4.0.0 |
| MEGAHIT | 1.2.9 |
| BWA | 0.7.18 |
| SAMtools | 1.21 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/shovill
```

## 3. Hybrid Genome Assembly

**Environment:** `unicycler`

**Path:** `/shared/team/conda/evelien.mmb-dtp/unicycler`

| Tool | Version |
|---|---|
| Unicycler | 0.5.1 |
| SPAdes | 4.0.0 |
| BLAST | 2.5.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/unicycler
```

## 4. Long-Read Genome Assembly

**Environment:** `flye`

**Path:** `/shared/team/conda/evelien.mmb-dtp/flye`

| Tool | Version |
|---|---|
| Flye | 2.9.5 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/flye
```

## 5. Metagenomic Assembly

**Environment:** `megahit`

**Path:** `/shared/team/conda/evelien.mmb-dtp/megahit`

| Tool | Version |
|---|---|
| MEGAHIT | 1.0.3 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/megahit
```

## 6. Viral Genome Quality Assessment

**Environment:** `checkv`

**Path:** `/shared/team/conda/evelien.mmb-dtp/checkv`

| Tool | Version |
|---|---|
| CheckV | 1.0.3 |
| BLAST | 2.16.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/checkv
```

## 7. Automated Genome Assembly

**Environment:** `hybracterENV`

**Path:** `/shared/team/conda/evelien.mmb-dtp/hybracterENV`

| Tool | Version |
|---|---|
| Hybracter | 0.11.2 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/hybracterENV
```

## 8. Sequence Alignment and File Organisation

**Environment:** `alignment_env`

**Path:** `/shared/team/users/arezoo/conda/alignment_env`

| Tool | Version |
|---|---|
| minimap2 | 2.31 |
| tree | 2.3.2 |

**Activate the environment:**

```bash
conda activate /shared/team/users/arezoo/conda/alignment_env
```

## 9. Phage Genome Orientation and Termini Analysis

### DNAapler

**Environment:** `annotation_tools`

**Path:** `/shared/team/conda/rlwesya.mmb-dtp/annotation_tools`

| Tool | Version |
|---|---|
| DNAapler | 1.4.0 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/rlwesya.mmb-dtp/annotation_tools
```

### PhageTerm

**Environment:** `phageterm`

**Path:** `/shared/team/conda/evelien.mmb-dtp/phageterm`

| Tool | Version |
|---|---|
| PhageTerm | 1.0.11 |

**Activate the environment:**

```bash
conda activate /shared/team/conda/evelien.mmb-dtp/phageterm
```

**Additional PhageTerm script:**

A separate PhageTerm 1.0.12 script is located at:

```text
/shared/team/users/arezoo/Tools/PhageTerm/phageterm-1.0.12/PhageTerm.py
```

---

## Important Notes

- **Activate the appropriate Conda environment** before running a bioinformatics tool.
- Different environments may contain different versions of the same tool (e.g., SPAdes, MEGAHIT and BLAST).
- Shared Conda environments are provided for the workshop. or **October 2026**.

Copying T7_flye outputs:

```bash
cp -r /shared/team/users/arezoo/Results/T7/Assembly/T7_unicycler_AP  ./
```
---
