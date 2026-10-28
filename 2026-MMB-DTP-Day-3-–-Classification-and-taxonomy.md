## 1. Finding the Closest Relatives for Your Phage

### 1.1 Using taxMyPhage

As a first step, investigate whether the assembled phage belongs to a recognised species or genus using [taxMyPhage](https://github.com/amillard/tax_myPHAGE). It compares double-stranded DNA phage genomes with ICTV-classified reference genomes. 


#### Option A — Web server (if available)

1. Try the [taxMyPhage web server](https://ptax.ku.dk/).
2. Download `Results/T7/Annotation/T7_final.fasta` from your CLIMB workspace.
3. Upload the FASTA and inspect the proposed taxonomic assignment and closest references.

:bulb: If the server cannot be reached, continue with Option B. **You do not need the website to proceed.**

#### Option B — Run taxMyPhage on CLIMB (command line)

Return to your personal workspace. The input is the **same T7 FASTA used for annotation on Day 2**:

```bash
cd /shared/team/users/your_username
mkdir -p Results/T7/Classification/T7_taxmyphage
ls -lh Results/T7/Annotation/T7_final.fasta
```

Activate the trainer-tested environment and check the software:

```bash
conda activate /shared/team/users/arezoo/conda/taxmyphage
taxmyphage --help
taxmyphage run --help
```

Run the classification:

```bash
taxmyphage run \
  -i Results/T7/Annotation/T7_final.fasta \
  -o Results/T7/Classification/T7_taxmyphage \
  -p T7 \
  -t 4 \
  2>&1 | tee Results/T7/Classification/T7_taxmyphage_run.log
```

| Command/option | Explanation |
|---|---|
| `taxmyphage run` | Compares the query with classified reference phages |
| `-i` | Input genome in FASTA format |
| `-o` | Directory to save classification results |
| `-p T7` | Prefix for output and summary files |
| `-t 4` | Use four threads for the comparison |
| `2>&1` and `tee` | Display and save messages in a log (the pipe is Bash syntax) |

Check the generated files:

```bash
ls -lh Results/T7/Classification/T7_taxmyphage/
tail -n 30 Results/T7/Classification/T7_taxmyphage_run.log
```


**Questions to consider:**

❓ Which species and genus are suggested for the T7 genome?

❓ Which classified reference phages are closest?

❓ What genomic-similarity evidence supports the proposed classification?

💡 **Remember:** taxMyPhage compares against ICTV-classified references, not every sequence deposited in NCBI. A suggested classification must still be assessed critically.

### 1.2 Using NCBI Virus Sequence Searches

For a small number of genomes, [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/) is a useful web-based starting point.

Use **Search by sequence** with either the entire assembled T7 genome (nucleotide search) or an individual protein sequence. The underlying comparison uses BLAST (**B**asic **L**ocal **A**lignment **S**earch **T**ool), which finds similar sequences in a database.

💡 **Tip:** Begin with `Results/T7/Annotation/T7_final.fasta`. High **query coverage** together with high **percentage identity** suggests close relatives. For more distant relatives, conserved proteins can be more informative.

Once the search finishes, sort by `% coverage` and select a representative set of closely related genomes for download. We suggest **no more than 15 genomes** for the next exercise, to stay within typical web-server limits.

#### Tips

- Use **Refine Search** to narrow the results.
- Filter **Sequence type → RefSeq** for curated reference records.
- Use **Select Columns** to choose displayed information.
- Try **Align** or **Build phylogenetic tree** for selected NCBI sequences. Those analyses **do not automatically include your own assembled genome**.

#### Using NCBI Virus taxonomy information

Search for the genus `Teseptimavirus`, which includes bacteriophage T7. Filter nucleotide results for **complete genomes** or **RefSeq records**.

**Questions to consider:**

❓ How many sequences are available for this genus?

❓ How many are complete genomes or RefSeq records?

❓ Why is the count of deposited sequences different from the count of recognised species?


💡 **Remember:** An NCBI sequence record is not the same as an officially recognised ICTV taxon. Multiple isolates can belong to one species.

### 1.3 Using ViPTree to Find Closest Relatives

[ViPTree](https://www.genome.jp/viptree/upload) (Viral Proteomic Tree) compares viral genomes using **genome-wide sequence similarities** calculated from tBLASTx comparisons. Unlike nucleotide BLAST, tBLASTx compares translated nucleotide sequences, which can reveal similarities between more divergent viruses. ViPTree places query genomes alongside reference viruses in a **proteomic tree**.

#### Try it yourself!

1. Open the [ViPTree web server](https://www.genome.jp/viptree/upload).
2. Upload your T7 genome: `Results/T7/Annotation/T7_final.fasta`.
3. Choose **With references**, using the appropriate **prokaryotic dsDNA virus** reference dataset.
4. Submit the analysis and locate your T7 genome in the resulting tree.
5. Compare its position with your findings from NCBI Virus and taxMyPhage (if available).

#### Guided example — How to interpret ViPTree

Before interpreting your own results, explore the [official ViPTree example session containing T7](https://www.genome.jp/viptree/u/SessionExampleViPTree). This completed session contains **T7 (`NC_001604`) and two other phage genomes**, so you can practise without waiting for a new analysis. Consult the [ViPTree documentation](https://www.genome.jp/viptree/document) if you need help navigating the viewer.

**1. Examine the proteomic tree**

1. On the example session page, open **Browse proteomic tree → related genomes → Rectangular tree**.
2. Locate T7 (`NC_001604`) and identify the reference viruses connected by nearby branching nodes.
3. Follow the **branching pattern**, not just which names appear next to one another: closely positioned labels are not necessarily the closest relatives.
4. Explore the circular layout and the branch-length display options, if available. Changing the layout or scale changes the appearance, **not the inferred tree topology**.

**2. Inspect the genomic alignment**

1. From the tree, select an internal node linking a small set of related genomes to open their genomic alignment, or use the genome selection controls described in the ViPTree documentation.
2. Identify coloured regions connecting genomes: these indicate sequence similarity detected by tBLASTx.
3. Compare the order and orientation of aligned regions. Are the genomes broadly collinear, or do they contain rearrangements or distinct regions?

**3. Compare genomic similarity scores**

1. Return to the session page and select **Browse table → table of viruses with similarity scores**.
2. Examine the **genomic similarity score (`S_G`)** for T7 and its relatives.
3. Higher similarity scores support closer overall genomic resemblance, but **`S_G` is not the same as percentage nucleotide identity** and should not be compared directly with VIRIDIC percentages.

**Questions to consider:**

❓ Which viruses group most closely with T7 in the proteomic tree?

❓ Do the genomic similarity scores agree with the tree?

❓ Which regions appear conserved in the genomic alignment?

❓ Are these findings consistent with nucleotide BLAST and taxMyPhage?

💡 **Remember:** ViPTree helps investigate genome-wide relationships. A proteomic tree or similarity score alone **does not establish an official ICTV taxonomic assignment**.

---

## 2. Assessment of Intergenomic Similarity

Intergenomic nucleotide similarity is one criterion used to delineate bacteriophage species and genera. In this exercise we use [VIRIDIC](https://rhea.icbm.uni-oldenburg.de/VIRIDIC/) (*Virus Intergenomic Distance Calculator*), developed by Cristina Moraru and colleagues.

VIRIDIC uses BLASTn-based comparisons to estimate pairwise genomic similarities. For many tailed phages, **95% similarity** is used as a species-level guideline and **70%** as a genus-level guideline; however, these are **not universal thresholds** and the relevant ICTV criteria take precedence.

### 2.1 Preparing the Genomes for VIRIDIC

Ensure you are in your own workspace and create the classification folder:

```bash
cd /shared/team/users/your_username
mkdir -p Results/T7/Classification
```

Check the T7 genome copied into the annotation directory on Day 2:

```bash
ls -lh Results/T7/Annotation/T7_final.fasta
```

Download your chosen T7-related reference genomes from **NCBI Virus** as a multi-FASTA file (preferably **no more than 20 representative genomes**). Upload it through the JupyterLab file browser to:

`Results/T7/Classification/`

NCBI may call the downloaded file `sequences.fasta`. If so, rename it from your workspace:

```bash
mv Results/T7/Classification/sequences.fasta \
  Results/T7/Classification/T7_relatives.fasta
```

If you have already renamed your upload, skip the `mv` command. Confirm the expected file exists:

```bash
ls -lh Results/T7/Classification/T7_relatives.fasta
```

❗ **Important:** Include your **own assembled T7 genome** in the VIRIDIC submission. Combine it with the downloaded references:

```bash
cat Results/T7/Annotation/T7_final.fasta \
  Results/T7/Classification/T7_relatives.fasta \
  > Results/T7/Classification/T7_viridic.fasta
```

The `cat` command joins files without changing the originals. Inspect the sequence count and identifiers:

```bash
grep -c '^>' Results/T7/Classification/T7_viridic.fasta
grep '^>' Results/T7/Classification/T7_viridic.fasta
```

The count should equal the reference sequences **plus one** (your assembly). Check for duplicate FASTA identifiers:

```bash
grep '^>' Results/T7/Classification/T7_viridic.fasta \
  | cut -d ' ' -f 1 | sort | uniq -d
```

If identifiers are printed, resolve duplicates before submission.

### 2.2 Running VIRIDIC

1. Open the [VIRIDIC web server](https://rhea.icbm.uni-oldenburg.de/VIRIDIC/).
2. Create a project.
3. Upload `Results/T7/Classification/T7_viridic.fasta`.
4. Confirm that all sequences are accepted.
5. Run the comparison and explore the matrix and visualisations.

### 2.3 Interpreting the VIRIDIC Results

Higher similarity generally indicates more closely related genomes. If the server is busy, consult the precomputed T7 example in the [original Day 3 workshop repository](https://github.com/quadram-institute-bioscience/phage-annotation-workshop/tree/main/day_3).

**Questions to consider:**

❓ Which reference genome is most similar to your T7 assembly?

❓ Where do approximate species and genus boundaries appear?

❓ Are the VIRIDIC results consistent with taxMyPhage and NCBI Virus?

❓ Why does the choice of references matter?


💡 **Remember:** Genomic similarity supports classification, but interpretation also depends on current ICTV taxonomy and additional biological/genomic evidence.

---

## 3. Preparing the Phylogenetic Analysis Environment

**New to phylogenetics?** Before constructing your tree, review the [EMBL-EBI guide to interpreting relatedness](https://www.ebi.ac.uk/training/online/courses/introduction-to-phylogenetics/what-is-a-phylogeny/interpreting-patterns-of-relatedness/). The [Khan Academy guide to phylogenetic trees](https://www.khanacademy.org/science/biology/her/tree-of-life/a/phylogenetic-trees) provides an additional introduction. Focus on **nodes, branches, common ancestry and rooting**. These concepts will help you interpret both the ViPTree example and your own marker-gene tree.

The next exercise uses these three tools:

| Tool | Purpose |
|---|---|
| [MAFFT](https://mafft.cbrc.jp/alignment/software/) | Multiple sequence alignment |
| [TrimAl](https://trimal.readthedocs.io/) | Trimming potentially unreliable alignment regions |
| [IQ-TREE](https://iqtree.github.io/) | Maximum-likelihood phylogenetic analysis and branch-support assessment |

These programs are preinstalled in a CLIMB Conda environment. Activate it:

```bash
conda activate /shared/team/users/arezoo/conda/taxon
```

Check the tools:

```bash
mafft --version
trimal -h
iqtree --version
```

The trainer-tested environment contained **MAFFT v7.526**, **TrimAl v1.5.rev1**, and **IQ-TREE v3.1.4**. Confirm that this environment is accessible to students; if not, the workshop organiser needs to provide a shared, readable environment path.

💡 **Note:** Conda environment paths are software locations, **not input/output data paths**. The `taxon` environment shown is currently in the trainer’s workspace; it needs to be shared or replaced with a workshop-wide path before students can rely on it. If you open another terminal or `tmux` session, reactivate the environment there.

---

## 4. Building a Marker Gene Tree

Here we will collect T7-related DNA polymerase proteins, extract the polymerase predicted from our own T7 assembly, align homologues with MAFFT, trim the alignment with TrimAl, and infer a maximum-likelihood tree with IQ-TREE. We will view the tree in iTOL in Section 6.

### 4.1 Collecting Conserved Genes with NCBI Virus

#### Search by name

1. Open [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/).
2. Search **Taxonomy** for `Teseptimavirus` (taxid: `110456`).
3. Select the **Protein** tab.
4. Under **Refine Results → Genome Organization → Has Proteins**, search for **DNA polymerase I**.
5. Select **10–15 representative protein sequences**.
6. Download the protein sequences as FASTA.

The tested exercise used 15 reference polymerase proteins, including proteins from *Escherichia*, *Yersinia*, and *Salmonella* phages.

💡 **Tip:** Prefer a representative set over many nearly identical isolates.

#### Search by sequence

Alternatively, search NCBI Virus using an annotated marker protein. Marker choice depends on the phage group: consult [ICTV Taxonomy](https://ictv.global/taxonomy), [ICTV Reports](https://ictv.global/report), and relevant publications. Examples include **TerL**, **major capsid protein**, and **DNA polymerase**, when appropriate homologues exist.

Keep the dataset manageable (preferably **fewer than 50 sequences**), and include a suitable outgroup where possible. **All marker sequences must be homologous and alignable.**

### 4.2 Practical Exercise — Preparing Our T7 DNA Polymerase Dataset

#### Step 1 — Identify the T7 DNA polymerase

Return to your workspace:

```bash
cd /shared/team/users/your_username
mkdir -p Results/T7/Classification
```

Search the **Day 2 Prodigal-based** Pharokka annotation table:

```bash
grep -i 'DNA polymerase' \
  Results/T7/Annotation/T7_Pharokka/T7_cds_final_merged_output.tsv
```

In the tested T7 annotation, the polymerase was:

`DNA polymerase I` (record the CDS identifier shown in your own results; this is not necessarily the same for every student)

Protein sequences from the **Prodigal** annotation used on Day 2 are stored in:

`Results/T7/Annotation/T7_Pharokka/prodigal.faa`

Confirm the file and inspect its FASTA identifiers:

```bash
ls -lh Results/T7/Annotation/T7_Pharokka/prodigal.faa
grep '^>' Results/T7/Annotation/T7_Pharokka/prodigal.faa | head
```

> **Important:** If you annotated with PHANOTATE instead of Prodigal, its file is `phanotate.faa`; do not mix identifiers or protein files from different prediction runs.

#### Step 2 — Extract your DNA polymerase sequence

First, **find the identifier in your own Pharokka output**. The CDS identifier depends on the annotation run. In the command below, replace `YOUR_CDS_ID` with the identifier corresponding to DNA polymerase I (without the leading `>`).

```bash
awk '
  /^>/ {
    keep = ($1 == ">YOUR_CDS_ID")
  }
  keep {print}
' Results/T7/Annotation/T7_Pharokka/prodigal.faa \
  > Results/T7/Classification/T7_DNA_polymerase_query.faa
```

| Command/option | Explanation |
|---|---|
| `awk` | Processes text using patterns and actions |
| `/^>/` | Matches FASTA header lines |
| `$1` | First whitespace-separated field |
| `keep` | Retains the chosen FASTA header and sequence |
| `>` (outside `awk`) | Redirects output into a file |

Check the result:

```bash
grep '^>' Results/T7/Classification/T7_DNA_polymerase_query.faa
```

Confirm that exactly **one** protein was extracted before proceeding. The previously tested polymerase was **704 amino acids**, but the gene identifier and sequence length may differ between annotations.

```bash
grep -c '^>' Results/T7/Classification/T7_DNA_polymerase_query.faa
```

If the count is `0`, inspect the IDs in `prodigal.faa` and revise `YOUR_CDS_ID`.

#### Step 3 — Upload reference proteins to CLIMB

Use the JupyterLab file browser to upload the protein FASTA downloaded from NCBI Virus into `Results/T7/Classification/`. If its filename is `sequences.fasta`, rename it:

```bash
mv Results/T7/Classification/sequences.fasta \
  Results/T7/Classification/T7_DNA_polymerase_relatives.faa
```

If it already has the correct name, do not run `mv`. Check it:

```bash
grep -c '^>' Results/T7/Classification/T7_DNA_polymerase_relatives.faa
grep '^>' Results/T7/Classification/T7_DNA_polymerase_relatives.faa
```

Our tested download had **15 DNA polymerase reference proteins**, including `NP_041982.1` from T7.

#### Step 4 — Combine your protein with the references

```bash
cat Results/T7/Classification/T7_DNA_polymerase_query.faa \
  Results/T7/Classification/T7_DNA_polymerase_relatives.faa \
  > Results/T7/Classification/T7_DNA_polymerase.fasta
```

Check the count and unique identifiers:

```bash
grep -c '^>' Results/T7/Classification/T7_DNA_polymerase.fasta

grep '^>' Results/T7/Classification/T7_DNA_polymerase.fasta \
  | cut -d ' ' -f 1 | sort | uniq -d
```

The earlier tested dataset had **16 sequences** and no duplicated identifiers. Including T7's RefSeq polymerase is intentional, to compare it with the query predicted from our assembly; in the test they were identical across the alignment.

### 4.3 Multiple Sequence Alignment

Multiple sequence alignment (MSA) compares homologous amino acid positions. We will use [MAFFT 7](https://doi.org/10.1093/molbev/mst010).

Activate the tree-analysis environment if necessary:

```bash
conda activate /shared/team/users/arezoo/conda/taxon
```

**Stay in your workspace** (`/shared/team/users/your_username`) and use full relative file paths throughout:

```bash
mafft --auto Results/T7/Classification/T7_DNA_polymerase.fasta \
  > Results/T7/Classification/mafft_T7_DNA_polymerase.fasta
```

| Command/option | Explanation |
|---|---|
| `mafft` | Runs multiple sequence alignment |
| `--auto` | Automatically chooses an alignment method |
| `Results/T7/Classification/T7_DNA_polymerase.fasta` | Input proteins |
| `>` | Writes the alignment to the indicated file |

In the tested analysis, **16 proteins** aligned over **728 amino acid positions**, using L-INS-i.

### 4.4 Checking the MSA

```bash
less Results/T7/Classification/mafft_T7_DNA_polymerase.fasta
```

Press `Q` to exit. Alternatively, download and inspect the alignment in [UGENE](https://ugene.net/) or [SeaView](https://doua.prabi.fr/software/seaview). Look for unusual insertions, missing regions, or excessive gaps; if needed, curate the input proteins and realign.

### 4.5 Trimming the Alignment

TrimAl can remove selected gappy or less reliable columns:

```bash
trimal \
  -in Results/T7/Classification/mafft_T7_DNA_polymerase.fasta \
  -out Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta \
  -gappyout
```

| Command/option | Explanation |
|---|---|
| `trimal` | Runs the alignment trimming tool |
| `-in` | Input alignment |
| `-out` | Trimmed alignment output |
| `-gappyout` | Automatic gap-based column selection |

### 4.6 Checking the Trimmed MSA

Confirm the sequence count:

```bash
grep -c '^>' Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta
```

Compare sequence identity before and after trimming:

```bash
trimal -in Results/T7/Classification/mafft_T7_DNA_polymerase.fasta -sident
trimal -in Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta -sident
```

In our example, average pairwise identity changed from **97.02%** to **97.58%**, and the trimmed alignment contained **704 amino acid positions**. The query polymerase and the T7 reference `NP_041982.1` were identical across aligned positions.

💡 **Remember:** Increased percentage identity does not by itself demonstrate a better alignment. Excessive trimming may remove informative sites.

### 4.7 Tree Building

We will use [IQ-TREE](https://iqtree.github.io/) to infer a maximum-likelihood phylogenetic tree, select a substitution model, and estimate branch support.

```bash
iqtree \
  -s Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta \
  -m MFP \
  -B 1000 \
  -alrt 1000 \
  -T 4
```

| Command/option | Explanation |
|---|---|
| `iqtree` | Runs IQ-TREE |
| `-s` | Input alignment |
| `-m MFP` | ModelFinder Plus substitution-model selection |
| `-B 1000` | 1,000 ultrafast bootstrap replicates |
| `-alrt 1000` | 1,000 SH-aLRT replicates |
| `-T 4` | Uses four CPU threads |

Important output files are created **next to the input alignment** in `Results/T7/Classification/`:

| Extension | Meaning |
|---|---|
| `.iqtree` | Detailed analysis and model report |
| `.log` | Run log |
| `.treefile` | Inferred maximum-likelihood tree |
| `.contree` | Consensus tree with support information |
| `.mldist` | Estimated evolutionary distances |

Review the report:

```bash
grep -E 'Input data|Best-fit model|Model of substitution' \
  Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta.iqtree
```

In our example, the output was:

```text
Input data: 16 sequences with 704 amino-acid sites
Best-fit model according to BIC: JTTDCMUT+G4
Model of substitution: JTTDCMUT+G4
```

`JTTDCMUT+G4` models amino acid substitutions and variation in substitution rates among sites. SH-aLRT and ultrafast bootstrap values help assess support for inferred branches, but do not guarantee correctness.

---

## 5. Investigating Your Tree with iTOL

The [Interactive Tree of Life (iTOL)](https://itol.embl.de/) can be used to visualise and annotate phylogenetic trees.

1. Open [iTOL](https://itol.embl.de/).
2. In JupyterLab, find one of the tree files:
   - `Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta.treefile`
   - `Results/T7/Classification/mafft_gappyout_T7_DNA_polymerase.fasta.contree`
3. Download the tree file from CLIMB and upload it to iTOL.
4. Explore layouts, leaf labels, branch support, and rooting.

**Questions to consider:**

❓ Which phages form closely related groups?

❓ Which inferred branches are well supported?

❓ Does changing the *layout* change the inferred relationships?

❓ Is there a suitable outgroup for rooting?


💡 **Remember:** Adjacent leaf labels are not necessarily nearest relatives. Interpret shared ancestry from branch connections; for scaled trees, branch lengths reflect estimated change. Layout changes do not alter topology, but rooting affects evolutionary interpretation.

### Optional advanced challenge — Add an outgroup

The reference dataset uses closely related *Teseptimavirus* DNA polymerases without a designated outgroup. Find an alignable polymerase from a more distant, related phage genus, rerun MAFFT → TrimAl → IQ-TREE, and compare rooted and unrooted views in iTOL.

---

