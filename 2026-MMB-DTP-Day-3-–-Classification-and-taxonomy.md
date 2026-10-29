## 1. Finding the Closest Relatives for Your Phage

### 1.1 Using taxMyPhage

As a first step, investigate whether the assembled phage belongs to a recognised species or genus using [taxMyPhage](https://github.com/amillard/tax_myPHAGE). It compares double-stranded DNA phage genomes with ICTV-classified reference genomes. 


#### Option A — Web server (if available)

1. Try the [taxMyPhage web server](https://ptax.ku.dk/).
2. Download `Results/T7/Annotation/T7_final.fasta` from your CLIMB workspace.
3. Upload the FASTA and inspect the proposed taxonomic assignment and closest references.

#### Option B — Run taxMyPhage on CLIMB (command line)

Return to your personal workspace. The input is the **same T7 FASTA used for annotation on Day 2**:

```bash
cd /shared/team/users/your_username
mkdir -p Results/T7/Classification/T7_taxmyphage
ls -lh Results/T7/Annotation/T7_final.fasta
```

```bash
conda activate /shared/team/users/arezoo/conda/taxmyphage
taxmyphage --help
taxmyphage run --help
```
:bulb: **Tip:** You can use either T7_final.fasta or the FASTA file (.fa) used for annotation in taxMyPhage, provided both contain the same final genome sequence. The file extensions (.fasta and .fa) are interchangeable.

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

💡 **Remember:** taxMyPhage compares against ICTV-classified references.

## 1.2 Using NCBI Virus Sequence Searches

For a small number of genomes, [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/) is a useful web-based starting point.

Use Search by Sequence with either the entire assembled T7 genome (nucleotide search). The underlying comparison uses BLAST, which identifies similar sequences in a database.

💡 **Tip:** You can use either `T7_final.fasta` or the nucleotide FASTA file (`.fa`) used for annotation, provided both contain the same final genome sequence. Both formats are suitable for NCBI Virus searches.

#### Try it yourself!

1. Open [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/).
2. Select Search by Sequence BLAST.
3. Upload `Results/T7/Annotation/T7_final.fasta`.
4. Select Nucleotide and click Start Search.
5. Once the search finishes, sort the results by Coverage (highest first).
6. Compare Coverage and Identity to identify closely related phages.
7. Under Sequence Quality, select Nucleotide Completeness to focus on complete phage genomes rather than partial sequences.
8. Select 10-15 representative sequences, download them in FASTA format, and upload the file to your `Results/T7/Classification/` directory in CLIMB. 



💡 **Remember:** An NCBI sequence record is not the same as an officially recognised ICTV taxon. Multiple isolates can belong to one species. A sequence record does not necessarily represent a different species.


#
### 1.3 Using ViPTree to Find Closest Relatives

[ViPTree](https://www.genome.jp/viptree/upload) (Viral Proteomic Tree) compares viral genomes using genome-wide sequence similarities calculated from tBLASTx comparisons. Unlike nucleotide BLAST, tBLASTx compares translated nucleotide sequences, which can reveal similarities between more divergent viruses.

ViPTree uses these comparisons to construct a proteomic tree, helping us investigate relationships between our phage and other viral genomes.

💡 **New to phylogenetics?** Read the [EMBL-EBI guide to interpreting relatedness](https://www.ebi.ac.uk/training/online/courses/introduction-to-phylogenetics/what-is-a-phylogeny/interpreting-patterns-of-relatedness/) or the [Khan Academy phylogenetic trees guide](https://www.khanacademy.org/science/biology/her/tree-of-life/a/phylogenetic-trees).

💡 **Tip:** You can use either `T7_final.fasta` or the nucleotide FASTA file (`.fa`) used for annotation, provided both contain the same final genome sequence. The extensions `.fasta` and `.fa` are interchangeable.

#### Option A — With References

This option compares your assembled T7 genome against ViPTree's reference database.

1. Open the [ViPTree web server](https://www.genome.jp/viptree/upload).
2. Upload your assembled genome:
   `Results/T7/Annotation/T7_final.fasta`.
3. Under **Analyze with reference**, select **Yes (With references)**.
4. Select:
   - Nucleic acid types: dsDNA
   - Host categories: Prokaryote
   - Gene information: Use prodigal
   - Genetic code: 11
   -  Gene functional prediction: No
5. Submit the analysis.
6. Explore the resulting proteomic tree.

**What should you expect?**

ViPTree will include a large number of reference viral genomes, producing a circular or rectangular tree showing broader proteomic relationships.

This tree may contain thousands of genomes, making it difficult to identify individual phages.

💡 **Tip:** Use the search and tree display options to locate your uploaded genome. ViPTree may assign internal identifiers to user-uploaded sequences rather than displaying their original FASTA names.

#### Option B — Only Query (Recommended for Tree Interpretation)

This option allows us to compare a smaller set of selected genomes without adding ViPTree's reference database.

We will use the **15 complete reference genomes downloaded from NCBI Virus in Section 1.2**, together with our assembled T7 genome.

##### Step 1 — Prepare the reference genomes

Return to your CLIMB workspace:

```bash
cd /shared/team/users/your_username

mkdir -p Results/T7/Classification
```

If your downloaded NCBI FASTA file is named `sequences.fasta`, rename it:

```bash
mv Results/T7/Classification/sequences.fasta \
   Results/T7/Classification/T7_15_representative_sequences.fasta
```

💡 **Tip:** If your downloaded file has a different name, replace `sequences.fasta` with the actual filename.

##### Step 2 — Combine the reference genomes with your T7 assembly

```bash
cat Results/T7/Annotation/T7_final.fasta \
    Results/T7/Classification/T7_15_representative_sequences.fasta \
    > Results/T7/Classification/T7_ViPTree.fasta
```

Check the number of sequences:

```bash
grep -c '^>' Results/T7/Classification/T7_ViPTree.fasta
```

**Expected result:** `16` (your assembled T7 genome + 15 reference genomes).

Check for duplicate FASTA identifiers:

```bash
grep '^>' Results/T7/Classification/T7_ViPTree.fasta \
  | cut -d ' ' -f 1 | sort | uniq -d
```

No output indicates that no duplicate identifiers were detected.

##### Step 3 — Run ViPTree

1. Open the [ViPTree upload page](https://www.genome.jp/viptree/upload).
2. Upload `Results/T7/Classification/T7_ViPTree.fasta`.
3. Under Analyze with reference, select No (Only query).
4. Select Use prodigal, genetic code 11, and No for gene functional prediction.
5. Submit the analysis.
6. Explore the resulting proteomic tree containing your selected genomes.

**What should you expect?**

You should obtain a much smaller tree containing approximately 16 phage genomes.

In our tested analysis, `T7_final` grouped closely with the reference T7 genome (`NC_001604.1`).

#### Guided Example — How to Interpret ViPTree

You can also explore the [ViPTree example session containing T7](https://www.genome.jp/viptree/u/SessionExampleViPTree) or consult the [official documentation](https://www.genome.jp/viptree/document).

**1. Examine the proteomic tree**

- Tips (leaves): Represent individual phage genomes.
- Branches: Connect genomes according to their inferred relationships.
- Nodes: Represent inferred common ancestors.
- Branch lengths: Represent distances derived from genome-wide proteomic similarity.
- Closely related genomes: Identify them by following the branching pattern, not simply by looking at neighbouring labels.

Try switching between **circular and rectangular** layouts and between **linear and logarithmic** branch-length displays.

💡 **Remember:** Changing the tree layout or branch-length display does not change the underlying tree topology.

**2. Inspect the genomic alignment**

Select your `T7_final` genome and reference T7 (`NC_001604.1`) using the genome table, then select **Browse an alignment**.

Examine:

- Blue arrows: Predicted protein-coding genes and their orientation.
- Coloured alignment regions: Indicate similarities detected by tBLASTx.
- Pink regions: Represent high translated-sequence identity (95–100% on the colour scale used in our example).
- Diagonal line in the dot plot: Indicates broadly conserved genomic order and orientation.

In our tested T7 comparison, the genomes showed very similar gene organisation and extensive regions of high translated-sequence similarity.

**3. Compare genomic similarity scores**

1. Return to the ViPTree results page.
2. Open Browse table → table of viruses with similarity scores, where available.
3. Examine the genomic similarity scores (`S_G`) for T7 and its relatives.

Higher similarity scores generally indicate greater genome-wide resemblance.

💡 **Remember:** ViPTree's genomic similarity score (`S_G`) is not equivalent to percentage nucleotide identity and should not be compared directly with VIRIDIC percentages.

#### Questions to Consider

❓ Which reference phage is most closely related to your assembled T7 genome?

❓ Does your T7 genome group with reference T7 (`NC_001604.1`)?

❓ What does the branching pattern tell you about relationships between phages?

❓ What can you learn from the genomic alignment and dot plot?

❓ Are your ViPTree findings consistent with NCBI Virus and taxMyPhage?

💡 **Remember:** ViPTree helps investigate genome-wide proteomic relationships, but the tree alone does not establish an official ICTV taxonomic classification.

---

## 2. Assessment of Intergenomic Similarity

Intergenomic nucleotide similarity is one criterion used to delineate bacteriophage species and genera. In this exercise, we use [VIRIDIC](https://rhea.icbm.uni-oldenburg.de/VIRIDIC/) (Virus Intergenomic Distance Calculator), developed by Cristina Moraru and colleagues.

VIRIDIC uses BLASTn-based comparisons to estimate pairwise genomic similarities. For many tailed phages, 95% similarity is used as a species-level guideline and 70% as a genus-level guideline; however, these are not universal thresholds and the relevant ICTV criteria take precedence.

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

Download your chosen T7-related reference genomes from NCBI Virus as a multi-FASTA file (preferably **no more than 20 representative genomes**). Upload it through the JupyterLab file browser to:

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

❗ **Important:** Include your own assembled T7 genome in the VIRIDIC submission. Combine it with the downloaded references:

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

The count should equal the reference sequences plus one (your assembly). Check for duplicate FASTA identifiers:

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

**Questions to consider:**

❓ Which reference genome is most similar to your T7 assembly?

❓ Where do approximate species and genus boundaries appear?

❓ Are the VIRIDIC results consistent with taxMyPhage and NCBI Virus?

❓ Why does the choice of references matter?


💡 **Remember:** Genomic similarity supports classification, but interpretation also depends on current ICTV taxonomy and additional biological/genomic evidence.

---

## 3. Preparing the Phylogenetic Analysis Environment

**New to phylogenetics?** Before constructing your tree, review the [EMBL-EBI guide to interpreting relatedness](https://www.ebi.ac.uk/training/online/courses/introduction-to-phylogenetics/what-is-a-phylogeny/interpreting-patterns-of-relatedness/). The [Khan Academy guide to phylogenetic trees](https://www.khanacademy.org/science/biology/her/tree-of-life/a/phylogenetic-trees) provides an additional introduction. Focus on nodes, branches, common ancestry and rooting. These concepts will help you interpret both the ViPTree example and your own marker-gene tree.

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

---

## 4. Building a Marker Gene Tree

Here we will collect T7-related DNA polymerase proteins, extract the polymerase predicted from our own T7 assembly, align homologues with MAFFT, trim the alignment with TrimAl, and infer a maximum-likelihood tree with IQ-TREE. We will view the tree in iTOL in Section 5.

### 4.1 Collecting Conserved Genes with NCBI Virus

#### Search by name

1. Open [NCBI Virus](https://www.ncbi.nlm.nih.gov/labs/virus/vssi/#/).
2. Search **Taxonomy** for `Teseptimavirus` (taxid: `110456`).
3. Select the **Protein** tab.
4. Under **Refine Results → Genome Organization → Has Proteins**, search for **DNA polymerase I**.
5. Select **10–15 representative protein sequences**.
6. Download the protein sequences as FASTA.

#### Search by sequence

Alternatively, search NCBI Virus using an annotated marker protein. Marker choice depends on the phage group: consult [ICTV Taxonomy](https://ictv.global/taxonomy), [ICTV Reports](https://ictv.global/report), and relevant publications. Examples include TerL, major capsid protein, and DNA polymerase, when appropriate homologues exist.

Keep the dataset manageable (preferably fewer than 50 sequences), and include a suitable outgroup where possible. All marker sequences must be homologous and alignable.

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


:bulb: `DNA polymerase I` (record the CDS identifier shown in your own results; this is not necessarily the same for every student)

Protein sequences from the **Prodigal** annotation used on Day 2 are stored in:

`Results/T7/Annotation/T7_Pharokka/prodigal.faa`

Confirm the file and inspect its FASTA identifiers:

```bash
ls -lh Results/T7/Annotation/T7_Pharokka/prodigal.faa
grep '^>' Results/T7/Annotation/T7_Pharokka/prodigal.faa | head
```

> **Important:** If you annotated with PHANOTATE (default) instead of Prodigal, its file is `phanotate.faa`; do not mix identifiers or protein files from different prediction runs.

#### Step 2 — Extract your DNA polymerase sequence

First, find the identifier in your own Pharokka output. The CDS identifier depends on the annotation run. In the command below, replace `YOUR_CDS_ID` with the identifier corresponding to DNA polymerase I (without the leading `>`).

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

:bulb: In our example, average pairwise identity changed from 97.02% to 97.58%, and the trimmed alignment contained 704 amino acid positions. The query polymerase and the T7 reference `NP_041982.1` were identical across aligned positions.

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

### :brain: Optional advanced challenge — Add an outgroup

The reference dataset uses closely related *Teseptimavirus* DNA polymerases without a designated outgroup. Find an alignable polymerase from a more distant, related phage genus, rerun MAFFT → TrimAl → IQ-TREE, and compare rooted and unrooted views in iTOL.

---

