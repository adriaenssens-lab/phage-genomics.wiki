
## 1. Finding the Closest Relatives for Your Phage

### 1.1 Using taxMyPhage

As a first step, investigate whether your phage belongs to an existing species or genus using [taxMyPhage](https://phagecompass.ku.dk/). A command-line version is available on [GitHub](https://github.com/amillard/tax_myPHAGE).

taxMyPhage compares double-stranded DNA bacteriophage genomes with reference genomes classified by the International Committee on Taxonomy of Viruses (ICTV). The web server provides genomic-similarity evidence to help investigate the relationship between your phage and classified relatives.

#### Try it yourself!

1. Open the [taxMyPhage website](https://globeapp.ku.dk/sws/taxmyphage/).
2. Locate the assembly in your CLIMB workspace: `Results/T7/Assemblies/T7_shovill/T7_final.fasta`.
3. Upload the FASTA file and run the analysis.
4. Examine the proposed classification and supporting results.

**Questions to consider:**

❓ Which species and genus are suggested for the T7 genome?

❓ Which classified reference phages are closest?

❓ What genomic-similarity evidence supports the assignment?


💡 **Remember:** taxMyPhage compares against ICTV-classified references, not necessarily every phage sequence deposited in NCBI.

### 1.2 Using NCBI Virus Sequence Searches

For a small number of genomes, [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/) is a useful web-based starting point.

Use **Search by sequence** with either the entire assembled T7 genome (nucleotide search) or an individual protein sequence. The underlying comparison uses BLAST (**B**asic **L**ocal **A**lignment **S**earch **T**ool), which finds similar sequences in a database.

💡 **Tip:** Begin with `Results/T7/Assemblies/T7_shovill/T7_final.fasta`. High **query coverage** together with high **percentage identity** suggests close relatives. For more distant relatives, conserved proteins can be more informative.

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

If nucleotide searches reveal few close matches, submit your assembled genome to [ViPTree](https://www.genome.jp/viptree/upload). ViPTree compares predicted viral proteins and places genomes into a reference-based proteomic tree. This can reveal relationships that are less obvious from nucleotide comparisons alone.

#### Try it yourself!

1. Open the [ViPTree web server](https://www.genome.jp/viptree/upload).
2. Upload `Results/T7/Assemblies/T7_shovill/T7_final.fasta`.
3. Run the analysis and inspect the position of your phage.

**Questions to consider:**

❓ Which phages lie closest to your T7 genome?

❓ Are these relationships consistent with BLAST and taxMyPhage?

❓ What broader taxonomic group includes T7?


💡 **Remember:** A proteomic tree informs evolutionary relationships; topology alone does not establish an official taxonomic assignment.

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

Check your Day 1/2 assembly:

```bash
ls -lh Results/T7/Assemblies/T7_shovill/T7_final.fasta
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
cat Results/T7/Assemblies/T7_shovill/T7_final.fasta \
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

The tested environment contains **MAFFT v7.526**, **TrimAl v1.5.rev1**, and **IQ-TREE v3.1.4**.

💡 **Note:** Conda environment paths are software locations, **not input/output data paths**, so the `taxon` environment retains its absolute installation path. If you open another terminal or `tmux` session, reactivate the environment there.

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

Search the Pharokka annotation table:

```bash
grep -i 'DNA polymerase' \
  Results/T7/Annotation/T7_Pharokka/T7_cds_final_merged_output.tsv
```

In the tested T7 annotation, the polymerase was:

`BLWEMVFB_CDS_0015 — DNA polymerase I`

Protein sequences are stored in:

`Results/T7/Annotation/T7_Pharokka/phanotate.faa`

#### Step 2 — Extract your DNA polymerase sequence

First, **confirm the identifier in your own Pharokka result**. If it differs, replace `BLWEMVFB_CDS_0015` below with your actual CDS identifier.

```bash
awk '
  /^>/ {
    keep = ($1 == ">BLWEMVFB_CDS_0015")
  }
  keep {print}
' Results/T7/Annotation/T7_Pharokka/phanotate.faa \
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

The polymerase in the tested assembly contained **704 amino acids**. **Identifiers can vary between annotation runs.**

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

The tested dataset had **16 sequences** and no duplicated identifiers. Including T7's RefSeq polymerase is intentional, to compare it with the query predicted from our assembly; in the test they were identical across the alignment.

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

## Optional — 5. One-Click Trees with Phylogeny.fr

For a quick exploratory tree, try [Phylogeny.fr One Click Mode](https://www.phylogeny.fr/analysis/one-click). It automatically runs alignment, optional curation, tree inference, and visualisation steps. Depending on the selected mode, the workflow uses MAFFT, optional ClipKIT, and FastTree (Fast) or IQ-TREE (Accurate).

1. Open [Phylogeny.fr One Click Mode](https://www.phylogeny.fr/analysis/one-click).
2. Upload `Results/T7/Classification/T7_DNA_polymerase.fasta` from your CLIMB workspace.
3. Run **Fast** or **Accurate** mode.
4. Compare the topology with your MAFFT → TrimAl → IQ-TREE analysis.

**Question:** ❓Are the inferred relationships consistent between methods?

💡 **Remember:** One-click tools are useful for exploration, but alignment quality, model choice, and support should still be evaluated.

---

## 6. Investigating Your Tree with iTOL

The [Interactive Tree of Life (iTOL)](https://itol.embl.de/) can be used to visualise and annotate phylogenetic trees.

**New to phylogenetics?** Read the [EMBL-EBI guide to interpreting relatedness](https://www.ebi.ac.uk/training/online/courses/introduction-to-phylogenetics/what-is-a-phylogeny/interpreting-patterns-of-relatedness/) or the [Khan Academy phylogenetic trees guide](https://www.khanacademy.org/science/biology/her/tree-of-life/a/phylogenetic-trees).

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

