# PILLAR 2 — THE INFORMATION MODULE
### The Blueprint and the Toolkit: How Your Body Reads, Copies, and Proofreads Its Own Code — and How We Steal That Machinery to Diagnose and Cure

> **Framing principle:** Every topic in this module is a chapter in a single story — the cell manages a 3-billion-base instruction manual, replicates it with fewer than one error per billion bases, reads it on demand, and self-destructs when the manual is corrupted beyond repair. When that system fails, the result is cancer, inherited disease, or death. When we understand it, we get PCR, gene therapy, and targeted oncology.

---

## OPTIMISED LEARNING SEQUENCE

```
SM-1  Nucleotide Chemistry & Base-Pairing Fidelity
  ↓   [The alphabet before the sentences]
SM-2  DNA Replication — The Faithful Copier
  ↓   [How the manual is duplicated]
SM-3  Transcription — Reading the Blueprint
  ↓   [How a gene becomes an RNA message]
SM-4  Translation — Building the Machine
  ↓   [How the message becomes a protein]
SM-5  Mutations — When the Code Goes Wrong
  ↓   [The errors and their clinical consequences]
SM-6  DNA Repair Systems — The Proofreaders
  ↓   [The cell's error-correction toolbox]
SM-7  The Cell Cycle & Its Checkpoints
  ↓   [The quality-control gates before division]
SM-8  Oncogenes & Tumour Suppressors
  ↓   [When the gates fail → cancer]
SM-9  Purine & Pyrimidine Metabolism
  ↓   [The nucleotide supply chain — synthesis, salvage, degradation]
SM-10 Molecular Techniques I — PCR & Sequencing
  ↓   [The clinician's magnifying glass]
SM-11 Molecular Techniques II — Blotting, FISH & Microarray
  ↓   [Snapshots of DNA, RNA, and protein]
SM-12 Recombinant DNA Technology & Gene Therapy
  ↓   [Rewriting the manual]
SM-13 Mitochondrial Genetics — The Exception to Every Rule
  ↓
END   Integration Case — The BRCA1 Patient
```

---

## SM-1 | NUCLEOTIDE CHEMISTRY & BASE-PAIRING FIDELITY

**Clinical essence:** *The chemical identity of each nucleotide — its base, sugar, and phosphate — determines how it pairs, how stable the DNA strand is, and how drugs like 5-fluorouracil and acyclovir exploit its structure.*

---

### The Irreducible Core

**Nucleotide = Base + Sugar + Phosphate**

**Bases (two classes):**

| Class | Bases | Memory |
|---|---|---|
| **Purines** (double ring) | Adenine (A), Guanine (G) | **PuRine = PuRe Gold** (AG = big, 2-ring) |
| **Pyrimidines** (single ring) | Cytosine (C), Thymine (T), Uracil (U) | **CUT the Py** (smaller, 1 ring) |

**Base pairing rules (Watson-Crick, antiparallel):**
- A = T (2 hydrogen bonds) — DNA only
- G ≡ C (3 hydrogen bonds) — DNA and RNA
- A = U (2 hydrogen bonds) — RNA only (U replaces T)

**Clinical implication of GC content:** More GC = more H-bonds = higher melting temperature (Tm). Higher Tm means the DNA strand is harder to denature. This is why GC-rich regions require more energy to open during replication and PCR.

**DNA vs RNA — structural differences:**

| Feature | DNA | RNA |
|---|---|---|
| Sugar | Deoxyribose (no 2'-OH) | Ribose (has 2'-OH) |
| Bases | A, G, C, T | A, G, C, U |
| Strands | Double-stranded (dsDNA) | Single-stranded (mostly) |
| Stability | More stable (no 2'-OH) | Less stable (2'-OH enables hydrolysis) |
| Location | Nucleus (+ mitochondria) | Nucleus + cytoplasm |

**The 2'-OH of RNA is why RNA is unstable** — the free hydroxyl group allows alkaline hydrolysis. This is why RNA samples degrade quickly (RNase-free conditions required for Northern blotting, RT-PCR).

**Nucleoside vs Nucleotide:**
- Nucleoside = base + sugar (no phosphate)
- Nucleotide = base + sugar + 1-3 phosphates
- ATP = adenine + ribose + 3 phosphates (the energy currency)
- dATP = deoxyadenosine triphosphate (used in DNA synthesis)
- ddNTP = dideoxy (no 3'-OH) — causes chain termination (Sanger sequencing)

**Important nucleotide derivatives:**
- NAD⁺ contains adenine nucleotide
- FAD contains riboflavin + adenine
- CoA contains pantothenate + adenine
- cAMP/cGMP — second messengers derived from ATP/GTP

**Deamination reactions (PYQ critical):**
- Cytosine → Uracil (spontaneous deamination — most common DNA mutation)
- 5-Methylcytosine → **Thymine** (deamination of methylated C → mutation hotspot)
- Adenine → Hypoxanthine
- Guanine → Xanthine

The deamination of 5-methylcytosine to thymine is irreparable by uracil-DNA glycosylase (which looks for U in DNA) because the product is a legitimate base (T). This is why CpG dinucleotides are hypermutable.

---

### The Clinical Bridge

| Concept | Clinical Application |
|---|---|
| **Nucleoside analogues** | Acyclovir (guanosine analogue) lacks 3'-OH → incorporated into viral DNA → chain termination → stops HSV/VZV replication |
| **5-Fluorouracil (5-FU)** | Pyrimidine analogue → inhibits thymidylate synthase → blocks dTMP synthesis → no DNA synthesis → cancer cell death |
| **Azathioprine/6-MP** | Purine analogues → incorporated into DNA/RNA or inhibit purine synthesis → immunosuppression |
| **Hydroxyurea** | Inhibits ribonucleotide reductase → blocks dNTP production → ↓ DNA synthesis → used in sickle cell (also ↑ HbF) |
| **GC content → DNA Tm** | Higher GC organisms have more thermostable DNA; used in PCR primer design (GC-rich primers have higher annealing temperature) |
| **ddNTPs in Sanger sequencing** | No 3'-OH → cannot form next phosphodiester bond → chain terminates → used to read sequence |

---

### The PYQ Trap

**PYQ (INI-CET May '22):** *Deamination of 5-methylcytosine forms: Thymine.*
- **Reasoning:** Normal deamination of cytosine → uracil (corrected by uracil-DNA glycosylase). But 5-methylcytosine → thymine when deaminated, and thymine is a legitimate DNA base — the repair system doesn't recognise it as wrong. This creates C→T transition mutations, the most common point mutations in human cancer. CpG methylation sites are cancer mutation hotspots.

**PYQ (INI-CET May '22):** *ddNTPs in Sanger sequencing cause controlled chain termination because they lack the 3'-OH group required for phosphodiester bond formation.*

**PYQ (INI-CET Nov '22):** *DNA melting temperature (Tm) increases with higher GC content* — because GC pairs have 3 H-bonds vs AT's 2.

---

## SM-2 | DNA REPLICATION — THE FAITHFUL COPIER

**Clinical essence:** *Replication is semi-conservative, bidirectional, and antiparallel — and every enzyme in the replisome has a clinical equivalent. Topoisomerase inhibitors are cancer drugs; DNA polymerase fidelity failures are the root of microsatellite instability in Lynch syndrome.*

---

### The Irreducible Core

**Key properties of replication:**
- **Semi-conservative:** Each new double helix has one parental strand + one new strand (proven by Meselson-Stahl experiment with ¹⁵N)
- **Bidirectional:** Two replication forks move in opposite directions from the origin of replication
- **Antiparallel:** Template is read 3'→5'; new strand synthesised 5'→3'
- **Continuous on leading strand, discontinuous (Okazaki fragments) on lagging strand**

**The replisome — enzymes in order:**

| Step | Enzyme | Function | Clinical Target |
|---|---|---|---|
| 1 | **Helicase** | Unwinds dsDNA at replication fork | — |
| 2 | **Topoisomerase I/II** | Relieves torsional stress ahead of helicase | Topoisomerase I: Irinotecan/Camptothecin; Topo II: Etoposide, Doxorubicin |
| 3 | **Primase** (RNA polymerase) | Synthesises short RNA primer (3-10 bases) to provide 3'-OH | — |
| 4 | **DNA Polymerase III** (prokaryotes) / **Pol δ, ε** (eukaryotes) | Extends primer 5'→3'; has 3'→5' exonuclease (proofreading) | — |
| 5 | **DNA Polymerase I** (prokaryotes) | Removes RNA primer; fills gap with DNA (has 5'→3' exonuclease) | — |
| 6 | **DNA Ligase** | Joins Okazaki fragments; seals nicks | — |
| 7 | **Telomerase** (eukaryotes only) | Extends telomeres using RNA template | Active in cancer cells → immortality |
| 8 | **Single-stranded binding proteins (SSBPs)** | Stabilise unwound DNA | — |

**Why DNA polymerase needs a primer:** DNA polymerases can only **extend** an existing strand — they cannot initiate synthesis de novo. RNA primase can start from scratch, laying down a short RNA primer that gives DNA pol a 3'-OH to extend from. This primer is later removed and replaced with DNA.

**Okazaki fragments:** The lagging strand is synthesised discontinuously (in short ~200 bp fragments in eukaryotes) because DNA pol can only work 5'→3', but the lagging strand template runs 5'→3' away from the fork. Each Okazaki fragment needs its own primer → removed → filled in → ligated.

**Telomere biology:**
- Telomeres = TTAGGG repeats at chromosome ends
- Shorten with each division (Hayflick limit) → cellular senescence/apoptosis
- **Telomerase** (reverse transcriptase + RNA template) rebuilds telomeres
- Telomerase OFF in normal somatic cells → aging
- Telomerase RE-ACTIVATED in ~85% of cancer cells → infinite division
- Germline cells (sperm, eggs) and stem cells: telomerase remains ON

**Eukaryotic vs Prokaryotic replication differences:**

| Feature | Prokaryote | Eukaryote |
|---|---|---|
| Origins | One (oriC) | Multiple |
| DNA Pol proofreading | Pol III (3'→5' exonuclease) | Pol δ, ε |
| Histones | None (nucleoid) | Wrapped around histones |
| Telomeres | Circular chromosome — no ends | Linear — needs telomerase |

---

### The Clinical Bridge

| Drug/Disease | Replication Target |
|---|---|
| **Fluoroquinolones (ciprofloxacin)** | Inhibit bacterial DNA gyrase (Topoisomerase II) → bacterial DNA cannot relax supercoils → replication halts → bactericidal |
| **Irinotecan, Topotecan** | Topoisomerase I inhibitors (cancer) → trapped cleavage complex → double-strand breaks |
| **Etoposide, Doxorubicin** | Topoisomerase II inhibitors (cancer) → same mechanism |
| **Hydroxyurea** | Inhibits ribonucleotide reductase → no dNTPs → replication stops |
| **Lynch syndrome (HNPCC)** | MMR gene defect (MSH2, MLH1) → mismatches not corrected during replication → microsatellite instability → colorectal, endometrial cancer |
| **Telomerase in cancer** | Re-activation allows unlimited division; target for future anti-cancer therapy |
| **Progeria (Hutchinson-Gilford)** | LMNA gene mutation → nuclear lamina defect → accelerated replication errors/senescence → premature aging |

---

### The PYQ Trap

**PYQ (INI-CET Nov '23):** *MSH2 is NOT involved in double-strand break (DSB) repair.* MSH2 is a **mismatch repair (MMR)** protein — it finds and fixes base-pair mismatches during/after replication. DSB repair involves: ATM (sensor), BRCA1/2 (homologous recombination), Ku70/Ku80 (non-homologous end joining). Distinguish: MMR = replication errors; DSB repair = radiation damage.

**Exam trap:** Students confuse DNA polymerase I and III in prokaryotes. The distinction:
- Pol III: the main replication enzyme (extends chain)
- Pol I: removes RNA primers (has unique 5'→3' exonuclease; only polymerase that can do this)
- Pol I also has 3'→5' proofreading exonuclease like Pol III

**Antiparallel synthesis trap:** The new strand is always synthesised 5'→3'. The template is read 3'→5'. In exam diagrams, identify which end is 5' and which is 3' before answering direction questions.

---

## SM-3 | TRANSCRIPTION — READING THE BLUEPRINT

**Clinical essence:** *Transcription converts the double-stranded DNA archive into a single-stranded working copy (mRNA). Post-transcriptional processing (capping, polyadenylation, splicing) converts the raw transcript into a deliverable message — and defects here cause thalassaemia, myotonic dystrophy, and are exploited by RNA-based drugs.*

---

### The Irreducible Core

**Central Dogma:**
```
DNA → (Transcription) → RNA → (Translation) → Protein
         ↑ (Reverse transcriptase, retroviruses)
```
Exceptions: RNA viruses (RNA→RNA), retroviruses (RNA→DNA→RNA→Protein)

**Transcription machinery:**

| Component | Prokaryote | Eukaryote |
|---|---|---|
| Core enzyme | RNA Pol (one type; sigma factor for promoter recognition) | RNA Pol I (rRNA), **Pol II (mRNA)**, Pol III (tRNA, snRNA) |
| Promoter | Pribnow box (−10: TATAAT) + −35 region | TATA box (−25; Pol II); general transcription factors (TFIID binds TATA) |
| Primer needed? | No (unlike DNA pol) | No |
| Direction | 5'→3' (template read 3'→5') | 5'→3' |
| Product | mRNA directly used | Pre-mRNA → processed → mature mRNA |

**Post-transcriptional processing of pre-mRNA (eukaryotes only):**

```
Pre-mRNA (hnRNA)
   │
   ├─→ 5' Capping: 7-methylguanosine cap added
   │   Function: Protects mRNA from 5' exonucleases; required for ribosome binding
   │
   ├─→ 3' Polyadenylation: Poly-A tail (~200 A residues) added after AATAAA signal
   │   Function: Protects 3' end from exonucleases; aids nuclear export; signal for termination
   │
   └─→ Splicing: Introns removed; Exons joined
       Mechanism: snRNPs (snRNA + proteins) form spliceosome
       Branch point: Adenosine in intron attacks 5' splice site → lariat intermediate → exon ligation
```

**Introns vs Exons:**
- Introns: "Intervening sequences" — removed during splicing
- Exons: "Expressed sequences" — retained in mature mRNA
- Alternative splicing: One gene → multiple mRNA isoforms → multiple proteins (explains why 20,500 genes can produce >100,000 proteins)

**Types of RNA:**
| RNA | Function |
|---|---|
| mRNA | Carries genetic code to ribosome |
| tRNA | Adaptor — brings amino acid to ribosome (anticodon matches codon) |
| rRNA | Structural + catalytic component of ribosome |
| snRNA | Splicing (part of spliceosome) |
| miRNA | Post-transcriptional gene silencing (binds 3'UTR of mRNA → degradation/repression) |
| siRNA | RNA interference (gene silencing; therapeutic applications) |

**Promoters and transcription factors (clinically relevant):**
- TATA box: Recognised by TFIID (TBP subunit) → recruits other general TFs → RNA Pol II holoenzyme assembles
- Enhancers: Can be thousands of bp away; loop to promoter; tissue-specific gene expression
- Silencers: Repress transcription
- Lac operon (prokaryotes): Negative (lac repressor) + positive (CAP-cAMP) control; the model for gene regulation

---

### The Clinical Bridge

| Disease | Transcription/Processing Defect |
|---|---|
| **β-Thalassaemia** | Mutations in splice sites of β-globin pre-mRNA → abnormal splicing → truncated/absent β-globin |
| **Myotonic Dystrophy** | CTG repeat expansion in 3'UTR of DMPK gene → toxic mRNA → sequesters splicing factors → misregulation of hundreds of genes |
| **Antisense oligonucleotides (ASOs)** | Therapeutic RNA molecules that bind pre-mRNA → modify splicing (e.g., Nusinersen for SMA — induces exon 7 inclusion in SMN2) |
| **siRNA/miRNA therapeutics** | Inclisiran (anti-PCSK9 siRNA) → ↓ LDL; Patisiran (TTR amyloidosis siRNA) |
| **Rifampicin** | Inhibits bacterial RNA polymerase (β-subunit) → no transcription → bactericidal. Does NOT affect eukaryotic RNA Pol. |
| **α-Amanitin** (Death cap mushroom) | Inhibits eukaryotic RNA Pol II → no mRNA synthesis → liver failure |
| **Actinomycin D** | Intercalates into dsDNA → blocks both DNA and RNA polymerase → used in cancer (Wilms' tumour) |

---

### The PYQ Trap

**Prokaryotic vs eukaryotic transcription differences are high-yield:**
- Eukaryotes have 3 RNA polymerases; prokaryotes have one
- Rifampicin hits PROKARYOTIC RNA pol only (selective toxicity)
- α-Amanitin hits EUKARYOTIC RNA Pol II (explains fatal mushroom poisoning)
- Prokaryotic mRNA does not require processing; eukaryotic does (cap, tail, splice)

**Trap:** "The template strand is also called the antisense strand / non-coding strand." Confusing nomenclature:
- **Template strand** (antisense, −): Read by RNA pol 3'→5'; complementary to mRNA
- **Coding strand** (sense, non-template, +): Has same sequence as mRNA (with T instead of U)
- mRNA sequence = same as coding strand (but with U instead of T)

---

## SM-4 | TRANSLATION — BUILDING THE MACHINE

**Clinical essence:** *Translation decodes the 3-letter codon language into amino acids, using the ribosome as a molecular assembly line. Antibiotics target the prokaryotic ribosome with exquisite selectivity — and mutations in the genetic code cause the protein misfolding diseases.*

---

### The Irreducible Core

**The Genetic Code:**
- 4 bases → 3-letter codons → 4³ = **64 possible codons** for 20 amino acids
- Code is **degenerate** (synonymous codons for most AAs), **non-overlapping**, **comma-free**, **universal** (mostly)
- **Start codon:** AUG (codes for Methionine; in prokaryotes: formyl-Methionine)
- **Stop codons (3):** UAA ("Ochre"), UAG ("Amber"), UGA ("Opal/Umber")
  - In mitochondria: UGA codes for **Tryptophan** (not a stop codon) — exception to universality

**tRNA structure:**
- Cloverleaf secondary structure; L-shaped tertiary structure
- **Anticodon loop:** 3 bases that pair with mRNA codon (antiparallel)
- **3' end:** CCA-OH (amino acid attachment site — Aminoacyl-tRNA synthetase charges tRNA here)
- Each aminoacyl-tRNA synthetase is specific for one amino acid — this is the "second genetic code"

**Wobble hypothesis:** The 3rd base of the codon pairs loosely with the anticodon → one tRNA can recognise multiple codons (explains degeneracy with fewer than 61 tRNAs)

**Ribosome structure:**

| | Prokaryote | Eukaryote |
|---|---|---|
| Overall | 70S | 80S |
| Small subunit | 30S (16S rRNA) | 40S (18S rRNA) |
| Large subunit | 50S (23S + 5S rRNA) | 60S (28S + 5.8S + 5S rRNA) |
| Mitochondrial | 55S (animal) | — |

**Three ribosomal sites:**
- **A site:** Aminoacyl-tRNA enters (the incoming amino acid)
- **P site:** Peptidyl-tRNA (the growing chain)
- **E site:** Exit — empty tRNA leaves

**Steps of translation:**

```
INITIATION
  mRNA 5'cap → small subunit (40S) → scans for AUG → large subunit (60S) joins → 80S
  (Requires: eIF2, GTP, Met-tRNA)
  
ELONGATION (per amino acid added):
  1. Aminoacyl-tRNA enters A site [EF-Tu + GTP in prokaryotes]
  2. Peptide bond formed by peptidyl transferase (ribozyme = 23S/28S rRNA)
  3. Translocation: ribosome moves 3 nucleotides (A→P→E) [EF-G + GTP]

TERMINATION
  Stop codon in A site → Release factor → Polypeptide released
```

**Post-translational modifications:**
- Glycosylation (ER lumen: N-linked; Golgi: O-linked)
- Phosphorylation (cytoplasm/kinases)
- Hydroxylation (proline → hydroxyproline; lysine → hydroxylysine — requires Vitamin C)
- Ubiquitination → proteasomal degradation
- Signal peptide targeting (N-terminal signal → ER; if absent → cytoplasm)

---

### The Clinical Bridge

**Antibiotics and ribosomal selectivity** — this is the most clinically tested part of translation:

| Antibiotic | Target | Mechanism | Mnemonic |
|---|---|---|---|
| **Aminoglycosides** (gentamicin) | 30S | Misreading of mRNA (A site) | "30S = Aminoglycosides & Tetracyclines" |
| **Tetracyclines** | 30S | Block aminoacyl-tRNA entry to A site | |
| **Chloramphenicol** | 50S | Inhibits peptidyl transferase | "50S = Chloramphenicol, Clindamycin, Linezolid, Macrolides" |
| **Macrolides** (erythromycin) | 50S | Block translocation (E site exit) | |
| **Linezolid** | 50S | Prevents initiation complex formation | |
| **Fusidic acid** | EF-G (prokaryote) | Blocks translocation | |
| **Diphtheria toxin** | EF-2 (eukaryote) | ADP-ribosylates EF-2 → stops translocation → kills cell | |
| **Ricin** | 28S rRNA (eukaryote) | Depurinates rRNA → ribosome inactivated |

**PYQ-critical:** Diptheria toxin inactivates **EF-2** (eukaryotic elongation factor 2) by ADP-ribosylation → protein synthesis stops → pseudomembrane + myocarditis.

**Ribosome in medicine:**
- Ribosome → target for antibiotics (prokaryote selectivity)
- 28S rRNA has **peptidyl transferase activity** — it is a ribozyme (RNA acting as enzyme)

| Disease | Translation Defect |
|---|---|
| **Phenylketonuria (PKU)** | Phenylalanine hydroxylase absent → Phe not converted → accumulates; not a translation defect per se, but the consequence is protein (enzyme) dysfunction |
| **Cystic fibrosis (G542X)** | Nonsense mutation → premature stop codon → truncated, nonfunctional CFTR protein |
| **Duchenne MD** | Frameshift → premature stop → no dystrophin |
| **Ataluren** | Allows ribosome to read through premature stop codons → used in DMD with nonsense mutations |

---

### The PYQ Trap

**PYQ (INI-CET Nov '21):** *Mitochondrial genetic code: UGA codes for Tryptophan (not a stop codon).* Also in mitochondria: AUA codes for Met (not Ile); AGA, AGG are stop codons (not Arg).

**PYQ (INI-CET Nov '22):** *Type 2 membrane protein signal sequence is INSIDE the membrane.* In Type 1 transmembrane proteins, the N-terminus is extracellular and the signal sequence is cleaved. In Type 2, the N-terminus is cytoplasmic, and the signal/anchor sequence stays within the membrane as a stop-transfer anchor. This is the internal signal anchor concept.

**Exam trap:** Peptidyl transferase is the **28S rRNA** (not a protein enzyme). The ribosome is therefore a ribozyme. This question was specifically tested.

---

## SM-5 | MUTATIONS — WHEN THE CODE GOES WRONG

**Clinical essence:** *A mutation is any permanent heritable change in DNA sequence. Its clinical consequence depends entirely on where in the gene it occurs and what type of change it makes — a single letter swap can be harmless, cause sickle cell disease, or initiate cancer.*

---

### The Irreducible Core

**Classification of mutations:**

**By sequence change:**

| Type | Definition | Example |
|---|---|---|
| **Transition** | Purine ↔ Purine OR Pyrimidine ↔ Pyrimidine (same class) | A→G, C→T; most common spontaneous mutation |
| **Transversion** | Purine ↔ Pyrimidine (class switch) | A→C, G→T |
| **Insertion/Deletion** | One or more bases added/removed | Frameshift (if not in multiples of 3) |

**By consequence on protein:**

| Type | Definition | Effect | Clinical example |
|---|---|---|---|
| **Silent (synonymous)** | Base change, same amino acid (wobble) | No effect on protein | — |
| **Missense** | Base change → different amino acid | Altered protein function | Sickle cell (Glu→Val at β6); HbC (Glu→Lys at β6) |
| **Nonsense** | Base change → STOP codon | Truncated (usually nonfunctional) protein | CF (G542X), β-Thalassaemia |
| **Frameshift** | Insertion/deletion (not multiples of 3) → shifts reading frame | Completely garbled protein from mutation site onwards | Duchenne MD |
| **Splice site** | Mutation at intron-exon boundary | Aberrant splicing → exon skipping or intron retention | β-Thalassaemia |
| **Suppressor** | Secondary mutation in tRNA → reads through original mutation | Phenotypic reversion to (near) wild-type | Used in research; suppressor tRNAs |
| **Dynamic (trinucleotide repeat expansion)** | Repeat sequences expand with successive generations → worsening disease (anticipation) | Huntington's (CAG>36), Myotonic dystrophy (CTG), Fragile X (CGG) |

**Suppressor mutations (PYQ-specific):**
A primary mutation causes a premature stop codon. A secondary mutation in a tRNA gene changes the anticodon of that tRNA so it now reads the stop codon as an amino acid → protein synthesis continues → phenotype reverts toward wild-type. This is called intergenic suppression.

**Trinucleotide repeat disorders — the pattern:**

| Disease | Repeat | Gene | Feature |
|---|---|---|---|
| **Huntington's** | CAG (>36) | HTT | Autosomal dominant; striatal degeneration; chorea; anticipation |
| **Fragile X** | CGG (>200) | FMR1 | X-linked; most common inherited intellectual disability |
| **Myotonic Dystrophy 1** | CTG | DMPK | Autosomal dominant; myotonia, cataracts, cardiac |
| **Friedrich's Ataxia** | GAA | FXN | Autosomal recessive; loss of frataxin → iron accumulation in mitochondria |
| **Spinal & Bulbar Muscular Atrophy** | CAG | AR | X-linked recessive; motor neuron disease |

---

### The Clinical Bridge

| Mutation Type | Disease | Clinical Logic |
|---|---|---|
| **Missense** | Sickle cell disease | Glu→Val at position 6 of β-globin → hydrophobic patch → HbS polymerises when deoxygenated → sickle shape → vaso-occlusion |
| **Frameshift** | Duchenne MD | Deletion → frameshift → premature stop → no dystrophin → progressive muscle degeneration |
| **Nonsense** | Cystic fibrosis (G542X) | Premature stop → truncated CFTR → no chloride channel |
| **Dynamic repeat** | Huntington's | CAG (polyglutamine) expansion → toxic aggregation of huntingtin protein |
| **CpG hotspot (5-methyl C)** | Li-Fraumeni (p53 mutations) | Most p53 mutations are C→T at CpG sites — 5-methylcytosine deamination |
| **Splice site mutation** | β-Thalassaemia | Cryptic splice sites activated → exon skipping → no/reduced β-globin |

---

### The PYQ Trap

**PYQ (INI-CET May '24):** *Which mutation allows a mutant phenotype to revert to wild-type through a secondary mutation in tRNA? Suppressor mutation.* The key is it's a mutation in the tRNA (not a reversion of the original mutation) — intergenic suppression. The original mutation stays but a new tRNA reads past it.

**Trap:** Reversion mutation ≠ suppressor mutation.
- Reversion: Original mutant site changes BACK to wild-type sequence
- Suppressor: A SECOND, SEPARATE mutation compensates for the first

---

## SM-6 | DNA REPAIR SYSTEMS — THE PROOFREADERS

**Clinical essence:** *The cell has five major repair systems, each matched to a specific type of DNA damage. Each repair system has a corresponding cancer syndrome when it fails. Knowing which system fails tells you which cancer the patient will get.*

---

### The Irreducible Core

**Five repair systems — match the damage to the system:**

| Repair System | Damage Repaired | Key Enzymes | Disease if Defective |
|---|---|---|---|
| **Base Excision Repair (BER)** | Single damaged/modified base (deamination, oxidation, alkylation) | DNA glycosylase (removes base) → AP endonuclease → Pol β → Ligase | — |
| **Nucleotide Excision Repair (NER)** | **Bulky adducts** (UV-induced pyrimidine dimers; chemical adducts) | XPA-XPG proteins recognise bulge → excise 25-30 nt oligonucleotide → Pol fills in | **Xeroderma Pigmentosum (XP)** |
| **Mismatch Repair (MMR)** | Replication errors: base-pair mismatches, small insertion/deletion loops | **MSH2-MSH6** (mismatch recognition) → **MLH1, PMS2** (repair) | **Lynch Syndrome (HNPCC)** |
| **Homologous Recombination (HR)** | Double-strand breaks (DSBs) in S/G2 phase; most accurate | **ATM** (sensor) → **BRCA1/2** (mediators) → RAD51 (strand exchange) | **Hereditary Breast/Ovarian Cancer (BRCA1/2)** |
| **Non-Homologous End Joining (NHEJ)** | DSBs in G1 phase (no template available); error-prone | **Ku70/Ku80** (bind DNA ends) → DNA-PKcs → Ligase IV | **Severe Combined Immunodeficiency (SCID)** in some forms |

**UV radiation damage mechanism:**
- UVB (280-315 nm) → absorbed by pyrimidines → **Cyclobutane pyrimidine dimers (TT dimers)** most common
- Also: 6-4 photoproducts
- NER is the ONLY system that can repair these
- In XP: NER is defective → UV damage accumulates → G→T transversions → p53 mutations → **skin cancers** on sun-exposed areas

**Xeroderma Pigmentosum (XP) — must know:**
- Autosomal recessive
- 8 complementation groups: XPA–XPG + XPV (variant: Pol η defective)
- Extreme photosensitivity, freckles from childhood, >10,000-fold increased skin cancer risk
- Also neurological features (neurons cannot repair oxidative DNA damage)
- Prevention: Strict UV avoidance

---

### The Clinical Bridge

| Disease | Repair Defect | Cancer Risk | Key Feature |
|---|---|---|---|
| **Xeroderma Pigmentosum** | NER (XPA-XPG mutations) | Skin cancers (melanoma, SCC, BCC) ×10,000 | Cannot repair UV dimers; first cancers in childhood |
| **Lynch Syndrome (HNPCC)** | MMR (MSH2, MLH1, MSH6, PMS2) | Colorectal, endometrial, ovarian, gastric | Microsatellite Instability (MSI) is the molecular hallmark; Amsterdam criteria for diagnosis |
| **BRCA1/2 mutations** | HR (double-strand break repair) | Breast (↑), Ovarian (↑), Pancreatic | BRCA1: basal-like breast cancer; BRCA2: also male breast cancer + Fanconi anaemia-like |
| **Fanconi Anaemia** | Multiple FA proteins (ICL repair — interstrand cross-links) | Leukaemia, squamous cancers | Aplastic anaemia; congenital anomalies |
| **Ataxia-Telangiectasia** | ATM kinase (DSB sensor) | Leukaemia/lymphoma | Cerebellar ataxia, telangiectasias, immune deficiency; radiosensitive |
| **MUTYH-associated polyposis** | BER (MutYH glycosylase) | Colorectal polyps/cancer | Autosomal recessive; adenomatous polyposis without APC mutation |

---

### The PYQ Trap

**PYQ (INI-CET Nov '23):** *Which is NOT involved in DSB repair? MSH2.* MSH2 is MMR (mismatch repair). DSB repair proteins are: ATM (sensor), BRCA1/2 (HR), Ku70/Ku80 (NHEJ). This question specifically tested the distinction between MMR and DSB repair pathways.

**High-yield distinctions:**
- MMR: fixes mismatches AFTER replication → microsatellite instability if defective
- NER: fixes bulky damage BEFORE replication → photoproducts, chemical adducts
- HR: needs a sister chromatid template → only in S/G2 phase → most accurate
- NHEJ: no template needed → G1 phase → error-prone → used by lymphocytes for VDJ recombination

**OSCE/viva distinguisher:** If a patient has a mutation leading to a specific repair defect, what cancers do they get?
- XP → NER → UV-induced skin cancer
- Lynch → MMR → colon + endometrial
- BRCA1/2 → HR → breast + ovarian
- AT → ATM → lymphoma/leukaemia

---

## SM-7 | THE CELL CYCLE & ITS CHECKPOINTS

**Clinical essence:** *The cell cycle is a quality-controlled division sequence with three checkpoints that check for DNA integrity, size, and chromosome attachment. Cancer drugs work by forcing cells through checkpoints they cannot pass — or by targeting the machinery that drives the cycle.*

---

### The Irreducible Core

**The four phases:**

```
G1 (Gap 1): Growth; preparation for DNA synthesis; key checkpoint (R point — restriction point)
  ↓
S (Synthesis): DNA replication
  ↓
G2 (Gap 2): DNA damage check before division
  ↓
M (Mitosis): Chromosome segregation
  ↓ (repeat, or)
G0: Quiescence (differentiated cells; exit from cycle)
```

**G0 cells:** Neurons, muscle cells, hepatocytes — mostly quiescent. Hepatocytes can re-enter cycle (liver regeneration). Neurons essentially cannot.

**Cyclins and Cyclin-Dependent Kinases (CDKs) — the molecular engine:**

| Phase Transition | Cyclin | CDK | What it does |
|---|---|---|---|
| G1 → S | Cyclin D | CDK4/6 | Phosphorylates Rb → releases E2F → S phase genes transcribed |
| G1/S → S | Cyclin E | CDK2 | Confirms S phase entry |
| S → G2 | Cyclin A | CDK2 | DNA synthesis, centrosome duplication |
| G2 → M | Cyclin B | CDK1 (CDC2) | Mitosis entry (MPF — maturation-promoting factor) |

**Rb (Retinoblastoma protein) — the gatekeeper:**
- In G1: Rb is **dephosphorylated** (active) → binds and **inhibits E2F** → cell stays in G1
- Cyclin D-CDK4/6 phosphorylates Rb → E2F released → transcribes genes for S phase
- **In cancer (Rb mutation):** Rb absent → E2F always active → cell always in S phase → uncontrolled division

**The three checkpoints:**

| Checkpoint | When | What's checked | Key proteins |
|---|---|---|---|
| **G1/S checkpoint (R point)** | End of G1 | DNA integrity, cell size, growth signals | p53 → p21 (CDK inhibitor); Rb |
| **G2/M checkpoint** | End of G2 | DNA fully replicated, no DSBs | ATM/ATR → Chk1/2 → Cdc25C inhibited |
| **Spindle assembly checkpoint** | During M (metaphase) | All chromosomes attached to spindle | MAD1/2, BubR1 (wait if any kinetochore unattached) |

**p53 — the guardian of the genome:**
- Activated by DNA damage → ↑ p21 (CIP/KIP CDK inhibitor) → CDK2 inhibited → cell cycle arrest at G1/S
- Also activates: GADD45 (G2/M arrest), BAX (apoptosis), PUMA/NOXA (apoptosis)
- If damage is irreparable → p53 triggers **apoptosis**
- **p53 mutation in >50% of all human cancers** — the single most common cancer mutation

---

### The Clinical Bridge

| Drug | Cell Cycle Target | Mechanism |
|---|---|---|
| **CDK4/6 inhibitors** (Palbociclib, Ribociclib) | G1 → S | Prevent Rb phosphorylation → cell stuck in G1 → used in HR+ breast cancer |
| **Taxanes** (Paclitaxel) | M phase (spindle) | Stabilise microtubules → spindle cannot depolymerise → spindle checkpoint arrested → apoptosis |
| **Vinca alkaloids** (Vincristine) | M phase | Inhibit microtubule POLYMERISATION → no spindle → same checkpoint arrest |
| **Hydroxyurea** | S phase | Inhibits ribonucleotide reductase → no dNTPs → DNA synthesis stalled |
| **5-FU, Methotrexate** | S phase | Block dTMP/dNTP synthesis → replication blocked |
| **Radiation** | G2/M (mainly) | DSBs activate ATM/ATR → G2/M checkpoint → repair or apoptosis |

---

### The PYQ Trap

**Critical distinction — CDK inhibitors (endogenous):**
- **CIP/KIP family:** p21 (WAF1/CIP1), p27, p57 — inhibit cyclin-CDK complexes broadly
  - p21 is the direct target of p53 → p53 → p21 → CDK2 inhibited → G1 arrest
- **INK4 family:** p16 (CDKN2A), p15, p18, p19 — specifically inhibit CDK4/6
  - p16 is a tumour suppressor frequently deleted in melanoma and pancreatic cancer

**Exam trap:** "Which CKI is directly induced by p53?" Answer: p21. Not p16 (which is independent of p53). This distinction comes up in cancer biology questions.

---

## SM-8 | ONCOGENES & TUMOUR SUPPRESSORS

**Clinical essence:** *Cancer is a disease of accumulated genetic mutations — the foot is stuck on the accelerator (oncogenes) and the brakes have failed (tumour suppressors). Understanding this at the molecular level explains why targeted therapies like imatinib and trastuzumab are so effective.*

---

### The Irreducible Core

**Two-hit model (Knudson):**
- Tumour suppressor genes require BOTH copies (alleles) to be inactivated before cancer develops
- First hit: inherited mutation (one allele lost) → predisposition, not cancer
- Second hit: somatic mutation (second allele lost) → cancer
- Explains: why BRCA1 mutation carriers don't always get cancer immediately; why retinoblastoma is bilateral in familial form

**Oncogenes vs Tumour Suppressors:**

| Feature | **Proto-Oncogene → Oncogene** | **Tumour Suppressor Gene** |
|---|---|---|
| Normal function | Promotes growth/division | Restrains growth/division |
| Mutation effect | Gain of function (one mutant copy enough) | Loss of function (both copies needed) |
| Mechanism | Point mutation, amplification, translocation | Deletion, methylation, nonsense mutation |
| Inheritance | Usually somatic | Can be germline (familial cancer) |
| Analogy | Foot on accelerator (stuck ON) | Brakes (disabled) |

**Major proto-oncogenes and their cancer relevance:**

| Oncogene | Normal Function | Activation Mechanism | Cancer |
|---|---|---|---|
| **RAS** (KRAS, NRAS) | GTPase signal transduction | Point mutation (codon 12/13) → GTP-locked (always ON) | Pancreatic (90%), colorectal, lung |
| **MYC** | Transcription factor for proliferation | Amplification, translocation (t(8;14) in Burkitt's) | Lymphoma, many cancers |
| **HER2/ERBB2** | Receptor tyrosine kinase (EGF family) | Amplification (17q12) | Breast cancer (20%) |
| **BCR-ABL** | Tyrosine kinase fusion | Translocation t(9;22) — Philadelphia chromosome | CML, ALL |
| **ALK** | Receptor tyrosine kinase | Translocation/inversion | Lung cancer (NSCLC), ALCL |
| **RET** | Receptor tyrosine kinase | Point mutation (germline) or rearrangement | MEN2A, MEN2B, thyroid cancer |
| **EGFR** | Receptor tyrosine kinase | Activating point mutations (exon 19 del, L858R) | Lung cancer (NSCLC) |

**Key tumour suppressor genes:**

| Gene | Normal Function | Cancer When Lost |
|---|---|---|
| **p53 (TP53)** | Transcription factor; induces p21, apoptosis; "guardian of genome" | >50% of all cancers; Li-Fraumeni syndrome |
| **Rb (RB1)** | E2F inhibitor; G1 brake | Retinoblastoma; osteosarcoma; small cell lung cancer |
| **APC** | Degrades β-catenin (anti-Wnt) | Familial Adenomatous Polyposis (FAP); colorectal cancer |
| **BRCA1/BRCA2** | HR (DSB repair); maintain genomic stability | Hereditary breast/ovarian cancer |
| **VHL** | Targets HIF-1α for degradation | Clear cell Renal Cell Carcinoma; Haemangioblastoma |
| **NF1** | GAP protein — accelerates RAS-GTP hydrolysis (turns RAS OFF) | Neurofibromatosis type 1 |
| **PTEN** | Phosphatase — opposes PI3K (anti-growth) | Cowden syndrome; GBM; endometrial cancer |
| **SMAD4 (DPC4)** | TGF-β signalling (anti-growth) | Pancreatic cancer; juvenile polyposis |
| **CDH1** | E-cadherin (cell-cell adhesion) | Hereditary diffuse gastric cancer; breast |

**p53 — the most tested gene in oncology:**
- Activated by: DNA damage, oncogene activation, hypoxia, oxidative stress
- Activated via: ATM/ATR → MDM2 phosphorylated (inactive) → p53 not degraded → accumulates
- Targets: p21 (cell cycle arrest), GADD45 (DNA repair), BAX (apoptosis), PUMA (apoptosis)
- **MDM2:** E3 ubiquitin ligase; ubiquitinates p53 → proteasomal degradation. MDM2 is amplified in some sarcomas → p53 pathway silenced
- **Gain-of-function p53 mutations:** Some mutant p53 proteins actively promote cancer (not just loss of tumour suppression)

**Carcinogenesis (Multi-hit model):**
Fearon-Vogelstein model for colorectal cancer:
```
Normal epithelium
  → APC mutation (1st hit, early)
  → Loss of heterozygosity (LOH) on 5q
  → KRAS mutation (small adenoma → large adenoma)
  → SMAD4 loss (18q)
  → TP53 loss (17p) (late event)
  → Invasive carcinoma
  → Metastasis (additional events)
```
This model shows why cancer takes decades and requires multiple "hits."

---

### The Clinical Bridge

**Targeted therapies — the payoff of understanding oncogenes:**

| Drug | Target | Cancer | Mechanism |
|---|---|---|---|
| **Imatinib (Gleevec)** | BCR-ABL + KIT + PDGFR | CML, GIST | ATP-competitive tyrosine kinase inhibitor |
| **Trastuzumab (Herceptin)** | HER2 (ERBB2) | HER2+ breast cancer | Monoclonal antibody → blocks HER2 dimerisation + ADCC |
| **Erlotinib/Gefitinib** | EGFR | NSCLC (EGFR-mutant) | Small molecule TKI |
| **Crizotinib** | ALK | NSCLC (ALK-rearranged) | Small molecule TKI |
| **Pembrolizumab** | PD-1 (immune checkpoint) | Multiple cancers | Removes T-cell inhibition → immune system attacks tumour |
| **Vemurafenib** | BRAF V600E | Melanoma | BRAF V600E is a specific activating mutation |
| **Olaparib** | PARP (DNA repair) | BRCA1/2-mutant cancers | Synthetic lethality — if BRCA defective, blocking PARP kills tumour cell |
| **Venetoclax** | BCL-2 (anti-apoptotic) | CLL | Blocks BCL-2 → releases BAX → apoptosis |

**Tumour markers (biochemical):**

| Marker | Cancer | Notes |
|---|---|---|
| AFP | Hepatocellular carcinoma, Yolk sac tumour | Also elevated in pregnancy (normal) |
| CEA | Colorectal cancer (monitoring) | Not specific; non-small cell lung, gastric |
| PSA | Prostate cancer | Screening; monitoring |
| CA-125 | Ovarian cancer | Monitoring; elevated in endometriosis too |
| CA 19-9 | Pancreatic cancer | Also biliary, gastric |
| β-HCG | Choriocarcinoma, testicular germ cell tumours | Also normal pregnancy |
| LDH | Lymphoma, any cancer with high turnover | Non-specific |
| Calcitonin | Medullary thyroid carcinoma | Specific |
| Chromogranin A | Neuroendocrine tumours (carcinoid, pheochromocytoma) | — |

---

### The PYQ Trap

**PYQ (INI-CET May '25):** *BRCA1/2 mutation — best genetic test: Exome sequencing.* Since BRCA mutations are typically point mutations or small insertions/deletions, whole exome sequencing (NGS-based) detects them accurately. Not Southern blotting (large rearrangements), not FISH (chromosomal abnormalities), not standard PCR (doesn't sequence).

**Trap:** p53 mutations are NOT always loss-of-function. Gain-of-function p53 mutations PROMOTE cancer. But the most common p53 story in exams is: DNA damage → p53 activated → cell cycle arrest or apoptosis → if p53 is mutated → this doesn't happen → cancer.

**Warburg effect (PYQ May '25):** Cancer cells use aerobic glycolysis (↑ glucose uptake, ↑ lactate even in O₂) — driven by oncogenic signalling (MYC, HIF-1α, PKM2 isoform). This creates the PET scan signal (high FDG uptake in tumours).

---

## SM-9 | PURINE & PYRIMIDINE METABOLISM

**Clinical essence:** *Nucleotides must be synthesised de novo or salvaged from breakdown products. Failure in degradation causes gout; failure in salvage causes immunodeficiency; blocking synthesis is how we treat cancer and autoimmune disease.*

---

### The Irreducible Core

**Two pathways to make nucleotides:**

**De novo synthesis:**
- Purines: Built on ribose-5-phosphate scaffold (from HMP shunt); first complete purine = IMP (Inosine monophosphate) → AMP and GMP
- Pyrimidines: Ring built first (from carbamoyl phosphate + aspartate) → then added to ribose-5-P
- Rate-limiting step for purines: PRPP amidotransferase (inhibited by AMP, GMP — feedback)
- Rate-limiting step for pyrimidines: Carbamoyl phosphate synthetase II (cytoplasmic; inhibited by UTP)

**Salvage pathway:**
- Recycles free bases from DNA/RNA turnover
- Key enzymes: **HGPRT** (hypoxanthine-guanine phosphoribosyltransferase) — salvages Hx and Gua
- **APRT** — salvages adenine
- Converts base + PRPP → nucleoside monophosphate

**Purine degradation pathway:**
```
AMP → IMP → Hypoxanthine → Xanthine → Uric acid [Xanthine oxidase]
GMP → Guanine → Xanthine → Uric acid [Xanthine oxidase]
```
Uric acid is the final product in humans (no uricase). Excreted by kidney.

**Gout:** Uric acid supersaturation → monosodium urate crystals in joints → acute inflammation
- Primary: ↑ de novo purine synthesis or ↓ uric acid excretion
- Secondary: Cell lysis (chemotherapy, haemolytic anaemia) → ↑ nucleic acid turnover → ↑ uric acid
- **Xanthine oxidase inhibitors (Allopurinol):** Block last step → hypoxanthine and xanthine (more soluble) accumulate instead of uric acid

**Lesch-Nyhan Syndrome:**
- X-linked recessive; HGPRT absent
- Cannot salvage hypoxanthine → de novo synthesis unchecked → ↑ uric acid + ↑ PRPP
- Clinical: Gout + intellectual disability + **self-mutilation (lip/finger biting)** + choreoathetosis
- Why no alternative pathway works: Salvage pathway is the primary route in brain; brain cannot compensate with de novo synthesis fast enough

**HAT Medium and Hybridomas (PYQ-specific):**
- HAT = Hypoxanthine, Aminopterin, Thymidine
- Aminopterin blocks de novo purine AND pyrimidine synthesis
- Cells must use salvage pathway (HGPRT) to survive
- Myeloma cells (in hybridoma production) lack HGPRT → cannot survive in HAT medium
- Only hybridoma cells (myeloma + B cell fusion) with functional HGPRT survive → selected

**Pyrimidine degradation:**
- Cytosine → Uracil → β-Alanine (water-soluble, excreted — no crystal deposition problem)
- Thymine → β-Aminoisobutyric acid

**Key drug targets in purine/pyrimidine metabolism:**

| Drug | Target | Use |
|---|---|---|
| **Methotrexate** | DHFR (dihydrofolate reductase) → blocks THF → no dTMP, no purine synthesis | Cancer, RA, psoriasis |
| **5-FU** | Thymidylate synthase → no dTMP | Colorectal, breast cancer |
| **6-MP / Azathioprine** | HGPRT (paradoxically used as prodrug) + blocks purine synthesis | Leukaemia; immunosuppression |
| **Allopurinol** | Xanthine oxidase | Gout |
| **Febuxostat** | Xanthine oxidase (non-purine analogue) | Gout |
| **Mycophenolate** | Inosine monophosphate dehydrogenase (IMP → XMP; step to GMP) → ↓ guanosine for lymphocytes | Transplant immunosuppression |
| **Hydroxyurea** | Ribonucleotide reductase → ↓ deoxyribonucleotides | Cancer; sickle cell |

---

### The PYQ Trap

**PYQ (INI-CET Nov '23):** *HAT medium — hybridoma cells survive using purine SALVAGE pathway (HGPRT).* HAT blocks de novo synthesis; only cells with HGPRT survive. This is the selection mechanism in hybridoma technology for monoclonal antibody production.

**PYQ trap — Gout biochemistry:** Questions on gout may ask why chemotherapy causes hyperuricaemia: tumour lysis → massive cell death → nucleic acids released → degraded to uric acid → acute gout attack. Pre-treat with allopurinol + aggressive hydration (tumour lysis syndrome).

---

## SM-10 | MOLECULAR TECHNIQUES I — PCR & SEQUENCING

**Clinical essence:** *PCR is the clinician's magnifying glass — it amplifies a specific DNA sequence from almost nothing to millions of copies, making the impossible (detecting one viral genome in a blood sample) routine. Sequencing reads the letters. Every diagnostic test in modern medicine derives from these two tools.*

---

### The Irreducible Core

**PCR — the logic:**
PCR mimics replication, but with one crucial difference: it uses two synthetic primers flanking a specific target sequence, so only that specific region is amplified. After n cycles, you get 2ⁿ copies of the target.

**Three steps of one PCR cycle:**

| Step | Temperature | What Happens |
|---|---|---|
| **Denaturation** | 94–96°C | dsDNA melts into ssDNA (H-bonds broken) |
| **Annealing** | 50–65°C | Primers bind to complementary sequences on ssDNA (primer:template hybridisation) |
| **Extension** | 72°C | **Taq polymerase** extends from primer 5'→3' (optimum for Taq from Thermus aquaticus) |

**PCR mathematics:**
- After n cycles: 2ⁿ copies
- At cycle 25: 2²⁵ = ~33 million copies
- If X copies at cycle 26, then X/2 copies at cycle 25 (halved one cycle prior)

**Key reagents in PCR:**
1. DNA template (even a single copy works)
2. Two primers (specific to target)
3. dNTPs (deoxynucleotide triphosphates)
4. Taq polymerase (heat-stable DNA polymerase)
5. MgCl₂ (cofactor for Taq)
6. Buffer

**Variations of PCR:**

| PCR Type | Key Feature | Clinical Use |
|---|---|---|
| **RT-PCR** (Reverse Transcription PCR) | RNA → cDNA (via reverse transcriptase) → then PCR | HIV viral load, COVID-19 diagnosis, mRNA detection, gene expression |
| **Real-time PCR (qPCR)** | Fluorescent signal measured each cycle → quantifies starting material | HIV/HCV viral load; quantitative gene expression; BEST for quantifying DNA/RNA |
| **Multiplex PCR** | Multiple primer pairs in one tube → amplifies multiple targets simultaneously | STI panels, respiratory virus panels |
| **Allele-specific PCR (ARMS)** | Primers specific to mutant allele → only amplifies if mutation present | Sickle cell carrier detection; KRAS mutation testing |
| **Nested PCR** | Two rounds: outer primers, then inner primers on first PCR product | Increased sensitivity for TB, malaria |
| **Digital PCR** | Partitions sample into thousands of droplets → absolute quantification | Liquid biopsy; rare mutation detection |

**Sanger Sequencing — chain termination method:**
```
Ingredients: DNA template + primer + DNA pol + dNTPs + ddNTPs (fluorescently labelled, 4 colours)
Process: ddNTPs randomly incorporated → chain termination at every possible position
Result: Set of fragments of all lengths, each ending in a known base → run on capillary electrophoresis → sequence read from chromatogram
```
- Gold standard for single-gene sequencing (1–1000 bp)
- Used for: HIV drug resistance genotyping; single-gene disorder confirmation; Sanger validation of NGS findings

**Next-Generation Sequencing (NGS):**
- Massively parallel sequencing of millions of fragments simultaneously
- Types: Whole Genome Sequencing (WGS), Whole Exome Sequencing (WES), Targeted panels
- **WES is the best test for BRCA1/2 (point mutations)** — confirmed by PYQ
- Revolutionised: Cancer genomics, rare disease diagnosis, prenatal testing (NIPT), pharmacogenomics

---

### The Clinical Bridge

| Clinical Question | PCR/Sequencing Application |
|---|---|
| **Is this patient HIV-positive?** | HIV serology (ELISA) first; RT-PCR for RNA confirms; qPCR for viral load monitoring |
| **Does this TB sputum have resistance?** | GeneXpert (real-time PCR) — detects MTB + rifampicin resistance in 2 hours |
| **Is this baby a CF carrier?** | Allele-specific PCR for CFTR mutations |
| **What is the BRCA status?** | WES (NGS) — best single test |
| **Ewing's sarcoma EWSR1 fusion?** | RT-PCR (detects fusion mRNA) — or FISH |
| **Prenatal chromosomal abnormality?** | QF-PCR (rapid) for trisomies 13, 18, 21 + sex chromosomes |
| **Tumour mutation burden?** | NGS panel |
| **COVID-19 diagnosis** | RT-qPCR (NAAT) |

---

### The PYQ Trap

**PYQ (INI-CET Nov '25):** *PCR steps in order: Denaturation → Annealing → Extension.* Answer B. Hybridization is not a step (it's another word for annealing — this is the trap). The precise temperature sequence is what distinguishes PCR from random heating.

**PYQ (INI-CET May '25):** *PCR produces X amplicons at cycle 26 → half the copies were at cycle 25.* Because 2ⁿ → 2²⁵ = X/2. One cycle earlier = exactly half.

**PYQ (INI-CET Nov '21):** *Best method to QUANTIFY DNA or RNA = Real-time PCR (qPCR).* Not standard PCR (which is qualitative/semi-quantitative), not Northern blotting (qualitative). qPCR is gold standard for quantification.

**PYQ (INI-CET May '25):** *Best test for BRCA1/2 = Exome Sequencing.* Not Southern blot (for large deletions), not FISH (for chromosomal rearrangements). Point mutations need sequencing.

**The clinical scenario-to-technique map (exam favourite):**
- Detect a FUSION GENE → RT-PCR (mRNA) or FISH (DNA)
- QUANTIFY viral load → qPCR (RT-PCR + real-time)
- SEQUENCE a gene → Sanger (single gene) or NGS (multiple genes)
- DIAGNOSE aneuploidy → FISH or QF-PCR or array CGH
- DETECT DNA-protein interaction → DNA footprinting
- DIAGNOSE genetic disease carrier (rapid) → QF-PCR or allele-specific PCR

---

## SM-11 | MOLECULAR TECHNIQUES II — BLOTTING, FISH & MICROARRAY

**Clinical essence:** *Blotting techniques are the body's molecular snapshot — they tell you what DNA, RNA, or protein is present and at what size. FISH tells you where a gene sits on a chromosome and whether it's been rearranged. Know the SNOW DROP mnemonic and you'll never confuse them again.*

---

### The Irreducible Core

**The Blotting Techniques — SNOW DROP:**

| Technique | Target | Probe/Detection | Clinical Use |
|---|---|---|---|
| **Southern Blot** | **DNA** | Labelled DNA/RNA probe | RFLP analysis; detect gene deletions/rearrangements; triplet repeat sizing; historically used for HIV diagnosis |
| **Northern Blot** | **RNA** | Labelled DNA/RNA probe | Gene expression analysis; detect mRNA size |
| **Western Blot** | **Protein** | Antibody (primary + secondary) | Confirmatory HIV test (detects anti-HIV antibodies); detect specific proteins; confirm diagnosis of Lyme disease, Hepatitis |

**Mnemonic: SNOW DROP**
- **S**outhern = D**N**A (snow is white like the DNA band)
- **N**orthern = R**N**A  
- **W**estern = Protein (W = **W**ork out = Protein)
- Or simply: S(DNA), N(RNA), W(Protein) → alphabetical order of target complexity

**Southwestern Blot:** DNA + protein interaction (detects DNA-binding proteins)
**Eastern Blot:** Post-translational modifications (lipids/phosphorylations)
**Far-Western Blot:** Protein-protein interactions

**Procedure of Southern Blot:**
1. Restriction enzyme digestion of DNA → fragments
2. Gel electrophoresis → separation by size
3. Transfer (blotting) to nitrocellulose membrane
4. Hybridisation with labelled probe (complementary to target sequence)
5. Autoradiography → band at position = target fragment size

**RFLP (Restriction Fragment Length Polymorphism):**
- Restriction enzymes cut at specific sequences
- If a mutation CREATES or DESTROYS a restriction site → different fragment sizes
- Used for: Carrier detection (sickle cell — HincII or MstII cuts normal β-globin but not sickle allele), linkage analysis, forensics
- RFLP detects alterations in DNA SEQUENCE (at restriction site level) — PYQ confirmed

**Fluorescence In Situ Hybridisation (FISH):**
- Fluorescently labelled probe hybridises to specific chromosomal region
- Viewed under fluorescence microscope on metaphase chromosomes or interphase nuclei
- Detects: Deletions, duplications, translocations, aneuploidy, gene amplification

| FISH Application | What's Seen | Example |
|---|---|---|
| Gene deletion | Loss of signal | 22q11 deletion (DiGeorge) |
| Gene amplification | Multiple/large signal | HER2 amplification in breast cancer |
| Translocation (classic 2-colour) | Separation of paired signals | t(9;22) in CML |
| Fusion gene (dual-fusion FISH) | Yellow signal from red+green fusion | EWSR1-FLI1 in Ewing sarcoma |
| Aneuploidy detection | Number of signals = chromosome count | Trisomy 21 (3 signals) |

**PYQ-specific: Ewing's sarcoma EWSR1 fusion (INI-CET May '22):** Multi-colour FISH uses different coloured probes for exons flanking the fusion breakpoint. When the fusion occurs, the two probes come together → overlap → **yellow signal** (red + green = yellow in dual-fusion FISH).

**Comparative Genomic Hybridisation (Array CGH):**
- Detects copy number variations (CNVs) across entire genome
- Patient DNA (labelled red) + Reference DNA (labelled green) → hybridised to microarray
- Regions of gain: ↑ red; regions of loss: ↑ green
- Best test for: detecting small chromosomal deletions/duplications not visible on karyotype

**Microarray (Gene Expression Array):**
- Thousands of DNA probes on a chip → hybridise labelled cDNA (from patient's mRNA)
- Detects which genes are expressed (and at what level) in a tissue
- Used in: Cancer subtyping (breast cancer PAM50), pharmacogenomics, research

**Other techniques (examable):**

| Technique | What It Detects | Key Feature |
|---|---|---|
| **DNA Fingerprinting** | Individual's unique VNTR/STR pattern | Forensics, paternity testing |
| **DNA Footprinting** | DNA-protein interaction | DNase I protection assay |
| **QF-PCR** | Aneuploidy (rapid prenatal) | Quantitative fluorescent PCR of STRs near specific chromosomes |
| **Pyrosequencing** | Real-time DNA sequencing by pyrophosphate release | Detects sequence variation; used in microbiology |
| **Karyotype (G-banding)** | Chromosomal number + gross structure | Down syndrome, CML (Ph chromosome) |
| **C-banding** | Centromeric heterochromatin | Identify dicentric chromosomes, centromere positions |

---

### The Clinical Bridge

| Clinical Scenario | Technique of Choice |
|---|---|
| Confirm HIV infection (after ELISA screen) | Western Blot (detects anti-HIV antibody bands) |
| Detect HER2 amplification in breast tumour | FISH (gold standard) or IHC (screening) |
| Rapid prenatal diagnosis of trisomy 21 | QF-PCR (result in 24–48 hrs vs karyotype's 2 weeks) |
| Diagnose DiGeorge syndrome (22q11 deletion) | FISH (deletion too small for karyotype) |
| Detect EWSR1-FLI1 fusion in Ewing's sarcoma | RT-PCR or FISH |
| Identify restriction site mutation (sickle cell carrier) | RFLP/Southern blot |
| Gene expression profiling of tumour | Microarray |
| Map entire chromosomal abnormalities | Array CGH |

---

### The PYQ Trap

**PYQ (INI-CET May '25):** *Southern → DNA; Northern → RNA; Western → Protein.* SNOW DROP. The question asked for the "correct order" — answer A. This appeared in multiple exam sittings.

**PYQ (INI-CET May '22):** *EWSR1 fusion gene → yellow fluorescence = FISH.* Dual-colour FISH probes (red + green) flank the EWSR1 locus. Normal: two separate signals. Fusion: probes brought together → yellow.

**PYQ (INI-CET May '23):** *Methods that detect alterations in DNA sequence: RFLP and Pyrosequencing.* RFLP detects restriction site changes; pyrosequencing reads actual sequence. Flow cytometry = cell analysis (not sequence). FISH = chromosomal location/number (not sequence changes per se).

**PYQ (INI-CET Nov '22):** *G-banding and C-banding:* G-banding uses Giemsa stain → reveals chromosome banding pattern for karyotyping. C-banding stains constitutive **heterochromatin** at centromeres → identifies dicentric chromosomes (two centromeres).

**Exam trap:** DNA fingerprinting ≠ DNA footprinting.
- Fingerprinting: Identifies individuals (VNTR/STR profiling — forensics)
- Footprinting: Identifies where proteins bind DNA (DNase protection — research)

---

## SM-12 | RECOMBINANT DNA TECHNOLOGY & GENE THERAPY

**Clinical essence:** *Recombinant DNA technology is the ability to cut, join, amplify, and express DNA from different organisms. It underpins every modern biopharmaceutical (insulin, erythropoietin, vaccines) and gene therapy. CRISPR has made precision genome editing routine.*

---

### The Irreducible Core

**The molecular toolkit:**

| Tool | Function | Clinical Product |
|---|---|---|
| **Restriction endonucleases** | Cut dsDNA at specific 4–8 bp palindromic sequences → "sticky ends" or "blunt ends" | Foundation of cloning |
| **DNA ligase** | Joins sticky ends (seals phosphodiester bonds) | Creates recombinant DNA |
| **Reverse transcriptase** | RNA → cDNA (for cloning genes from mRNA; cDNA has no introns) | cDNA library; RT-PCR |
| **Alkaline phosphatase** | Removes 5'-phosphate from vector → prevents self-ligation | Increases cloning efficiency |
| **Terminal transferase** | Adds homopolymer tails to DNA ends (poly-G/poly-C) | Cohesive end generation |
| **Taq polymerase** | Heat-stable DNA pol for PCR | PCR amplification |
| **T4 DNA polymerase** | Blunt-end generation; nick translation | Cloning |

**The process of recombinant DNA (gene cloning):**
```
1. Isolate gene of interest (PCR or restriction digestion)
2. Cut vector + insert with same restriction enzyme → complementary sticky ends
3. Ligate insert into vector (plasmid, phage, viral vector)
4. Transform into host cell (bacteria: heat shock; mammalian: electroporation, lipofection)
5. Select transformed colonies (antibiotic resistance marker in vector)
6. Confirm insert (PCR, restriction digest, sequencing)
7. Express protein (induce promoter → protein production)
```

**Vectors used in cloning:**
| Vector | Insert Size | Use |
|---|---|---|
| Plasmid | <10 kb | Small gene cloning; expression |
| Bacteriophage λ | 10–25 kb | Genomic library |
| Cosmid | 35–45 kb | Genomic library |
| BAC (Bacterial Artificial Chromosome) | 100–300 kb | Human Genome Project |
| YAC (Yeast Artificial Chromosome) | 100–2000 kb | Very large inserts |
| Viral vectors (for gene therapy) | Variable | In vivo gene delivery |

**Libraries:**
- Genomic library: All DNA of an organism (includes introns)
- cDNA library: Made from mRNA via reverse transcriptase (contains only expressed genes; no introns) → used to clone the coding sequence of a gene

**CRISPR-Cas9 — the revolution:**
- Guide RNA (gRNA) directs Cas9 nuclease to complementary DNA sequence
- Cas9 creates double-strand break
- Cell repairs via NHEJ (error-prone → gene knockout) or HDR (precise → gene correction)
- Clinical applications: Haemoglobinopathies (SCD, β-thalassaemia — BCL11A enhancer editing to ↑ HbF), CAR-T cell engineering, ex vivo correction of mutations

**PYQ enzymes in recombinant DNA technology:**
All of the following are used in recombinant DNA technology:
- **Alkaline phosphatase** — prevents vector self-ligation
- **Terminal transferase** — adds homopolymer tails
- **CRISPR-Cas9** — targeted genome editing

**Gene Therapy approaches:**

| Strategy | Mechanism | Example |
|---|---|---|
| **Gene addition** (ex vivo) | Patient cells removed → gene added in lab → cells returned | ADA-SCID (adenosine deaminase deficiency) with viral vector |
| **Gene editing** (in vivo or ex vivo) | CRISPR corrects mutation directly | Casgevy (Exa-cel) for SCD/β-thalassaemia (2023 approval) |
| **RNA-based therapy** (in vivo) | siRNA or ASO silences disease gene | Patisiran (TTR amyloidosis); Nusinersen (SMA) |
| **Oncolytic viruses** | Viruses engineered to infect and lyse cancer cells | T-VEC (talimogene laherparepvec) for melanoma |
| **CAR-T therapy** | Patient T cells engineered with chimeric antigen receptor | Tisagenlecleucel for B-cell ALL; axicabtagene for DLBCL |

**Isolating a desired DNA fragment (PYQ):**
Correct sequence: Lysis → Denaturation → Hybridisation → Elution
- Lysis: Break open cells to release DNA
- Denaturation: Separate dsDNA to ssDNA
- Hybridisation: Add complementary probe to bind target sequence
- Elution: Separate bound (target) from unbound

---

### The Clinical Bridge

**Biopharmaceuticals from recombinant DNA:**
- Recombinant human insulin (E. coli) — replaced animal insulin
- Recombinant erythropoietin — anaemia of CKD
- Recombinant Factor VIII — haemophilia A
- Recombinant hepatitis B surface antigen — HepB vaccine
- Recombinant tPA — thrombolysis
- Recombinant growth hormone — GH deficiency

---

### The PYQ Trap

**PYQ (INI-CET Nov '24):** *Which enzymes are used in recombinant DNA technology? Phosphatase + terminal transferase + CRISPR-Cas9 = ALL of the above.* This tests breadth of knowledge — all three are legitimate molecular tools used in gene cloning/editing.

**PYQ (INI-CET May '22):** *Correct sequence for isolating a desired DNA fragment: Lysis → Denaturation → Hybridisation → Elution.* Not denaturation first — cells must be lysed first to release DNA before you can denature it.

**PYQ (INI-CET May '22):** *Human Genome Project: total genes ~20,500.* The project initially estimated 30,000–40,000 genes; the current accepted figure is ~20,500 protein-coding genes. NGS was NOT used in the original HGP (it was done with Sanger sequencing on BAC clones). This is why a question stating "NGS was used" is the FALSE statement about the HGP.

---

## SM-13 | MITOCHONDRIAL GENETICS — THE EXCEPTION TO EVERY RULE

**Clinical essence:** *Mitochondrial DNA plays by different rules — different codons, maternal inheritance, heteroplasmy, and threshold effects. Knowing these exceptions is enough to answer every mitochondrial genetics question.*

---

### The Irreducible Core

**Mitochondrial DNA (mtDNA) features:**
- 16,569 bp circular, double-stranded DNA
- Encodes: 13 proteins (all ETC/ATP synthase subunits), 22 tRNAs, 2 rRNAs
- Exclusively maternal inheritance (sperm mitochondria are destroyed at fertilisation)
- Multiple copies per cell (hundreds to thousands)
- **No protective histones; no introns; compact** → high mutation rate (10× nuclear DNA)

**Genetic code differences in mitochondria (PYQ-critical):**

| Codon | Standard code | Mitochondrial code |
|---|---|---|
| UGA | STOP | **Tryptophan** |
| AUA | Isoleucine | **Methionine** |
| AGA | Arginine | **STOP** |
| AGG | Arginine | **STOP** |

**Heteroplasmy and threshold effect:**
- Each cell has many mtDNA copies; some can be mutant, some normal = **heteroplasmy**
- When % mutant mtDNA exceeds a threshold (~60–90%) → clinical disease manifests
- Different tissues have different thresholds → explains variable expression
- Genetic drift in daughter cells → some cells become purely mutant (homoplasmic)

**Key mitochondrial diseases:**

| Disease | Mutation | Features |
|---|---|---|
| **MELAS** (Mitochondrial Encephalomyopathy, Lactic Acidosis, Stroke-like episodes) | m.3243A>G (MT-TL1 — tRNA Leu) | Strokes before 40, elevated lactate, diabetes, hearing loss |
| **MERRF** (Myoclonic Epilepsy with Ragged Red Fibres) | m.8344A>G (MT-TK — tRNA Lys) | Myoclonic epilepsy, ataxia, ragged red fibres on Gomori trichrome stain |
| **LHON** (Leber Hereditary Optic Neuropathy) | Complex I subunit mutations | Acute painless central vision loss in young males; maternal inheritance |
| **Kearns-Sayre** | Large deletion | Ophthalmoplegia, retinal pigmentation, cardiac conduction block; onset <20 |
| **Pearson syndrome** | Large deletion | Sideroblastic anaemia, exocrine pancreatic failure in infancy |

**Inheritance pattern:**
- Maternal (no paternal contribution)
- All children of an affected mother are at risk; children of an affected father are not
- Does NOT follow Mendelian ratios
- Can still have variable expression (heteroplasmy + threshold)

**Mitochondrial ribosomes:**
- 55S ribosomes in animals (28S + 39S subunits)
- Sensitive to some antibiotics used clinically (aminoglycosides, linezolid, chloramphenicol) — explains drug toxicity to mitochondria-rich tissues (cochlea → ototoxicity, optic nerve → optic neuropathy)

---

### The Clinical Bridge

| Scenario | Mitochondrial Connection |
|---|---|
| **Aminoglycoside ototoxicity** | Mitochondrial ribosome (similar to prokaryotic 70S) is affected → cochlear hair cells (high energy demand) damaged → irreversible deafness; m.1555A>G mutation greatly increases susceptibility |
| **Linezolid toxicity** | Inhibits mitochondrial ribosome → lactic acidosis, peripheral neuropathy, optic neuropathy with prolonged use |
| **Metformin lactic acidosis** | Complex I inhibition → ETC impaired → ↑ NADH → lactic acidosis (SM-3 of Pillar 1) |
| **Ragged red fibres** | Accumulation of dysfunctional mitochondria in muscle fibres → subsarcolemmal accumulation → Gomori trichrome stain → "ragged red" appearance |

---

### The PYQ Trap

**PYQ (INI-CET Nov '21):** *Mitochondrial genetic code: UGA codes for Tryptophan (not a stop codon); mitochondrial DNA is inherited ONLY from the mother; differences exist in codon usage compared to nuclear genome.*

**Key rule:** All questions about maternal inheritance = mitochondrial genetics. All questions about different codon usage = mitochondrial genetic code exceptions. Know the 4 codon differences (UGA, AUA, AGA, AGG).

---

# END-OF-MODULE INTEGRATION CASE

## THE BRCA1 PATIENT: From Mutation to Diagnosis to Treatment

### *"How does understanding the information module change one patient's entire clinical journey?"*

---

**The Patient:** Meena, 38 years old. Her mother and maternal aunt both had breast cancer in their 40s. Her maternal cousin had ovarian cancer at 45. A family history review triggers a referral to a clinical geneticist.

---

**STEP 1: Risk Assessment — Using Family Pedigree and Molecular Epidemiology**

Three first-degree/second-degree relatives with breast or ovarian cancer on the maternal side → fulfils criteria for hereditary breast-ovarian cancer syndrome. Likely autosomal dominant.

Relevant genetics:
- BRCA1 (17q21) and BRCA2 (13q12–q13) are tumour suppressor genes
- Function: Homologous recombination repair of double-strand breaks (SM-6)
- Inheritance: Autosomal dominant; one mutant allele inherited → second hit (somatic) needed for cancer
- Penetrance: BRCA1 carrier: ~72% lifetime breast cancer risk; ~44% ovarian cancer risk

---

**STEP 2: Genetic Testing — Which Technique and Why?**

Order: **Whole Exome Sequencing (NGS)** — the best single genetic test for BRCA1/2.

Why NOT other tests:
- Not Southern blot (only detects large rearrangements — most BRCA mutations are point mutations or small indels)
- Not FISH (detects chromosomal-level changes; BRCA mutations are at sequence level)
- Not standard PCR (amplifies but doesn't sequence)
- Not karyotype (too low resolution)

WES reads all exons of all protein-coding genes → detects point mutations, small insertions/deletions, splice site mutations in BRCA1/2.

**Result:** Pathogenic variant found: BRCA1 c.5266dupC (5382insC) — a frameshift insertion → premature stop codon → truncated BRCA1 protein → non-functional HR repair.

---

**STEP 3: Understanding the Molecular Consequence**

Meena has ONE mutant BRCA1 allele (inherited). Her cells currently have one functional copy of BRCA1.

For cancer to develop, the second allele must be inactivated (Loss of Heterozygosity, LOH) in a breast or ovarian cell. When both copies fail:
- HR is absent → DSBs not repaired → chromosomal instability → mutations accumulate → cancer

The tumour suppressor concept (SM-8): BRCA1 is a classic two-hit tumour suppressor. Germline hit 1 + somatic hit 2 → cancer.

**Molecular consequence of the 5382insC mutation:**
- Frameshift → new stop codon downstream
- Truncated BRCA1 protein lacking BRCT domain (needed for interaction with DNA damage response proteins)
- BRCA1 cannot bind PALB2-BRCA2 → homologous recombination cannot proceed
- DSBs repaired by error-prone NHEJ instead → accumulation of mutations

---

**STEP 4: Clinical Management — Connecting Molecular Biology to Treatment**

**Surveillance:** Annual MRI breast (more sensitive than mammogram in dense breast) + CA-125 + transvaginal ultrasound (ovarian surveillance).

**Risk-reducing surgery:** Bilateral prophylactic mastectomy (reduces risk by ~90%) and salpingo-oophorectomy (reduces ovarian cancer risk by ~97% + reduces breast cancer risk by ~50%).

**If cancer develops — PARP inhibitors (Olaparib):**
This is the elegant molecular logic of synthetic lethality:
- BRCA1 is absent in tumour cells → HR repair is defective
- PARP normally repairs single-strand breaks via base excision repair
- Block PARP (Olaparib) → SSBs become DSBs at replication fork → tumour cell cannot repair DSBs (no HR) → tumour cell dies
- Normal cells have one functional BRCA1 allele → can survive temporary PARP inhibition
- Net result: Selective tumour cell killing

**Genetic counselling for relatives:**
- Meena's children each have 50% chance of inheriting the mutation (autosomal dominant)
- Her brother's daughters are also at risk (BRCA2 also causes male breast cancer — less relevant for BRCA1)
- Testing: Predictive (cascade) testing in relatives — single-site PCR or Sanger sequencing for the known familial mutation (faster, cheaper than WES once mutation identified)

---

**STEP 5: The Molecular Map — All SM Concepts in One Patient**

```
Family history → Autosomal dominant pattern (SM-8, two-hit model)
        ↓
WES ordered → Nucleotide sequencing (SM-10: NGS)
        ↓
5382insC found → Frameshift mutation → premature stop codon (SM-5: mutation types)
        ↓
BRCA1 truncated → HR repair absent (SM-6: DNA repair systems)
        ↓
DSBs accumulate in future cancer cell → Chromosomal instability (SM-2, SM-7)
        ↓
Cell cycle checkpoints fail (p53 also later mutated) (SM-7, SM-8)
        ↓
Cancer develops (two-hit model; Loss of heterozygosity) (SM-8)
        ↓
If cancer: PARP inhibitor (Olaparib) → Synthetic lethality (SM-6 + SM-8)
        ↓
Relatives tested: Single-site Sanger sequencing (SM-10)
        ↓
If positive relative: Prophylactic surgery / surveillance
```

---

## MODULE COMPLETION CHECKLIST

After completing this module, you should be able to:

- [ ] Draw the difference between purine and pyrimidine structure and explain which pairs with which
- [ ] Explain why ddNTPs cause chain termination in Sanger sequencing
- [ ] List all enzymes of the replisome in order and name an antibiotic/cancer drug that targets each
- [ ] Explain why the lagging strand requires Okazaki fragments
- [ ] Name all 3 RNA polymerases in eukaryotes and their products
- [ ] List the post-transcriptional modifications of pre-mRNA and explain what happens if splicing fails
- [ ] Name the 3 stop codons and the mitochondrial exception (UGA = Trp)
- [ ] Match each antibiotic to its ribosomal target (30S vs 50S) and mechanism
- [ ] Distinguish the 5 DNA repair pathways by damage type, enzymes, and cancer syndrome
- [ ] Explain the two-hit hypothesis using Rb and BRCA1 as examples
- [ ] List 6 oncogenes with their activation mechanism and targeted drug
- [ ] Explain why PCR cycle n−1 always has exactly half the copies of cycle n
- [ ] Match Southern/Northern/Western blot to DNA/RNA/Protein without thinking (SNOW DROP)
- [ ] Explain FISH dual-fusion yellow signal for EWSR1 in Ewing sarcoma
- [ ] Explain HAT medium selection and the role of HGPRT in hybridoma survival
- [ ] Explain synthetic lethality of PARP inhibitors in BRCA1-mutant cancers
- [ ] List 4 mitochondrial genetic code exceptions and name a mitochondrial disease for each inheritance pattern question
- [ ] Explain why WES is the best test for BRCA1/2 but FISH is best for HER2 amplification
- [ ] Explain the Warburg effect at the oncogene level (MYC, HIF-1α, PKM2)
- [ ] Trace a BRCA1 patient's journey from family history to PARP inhibitor therapy through the molecular biology

---

*Cross-references to other Pillars:*
- *Vitamin B12 and uracil incorporation into DNA (thymidylate synthesis) → Pillar 4 (B12, folate)*
- *5-FU and methotrexate mechanisms (thymidylate synthase, DHFR) → links to Pillar 3 enzyme kinetics*
- *Nucleotide synthesis uses HMP shunt products (ribose-5-P, NADPH) → Pillar 1 (SM-6)*
- *Oncogene products as targets for targeted therapy → connects to Pillar 4 (receptor signalling, second messengers)*
- *Collagen gene mutations (osteogenesis imperfecta) → Pillar 3 (protein structure)*
