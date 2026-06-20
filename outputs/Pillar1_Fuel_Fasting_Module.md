# PILLAR 1 — THE FUEL & FASTING MODULE
### Energy Homeostasis: From Meal to Starvation

> **Framing principle:** Every pathway in this module is the body answering one question — *"Where do I get ATP right now, and what do I do with the fuel I have in excess?"* The insulin:glucagon ratio is the switch. Everything else is the wiring.

---

## OPTIMISED LEARNING SEQUENCE

The order below is deliberate. Each sub-module assumes the previous and sets up the next. Do not reorder.

```
SM-1  The Master Switch (Insulin-Glucagon Axis)
  ↓
SM-2  Glucose Entry & Glycolysis
  ↓
SM-3  Pyruvate at the Crossroads
  ↓
SM-4  The TCA Cycle
  ↓
SM-5  The Electron Transport Chain & Oxidative Phosphorylation
  ↓
SM-6  The HMP Shunt (Pentose Phosphate Pathway)
  ↓
SM-7  Glycogen Metabolism & Storage Diseases
  ↓
SM-8  Gluconeogenesis, Cori Cycle & Glucose-Alanine Cycle
  ↓
SM-9  Fed-State Lipogenesis (Fatty Acid Synthesis)
  ↓
SM-10 Cholesterol Synthesis, Lipoproteins & Dyslipidemias
  ↓
SM-11 Beta-Oxidation & Special Oxidations
  ↓
SM-12 Ketogenesis, Ketolysis & DKA Biochemistry
  ↓
SM-13 Integrated Starvation — The Hour-by-Hour Fuel Switch
  ↓
SM-14 Diabetes Mellitus — The Complete Metabolic Story
  ↓
SM-15 Lipid Disorders, Eicosanoids, Alcohol & Fatty Liver
  ↓
END   Clinical Map — The DKA Detective Case
```

---

## SM-1 | THE MASTER SWITCH: Insulin-Glucagon Axis

**Clinical essence:** *The single metabolic decision that defines fed, fasted, and diabetic states — and determines whether every enzyme in this module is ON or OFF.*

---

### The Irreducible Core

The body has only two macro-metabolic states:

| | **FED STATE** | **FASTED STATE** |
|---|---|---|
| **Signal** | ↑ Insulin (from β-cells) | ↑ Glucagon (from α-cells) |
| **Ratio** | Insulin:Glucagon HIGH | Insulin:Glucagon LOW |
| **Liver does** | Takes up glucose, stores glycogen, makes fat | Exports glucose, makes ketones |
| **Adipose does** | Takes up fatty acids, stores TAG | Releases fatty acids (lipolysis) |
| **Muscle does** | Takes up glucose (GLUT4), stores glycogen | Burns fatty acids and ketones |

**The second messenger cascade (Glucagon):**
Glucagon → Gs-coupled GPCR → ↑ adenylyl cyclase → ↑ cAMP → ↑ PKA → phosphorylates target enzymes

PKA phosphorylation results:
- **Activates:** Glycogen phosphorylase kinase → Glycogen phosphorylase (→ glycogenolysis ↑)
- **Activates:** Hormone-sensitive lipase (→ lipolysis ↑)
- **Inhibits:** Glycogen synthase (→ glycogen synthesis ↓)
- **Inhibits:** PFK-2 (→ ↓ F-2,6-BP → ↓ PFK-1 → glycolysis ↓, gluconeogenesis ↑)

**Insulin action (major targets):**
- Promotes GLUT4 translocation to membrane in muscle and adipose
- Activates protein phosphatase → dephosphorylates the same enzymes above (reverses glucagon effects)
- Activates ACC (acetyl-CoA carboxylase) → fatty acid synthesis ↑
- Activates lipoprotein lipase (LPL) on capillary endothelium → takes up fatty acids from VLDL/chylomicrons

**GLUT transporters — must memorise:**

| Transporter | Location | Key Feature |
|---|---|---|
| GLUT1 | RBC, brain (basal), placenta | Always ON; low Km |
| GLUT2 | Liver, pancreatic β-cell, intestine | High Km — glucose sensor |
| GLUT3 | Neurons | Very high affinity; brain's fuel receptor |
| GLUT4 | Muscle, adipose, heart | **Insulin-dependent** — the clinically crucial one |
| GLUT5 | Intestine, testis | Fructose transporter |

**Why GLUT2 in β-cells matters clinically:** GLUT2 has a HIGH Km — it only lets glucose in when blood glucose is high. This makes the β-cell a glucose sensor. Glucokinase (not hexokinase) phosphorylates this glucose → β-cell detects the meal and secretes insulin. This is the logic behind how sulfonylureas (glibenclamide) work — they close KATP channels and force insulin secretion independent of glucose.

---

### The Clinical Bridge

| Pathology | Mechanism at the Switch Level |
|---|---|
| **Type 1 DM** | No insulin → GLUT4 absent from membranes; glucagon unopposed; HSL runs unchecked |
| **Type 2 DM** | Insulin resistance → GLUT4 fails to translocate despite normal/high insulin |
| **Hypoglycemia** | Insulin excess (insulinoma, sulfonylurea overdose) → GLUT4 overactive, glucose crashes |
| **DM + VLDL ↑** | LPL requires insulin; in DM, LPL is inhibited + HSL is activated → ↑ FFA → ↑ hepatic VLDL production |
| **Metformin** | Activates AMPK → inhibits hepatic gluconeogenesis; also improves insulin sensitivity |

---

### The PYQ Trap

**PYQ (INI-CET Nov '24):** *In a patient with diabetes mellitus, liver production of VLDL increases due to:*
- **Reasoning tested:** In DM, insulin fails → LPL (which normally breaks down VLDL) is **inhibited**, and HSL (which releases FFA from adipose) is **activated**. More FFA floods the liver → more VLDL packaged and exported. The answer is: decreased LPL action + increased HSL action.
- **Trap:** Students confuse LPL (on endothelium, clears VLDL) with HSL (inside adipocytes, mobilises stored fat). Both are dysregulated in DM, but in opposite directions.

**PYQ (INI-CET Nov '22):** *Which of the following tissues is dependent on insulin for glucose uptake?*
- Answer: Muscle and adipose (GLUT4 tissues). Brain, RBC, liver do NOT require insulin for glucose uptake.

---

## SM-2 | GLUCOSE ENTRY & GLYCOLYSIS

**Clinical essence:** *Ten steps, three irreversible checkpoints — the logic of why glycolysis cannot simply run backwards, and where every clinically tested enzyme lives.*

---

### The Irreducible Core

**Glycolysis converts 1 glucose → 2 pyruvate + 2 ATP (net) + 2 NADH**

The pathway has **3 irreversible (regulated) steps** — these are the checkpoints and the rate-limiting enzymes:

| Step | Enzyme | Activators | Inhibitors | Clinical note |
|---|---|---|---|---|
| Glucose → G6P | **Hexokinase** (tissues) / **Glucokinase** (liver, β-cell) | — | G6P (hexokinase) | Glucokinase: NOT inhibited by G6P; feeds into glucose storage in liver |
| F6P → F1,6-BP | **Phosphofructokinase-1 (PFK-1)** | AMP, F-2,6-BP, Pi | ATP, citrate | RATE-LIMITING STEP of glycolysis |
| PEP → Pyruvate | **Pyruvate kinase (PK)** | F-1,6-BP (feedforward) | ATP, alanine | PK deficiency → haemolytic anaemia |

**F-2,6-bisphosphate: the master regulator of PFK-1**
- Made by PFK-2 (bifunctional enzyme): **Insulin** → dephosphorylates PFK-2 kinase domain ON → ↑ F-2,6-BP → ↑ PFK-1 → glycolysis ↑
- **Glucagon** → phosphorylates PFK-2 → phosphatase domain active → ↓ F-2,6-BP → ↓ PFK-1 → glycolysis ↓, gluconeogenesis ↑

**Energy accounting of glycolysis:**

| Phase | ATP change |
|---|---|
| Investment (steps 1–5) | –2 ATP |
| Payoff (steps 6–10) | +4 ATP |
| **Net** | **+2 ATP** |
| NADH produced | 2 × 2.5 ATP (via ETC) if aerobic |

**The Rapoport-Luebering Shunt (RBCs only):**
In red blood cells, 1,3-BPG can be diverted → 2,3-BPG (by bisphosphoglycerate mutase) instead of producing ATP via phosphoglycerate kinase (PGK). This is a deliberate ATP sacrifice to produce 2,3-BPG, which stabilises the T-state (deoxy) of haemoglobin and promotes O₂ delivery to tissues.

**PYQ-critical logic:** If PGK is deficient → 1,3-BPG cannot proceed normally → flux increases through the Rapoport-Luebering shunt → **↑ 2,3-BPG**.

**Anaerobic glycolysis:**
In tissues lacking mitochondria (RBCs) or under hypoxia: pyruvate → **lactate** (by LDH), regenerating NAD⁺ to keep glycolysis running. Net yield: only 2 ATP/glucose. Lactate goes to liver (Cori cycle — see SM-8).

**Warburg Effect (cancer cells):** Cancer cells preferentially use aerobic glycolysis (glucose → lactate even in O₂-rich conditions). Driven by PKM2 isoform (less efficient pyruvate kinase), which creates a "bottleneck" that channels glycolytic intermediates towards biosynthesis (nucleotides, amino acids) rather than maximal ATP production. This supports rapid cell division.

---

### The Clinical Bridge

| Condition | Enzyme/Step Affected | Result |
|---|---|---|
| **Pyruvate kinase deficiency** | PK (step 10) | Haemolytic anaemia; ↑ 2,3-BPG (because F-1,6-BP accumulates → activates the mutase shunt) |
| **PGK deficiency** | PGK (step 7) | ↑ 2,3-BPG (flow diverted to Rapoport-Luebering shunt) |
| **Cancer (Warburg effect)** | PKM2 isoform | Aerobic lactate production; ↑ FDG-PET uptake (high glucose demand) |
| **Fructose intolerance / fructosuria** | Fructokinase / aldolase B | Fructose accumulates; aldolase B deficiency → phosphate trapping → ↓ ATP, ↓ glucose |
| **Essential fructosuria** | Fructokinase absent | Benign — fructose in urine, no symptoms |
| **Galactosaemia** | GALT (galactose-1-P uridylyltransferase) | Galactose-1-P accumulates → cataracts, liver damage, intellectual disability |

---

### The PYQ Trap

**PYQ (INI-CET Nov '25):** *An enzyme defect that leads to an increase in 2,3-BPG is: PGK (phosphoglycerate kinase).*
- **Reasoning:** PGK block → 1,3-BPG backs up → shunted to Rapoport-Luebering pathway → ↑ 2,3-BPG. PK deficiency also causes ↑ 2,3-BPG but via different mechanism (F-1,6-BP accumulation activates bisphosphoglycerate mutase).
- **Trap:** Students assume "any block above PGK in glycolysis will decrease 2,3-BPG." Wrong — the Rapoport-Luebering shunt specifically *diverts* 1,3-BPG when PGK is blocked.

**PYQ (INI-CET May '25):** *Warburg effect = increased lactate production even in the presence of oxygen.*
- **Trap:** Students confuse Warburg with anaerobic glycolysis. Warburg is specifically *aerobic* glycolysis — it's not a response to hypoxia; it's a metabolic reprogramming choice by cancer cells.

---

## SM-3 | PYRUVATE AT THE CROSSROADS

**Clinical essence:** *Pyruvate is the critical branch point — its fate determines whether the cell runs aerobically, produces lactic acid, or synthesises glucose. PDH is the gatekeeper, and its failure causes congenital lactic acidosis.*

---

### The Irreducible Core

Pyruvate has four possible fates:

```
                    ┌─→ Lactate (LDH) — anaerobic; NAD+ regeneration
                    │
Pyruvate ──────────→├─→ Acetyl-CoA (PDH) — aerobic oxidation in TCA
                    │
                    ├─→ Oxaloacetate (pyruvate carboxylase) — gluconeogenesis
                    │
                    └─→ Alanine (aminotransferase) — glucose-alanine cycle
```

**Pyruvate Dehydrogenase (PDH) Complex — the irreversible gate:**
- Converts pyruvate → Acetyl-CoA + CO₂ + NADH
- **Irreversible** — this is why acetyl-CoA CANNOT be converted back to glucose (no net gluconeogenesis from fatty acids)
- Requires **5 cofactors:** TPP (B1), lipoic acid, CoA (B5), FAD (B2), NAD⁺ (B3) — mnemonic: **TLC FN** (Thiamine, Lipoate, CoA, FAD, NAD)

**PDH Regulation:**
- **Activated by:** ↑ ADP, ↑ CoA, ↑ NAD⁺, Ca²⁺ (in muscle during contraction), insulin (via PDH phosphatase)
- **Inhibited by:** ↑ Acetyl-CoA, ↑ NADH, ↑ ATP (product inhibition) — PDH kinase phosphorylates & inactivates PDH

**Pyruvate Carboxylase:**
- Pyruvate + CO₂ + ATP → Oxaloacetate
- Requires: **Biotin (B7)** as cofactor; **activated by acetyl-CoA**
- Function: Replenishes OAA for TCA (anaplerosis) and feeds gluconeogenesis
- Clinical: Active in fasted state (high acetyl-CoA signals "TCA needs more OAA")

**Lactic Acidosis:**
- Type A: Hypoxia → ↑ NADH → LDH forced → ↑ lactate (e.g., shock, sepsis)
- Type B: Normoxic — **Metformin** inhibits Complex I → ↑ NADH → ↑ lactate; also seen in PDH deficiency, thiamine deficiency, malignancy

---

### The Clinical Bridge

| Condition | Defect | Key Biochemistry |
|---|---|---|
| **PDH deficiency** | PDH complex | Pyruvate cannot enter TCA → diverts to lactate → **congenital lactic acidosis**; brain starves of acetyl-CoA; Tx: high-fat diet (bypasses PDH) |
| **Thiamine (B1) deficiency** | TPP cofactor for PDH (and α-KG dehydrogenase, transketolase) | ↓ PDH activity → pyruvate accumulates → lactic acidosis; Wernicke's encephalopathy, Korsakoff's, beriberi |
| **Metformin toxicity** | Complex I of ETC → ↑ NADH ratio | NADH excess forces LDH reaction → **Type B lactic acidosis** |
| **Arsenic poisoning** | Inhibits lipoic acid in PDH complex | Traps PDH in inactive state; ↑ pyruvate, lactate |
| **Alcoholism** | EtOH → NADH via ADH/ALDH | Very high NADH ratio → lactate ↑, OAA ↓ (diverted to malate), gluconeogenesis blocked → **alcohol-induced hypoglycaemia** |

---

### The PYQ Trap

**PYQ (INI-CET May '24):** *Which condition is most likely to cause congenital lactic acidosis? PDH deficiency.*
- **Reasoning:** PDH is the only enzyme that feeds pyruvate into the TCA cycle. If blocked, pyruvate accumulates and has nowhere to go but lactate. The word "congenital" signals an enzyme deficiency, not acquired hypoxia.
- **Trap:** Students pick "isocitrate dehydrogenase deficiency" (a TCA enzyme) — but isocitrate DH deficiency would not directly cause lactic acidosis because pyruvate can still enter TCA; the block is downstream. PDH is the direct gatekeeper.

**Classic tricky distinction:** BCKD (branched-chain α-keto acid dehydrogenase) deficiency causes MSUD and also elevated branched-chain keto acids — students confuse it with PDH because both are multienzyme complexes requiring the same cofactors (TPP, lipoic acid, CoA, FAD, NAD). The distinction: PDH acts on pyruvate; BCKD acts on keto acids of Leu/Ile/Val.

---

## SM-4 | THE TCA CYCLE

**Clinical essence:** *All three fuels — glucose, fat, and protein — converge at acetyl-CoA and feed the TCA cycle. This is the body's central combustion chamber, producing NADH and FADH₂ that power the ETC.*

---

### The Irreducible Core

**The 8-step cycle: inputs, outputs, and enzymes that matter clinically**

```
Acetyl-CoA (2C) + OAA (4C) → Citrate (6C)
                               ↓ [Aconitase — inhibited by fluoroacetate, requires Fe]
                            Isocitrate (6C)
                               ↓ [Isocitrate DH — rate-limiting; activated by ADP, Ca²⁺]
                            α-Ketoglutarate (5C) + CO₂ + NADH
                               ↓ [α-KG DH — requires TPP, B2, B3, B5, lipoic acid]
                            Succinyl-CoA (4C) + CO₂ + NADH
                               ↓ [Succinyl-CoA synthetase → substrate level GTP/ATP]
                            Succinate (4C)
                               ↓ [Succinate DH = Complex II of ETC — FAD→FADH₂]
                            Fumarate (4C)
                               ↓
                            Malate (4C)
                               ↓
                            OAA (4C) + NADH
```

**Per turn of the cycle (from 1 Acetyl-CoA):**
- 3 NADH (→ 7.5 ATP via ETC)
- 1 FADH₂ (→ 1.5 ATP via ETC)
- 1 GTP (direct)
- **Total: ~10 ATP per acetyl-CoA**

**From 1 glucose → 2 pyruvate → 2 acetyl-CoA → 2 turns → ~20 ATP from TCA alone**

**The critical TCA-lipid synthesis link (PYQ favourite):**
Citrate is the ONLY TCA intermediate that can exit the mitochondria (via the tricarboxylate carrier). In the cytoplasm, ATP-citrate lyase cleaves it back into **acetyl-CoA + OAA**. This cytoplasmic acetyl-CoA is the raw material for **fatty acid synthesis and cholesterol synthesis**.

**Clinically essential anaplerotic reactions (replenishing OAA):**
- Pyruvate carboxylase: pyruvate → OAA (fed by acetyl-CoA signal in fasting)
- Glutamate → α-KG (aminotransferases during amino acid catabolism)
- Propionyl-CoA → succinyl-CoA (odd-chain FA and branched-chain AA catabolism; requires B12)

**TCA inhibitors (examable):**

| Inhibitor | Target | Mechanism |
|---|---|---|
| Fluoroacetate (rat poison) | Aconitase | Fluorocitrate forms, blocks aconitase |
| Arsenic | α-KG dehydrogenase | Inhibits lipoic acid |
| Malonate | Succinate DH (Complex II) | Competitive inhibition |

---

### The Clinical Bridge

| Condition | TCA Connection |
|---|---|
| **Thiamine deficiency** | α-KG dehydrogenase inhibited → TCA slows → ATP deficit in neurons → Wernicke's |
| **High-fat fasted state** | High Acetyl-CoA → OAA consumed to make citrate faster than replenished → OAA deficit → acetyl-CoA diverted to **ketogenesis** |
| **Obesity/high carb diet** | Excess glucose → excess Acetyl-CoA → citrate export ↑ → cytoplasmic acetyl-CoA ↑ → **↑ fatty acid synthesis** |
| **Type 1 DM / starvation** | Same OAA deficit → ketone body production ↑ |
| **Alcohol excess** | NADH ↑ → inhibits isocitrate DH and α-KG DH → TCA slowed → acetyl-CoA backs up → ↑ ketogenesis and ↑ fatty acid synthesis |

---

### The PYQ Trap

**PYQ (INI-CET Nov '25):** *Which TCA intermediate participates in fatty acid synthesis?*
**Answer: Citrate.** Not acetyl-CoA (which is inside the mitochondria and cannot cross). Citrate exits → ATP-citrate lyase regenerates cytoplasmic acetyl-CoA.

**PYQ trap logic:** Students who know "fatty acid synthesis uses acetyl-CoA" will wrongly answer "acetyl-CoA." The question specifically asks about the **TCA intermediate** — the answer is the **transportable form**, which is citrate. Transketolase and the tricarboxylate transporter were both listed as contributors to obesity-driven lipogenesis in a PYQ (along with ACC and PDH) — full marks require knowing all links.

---

## SM-5 | THE ELECTRON TRANSPORT CHAIN & OXIDATIVE PHOSPHORYLATION

**Clinical essence:** *Where 90% of ATP is made — and where cyanide, carbon monoxide, metformin, and rotenone kill the cell by blocking this chain.*

---

### The Irreducible Core

**The five complexes — and what they do:**

| Complex | Name | Substrates/Inhibitors | Protons pumped |
|---|---|---|---|
| I | NADH dehydrogenase | NADH → NAD⁺; **Rotenone, Metformin, Amytal** inhibit | 4H⁺ |
| II | Succinate dehydrogenase | FADH₂ → FAD; **Malonate** inhibits; NO protons pumped | 0H⁺ |
| III | Cytochrome bc1 | **Antimycin A** inhibits | 4H⁺ |
| IV | Cytochrome c oxidase | O₂ → H₂O; **CN⁻, CO, H₂S** inhibit | 2H⁺ |
| V | ATP synthase | H⁺ gradient → ATP; **Oligomycin** inhibits; **DNP** uncouples | — |

**The P:O ratio (ATP per oxygen atom):**
- NADH → 2.5 ATP
- FADH₂ → 1.5 ATP

**Why Complex IV is the most tested inhibitor target:**
CN⁻ and CO both bind to the Fe³⁺ of Cytochrome a₃ in Complex IV → prevent O₂ reduction → ETC halts → no ATP → cells die even with O₂ present. This is "histotoxic hypoxia" — tissues cannot use oxygen even though it's delivered.

**Uncouplers (allow H⁺ leak without making ATP):**
- **2,4-Dinitrophenol (DNP):** Carries H⁺ across inner mitochondrial membrane → ΔpH collapses → ATP synthase has no gradient → heat generated instead. Was used as a weight-loss drug (fatal due to hyperthermia).
- **Thermogenin (UCP-1):** The physiological uncoupler in **brown adipose tissue** — generates heat in newborns and cold-adapted animals.

**Chemiosmotic theory (Mitchell):** The proton gradient (ΔΨ + ΔpH) across the inner mitochondrial membrane is the energy source for ATP synthesis. O₂ is the final electron acceptor, not directly coupled to ATP synthesis — it just keeps the chain moving.

---

### The Clinical Bridge

| Toxin/Drug | Complex | Clinical Effect |
|---|---|---|
| **Cyanide (CN⁻)** | Complex IV | Histotoxic hypoxia; cherry-red skin (O₂ bound but unused); treat with nitrites (methemoglobin) + thiosulphate |
| **Carbon monoxide** | Complex IV + Hb | Dual hit: blocks O₂ transport AND electron chain |
| **Hydrogen sulphide (H₂S)** | Complex IV | Similar to cyanide; "rotten egg" exposure |
| **Rotenone (insecticide)** | Complex I | Parkinson's-like neurodegeneration (dopaminergic neurons most sensitive) |
| **Metformin** | Complex I | Mild inhibition → ↑ NADH → lactic acidosis in renal failure (accumulated drug) |
| **Oligomycin** | Complex V (ATP synthase) | Blocks ATP production directly; used in research |
| **MPTP** | Complex I | Irreversible Parkinsonism (the drug-addict Parkinson's story) |

---

### The PYQ Trap

**PYQ (INI-CET May '25 & Nov '24):** *Which ETC complex is inhibited by cyanide and carbon monoxide? Complex IV.*
- Both appeared in different exam sittings. The answer is always Complex IV = Cytochrome c oxidase.
- **Trap:** Students confuse with CO's action on haemoglobin (different mechanism — that's O₂ binding competition). At ETC level, CO blocks Complex IV's iron centre.

**PYQ (INI-CET Nov '24):** *Complex IV is inhibited by CO, CN⁻, and H₂S — NOT nitric oxide.* NO is a signalling molecule (activates guanylyl cyclase → cGMP) and is not a physiological ETC inhibitor.

---

## SM-6 | THE HMP SHUNT (PENTOSE PHOSPHATE PATHWAY)

**Clinical essence:** *The cell's antioxidant factory and nucleotide-sugar supplier — this pathway doesn't produce ATP; it produces NADPH (to fight oxidative stress) and ribose-5-phosphate (for DNA/RNA synthesis). G6PD deficiency is its most tested disease.*

---

### The Irreducible Core

**Two phases:**

**Oxidative phase (irreversible):**
```
G6P → 6-phosphogluconate → Ribulose-5-phosphate
(2 NADPH generated; 1 CO₂ released)
Rate-limiting enzyme: Glucose-6-phosphate dehydrogenase (G6PD)
```
- Produces: 2 NADPH, 1 CO₂, ribulose-5-phosphate
- Does NOT produce: ATP, NADH, oxygen

**Non-oxidative phase (reversible):**
```
Ribulose-5-P ⇌ Ribose-5-P (for nucleotide synthesis)
             ⇌ Xylulose-5-P
Key enzymes: Transketolase (requires TPP/Thiamine B1)
             Transaldolase
Products recycled to glycolysis as F6P and G3P
```
- Reversible — can run forward or backward depending on cell needs
- Transketolase uses **Thiamine (B1)** as cofactor → transketolase activity is used to diagnose thiamine deficiency (erythrocyte transketolase activation test)

**NADPH: the cell's reducing power:**
NADPH is used by:
- Glutathione reductase → keeps glutathione (GSH) in reduced form → neutralises H₂O₂
- Cytochrome P450 → drug detoxification (Phase I)
- Fatty acid synthase → de novo lipogenesis
- Nitric oxide synthase → NO production
- NADPH oxidase → neutrophil respiratory burst (kills bacteria)

**G6PD deficiency:**
- X-linked recessive (males affected)
- G6PD absent → no NADPH → GSH cannot be regenerated → H₂O₂ accumulates → RBC membrane damage → Heinz bodies → **haemolytic anaemia**
- Precipitated by: oxidant drugs (primaquine, dapsone, nitrofurantoin), fava beans, infections
- Lab: ↑ unconjugated (indirect) bilirubin, ↑ urine urobilinogen
- HMP shunt is the ONLY source of NADPH in RBCs (no mitochondria)

---

### The Clinical Bridge

| Condition | HMP Shunt Link |
|---|---|
| **G6PD deficiency** | No NADPH → oxidative haemolysis; triggered by primaquine, fava beans, infection |
| **Chronic Granulomatous Disease (CGD)** | NADPH oxidase defective → neutrophils can't kill bacteria despite engulfing them |
| **Thiamine (B1) deficiency** | Transketolase fails → HMP shunt's non-oxidative phase blocked; erythrocyte transketolase test is sensitive indicator |
| **Cancer cells** | HMP shunt upregulated → ribose-5-P for DNA replication ↑; NADPH for antioxidant defence ↑ |
| **Glutathione peroxidase** | Uses GSH (kept reduced by G6PD-generated NADPH) to detoxify H₂O₂ |

---

### The PYQ Trap

**PYQ (INI-CET Nov '25 & Nov '22):** *Which statements are TRUE about the HMP shunt?*
- Non-oxidative phase IS reversible ✓
- End products include NADPH (NOT NADH) ✓ — NADH is the product of glycolysis/TCA, not HMP
- No ATP is produced in the oxidative phase ✓
- Transketolase requires thiamine ✓
- HMP shunt **produces** ribose-5-phosphate; it does NOT "utilize" ribose ✓

**Trap (Nov '22 PYQ):** "HMP shunt utilizes ribose" is a FALSE statement — it produces ribose-5-P as an output, not as an input.

**PYQ (May '25):** *In an obese individual on a high carbohydrate diet, which enzymes cause weight gain through lipogenesis?* Answer: **All of the following** — Acetyl-CoA carboxylase (ACC), Pyruvate dehydrogenase (PDH), Tricarboxylate transporter. This question maps the full pathway: glucose → pyruvate (PDH) → acetyl-CoA → citrate exits via tricarboxylate transporter → ATP-citrate lyase → cytoplasmic acetyl-CoA → ACC makes malonyl-CoA → fatty acid synthase makes palmitate.

---

## SM-7 | GLYCOGEN METABOLISM & STORAGE DISEASES

**Clinical essence:** *Glycogen is the body's 4-hour glucose buffer. Its synthesis and breakdown are controlled by the same PKA cascade as the insulin-glucagon switch. When the enzymes fail, the result is perfectly distinct clinical pictures that are exam gold.*

---

### The Irreducible Core

**Glycogen synthesis (Glycogenesis):**
```
Glucose → G6P (Hexokinase/Glucokinase)
        → G1P (Phosphoglucomutase)
        → UDP-Glucose (UDP-glucose pyrophosphorylase)
        → [Glycogen synthase adds to chain — α-1,4 bonds]
        → [Branching enzyme creates α-1,6 branch points every ~10 residues]
```
**Activated by:** Insulin (dephosphorylates & activates glycogen synthase); G6P (direct allosteric)
**Inhibited by:** Glucagon/Adrenaline (PKA phosphorylates → inactivates glycogen synthase)

**Glycogenolysis (Glycogen breakdown):**
```
Glycogen → Glucose-1-P [Glycogen phosphorylase — cleaves α-1,4 bonds]
         → Debranching enzyme handles α-1,6 branch points (2 activities:
              1. Glucan transferase — moves 3-residue stub
              2. α-1,6-Glucosidase — releases free glucose at branch)
         → G6P (Phosphoglucomutase)
         → Glucose (Glucose-6-phosphatase — LIVER ONLY)
```
**Glycogen phosphorylase activation:**
- Glucagon/adrenaline → PKA → phosphorylates phosphorylase kinase → phosphorylates glycogen phosphorylase (a = active)
- **Calcium-calmodulin** directly activates phosphorylase kinase (important in muscle during contraction)
- AMP directly activates muscle glycogen phosphorylase (energy deficit signal)

**Key rule:** Only the liver has glucose-6-phosphatase. Therefore:
- Liver glycogenolysis → **exports free glucose to blood** (maintains blood glucose)
- Muscle glycogenolysis → G6P enters glycolysis locally (no free glucose export)

---

### Glycogen Storage Diseases — The Master Table

| Type | Name | Deficient Enzyme | Tissue | Key Features | Buzzword |
|---|---|---|---|---|---|
| **Type I** | Von Gierke | Glucose-6-phosphatase | Liver, kidney | Fasting hypoglycemia, hepatomegaly, **lactic acidosis, hyperuricemia, hyperlipidemia**; glucagon → NO rise in glucose | "Doll-like face" |
| **Type II** | Pompe | **Acid maltase** (α-1,4-glucosidase) — *lysosomal* | Heart, muscle | Cardiomegaly, hypotonia, no hypoglycemia; fatal in infancy; ERT (alglucosidase alfa) available | "Cardiomegaly" |
| **Type III** | Cori / Forbes | **Debranching enzyme** | Liver, muscle | Similar to type I but MILDER; glucagon → PARTIAL rise in glucose (can break glycogen to branch points); ↑ glycogen with short outer chains | "Limit dextrin" |
| **Type IV** | Andersen | Branching enzyme | Liver | Cirrhosis; abnormally long outer chains (amylopectin-like) | Liver cirrhosis |
| **Type V** | McArdle | Muscle glycogen phosphorylase | Muscle | No hypoglycemia; **muscle cramps on exercise, myoglobinuria**; ischaemic forearm test → no lactate rise | "Forearm test" |
| **Type VI** | Hers | Liver glycogen phosphorylase | Liver | Mild; hepatomegaly; self-limiting | Liver only |
| **Type VII** | Tarui | Phosphofructokinase (PFK) | Muscle, RBC | Like McArdle + haemolytic anaemia | PFK in RBC too |

**The Glucagon Challenge Test (critical PYQ distinction):**
- Give glucagon after a carbohydrate meal (glycogen loaded)
- **Type I (Von Gierke):** NO rise in blood glucose (G6Pase absent → cannot release glucose from G6P)
- **Type III (Cori):** PARTIAL rise (can break glycogen but only to branching points; debranching enzyme absent)
- **Type V (McArdle):** Normal rise (liver phosphorylase intact; only muscle is affected)

---

### The Clinical Bridge

| Disease | Clinical Scenario | Biochemical Logic |
|---|---|---|
| **Von Gierke** | Neonate with severe hypoglycemia, lactic acidosis, massive hepatomegaly, hyperuricemia, lipid deposits | G6P accumulates → ↑ glycolysis → ↑ lactate; ↑ G6P → ↑ HMP shunt → ↑ uric acid; ↑ acetyl-CoA → ↑ lipogenesis |
| **Pompe** | Infant with "floppy baby," cardiomegaly, feeding difficulties | Glycogen stored in lysosomes (acid maltase is lysosomal) → lysosomal engorgement → muscle and cardiac destruction |
| **Cori's** | Similar to Von Gierke but partial glucagon response | Debranching enzyme absent → only outer chains broken; glucose can still be released from non-branch residues |
| **McArdle** | Young adult with muscle cramps and dark urine after exercise | Muscle cannot break glycogen → no lactate made (ischaemic forearm test: blood lactate flat); myoglobinuria from muscle destruction |

---

### The PYQ Trap

**PYQ (INI-CET May '25):** *A neonate with fasting hypoglycemia, hepatomegaly, lactic acidosis — glucagon after a meal gives NORMAL rise in blood glucose. Diagnosis?*
**Answer: Cori's disease (Type III).** Von Gierke gives NO glucose rise. The "normal" rise distinguishes Cori's (partial debranching enzyme activity still allows some glucose release from outer chains after a meal).

**PYQ (INI-CET May '24):** *Von Gierke features: hepatic+renal enlargement, fasting hypoglycemia, lactic acidosis, hyperuricemia, hyperlipidemia.* All five features must be known and explained biochemically.

**PYQ (INI-CET May '23):** *Pompe's disease enzyme = acid maltase (alpha-1,4-glucosidase).* Pompe is unique: it's a **lysosomal** storage disease of glycogen — the only GSD where the enzyme is lysosomal. No hypoglycemia because cytoplasmic glycogen metabolism is intact.

**PYQ (INI-CET Nov '22):** *Glycogen phosphorylase is activated directly/indirectly by calcium.* In muscle: Ca²⁺ during contraction directly activates phosphorylase kinase via calmodulin subunit → glycogenolysis provides fuel for contraction.

---

## SM-8 | GLUCONEOGENESIS, CORI CYCLE & GLUCOSE-ALANINE CYCLE

**Clinical essence:** *The liver's ability to make glucose from non-sugar substrates is what keeps the brain alive during fasting. Block any of these four unique enzymes and you create hypoglycemia and lactic acidosis.*

---

### The Irreducible Core

**Gluconeogenesis substrates:** Lactate, glycerol, glucogenic amino acids (all except Leu, Lys — the pure ketogenic duo), propionate (odd-chain FA)

**Gluconeogenesis is NOT the reverse of glycolysis.** Three irreversible steps of glycolysis must be bypassed with unique enzymes:

| Glycolysis (irreversible) | Gluconeogenesis bypass |
|---|---|
| Pyruvate kinase: PEP → Pyruvate | **Pyruvate carboxylase** (Pyr → OAA) + **PEPCK** (OAA → PEP) |
| PFK-1: F6P → F1,6-BP | **FBPase-1** (F1,6-BP → F6P) |
| Hexokinase/GK: Glucose → G6P | **Glucose-6-phosphatase** (G6P → Glucose) — liver only |

**Gluconeogenesis regulation:**
- **Activated by:** Glucagon, cortisol, fasting; high acetyl-CoA activates pyruvate carboxylase
- **Inhibited by:** Insulin; AMP inhibits FBPase-1; F-2,6-BP inhibits FBPase-1

**The Cori Cycle (Lactate cycle):**
```
MUSCLE: Glucose → Lactate (glycolysis, anaerobic)
BLOOD:  Lactate travels to liver
LIVER:  Lactate → Pyruvate (LDH) → Glucose (gluconeogenesis)
BLOOD:  Glucose travels back to muscle
```
**Clinical relevance:** This cycle costs energy (liver uses 6 ATP to make glucose from lactate; muscle gets 2 ATP from glycolysis — net energy loss of 4 ATP). This is why the body cannot sustain itself indefinitely on the Cori cycle alone — it shifts to fat mobilisation.

**The Glucose-Alanine Cycle:**
```
MUSCLE: Pyruvate + NH₃ → Alanine (ALT/GPT enzyme)
BLOOD:  Alanine travels to liver
LIVER:  Alanine → Pyruvate (ALT) + NH₃
        Pyruvate → Glucose (gluconeogenesis)
        NH₃ → Urea (urea cycle)
BLOOD:  Glucose travels back to muscle
```
Function: Safely transports ammonia from muscle to liver (alanine is non-toxic unlike free NH₃).

**Key substrates and their entry points:**

| Substrate | Entry point into GNG |
|---|---|
| Lactate | Pyruvate (via LDH) |
| Alanine | Pyruvate (via ALT) |
| Glycerol | DHAP (from glycerol-3-P via glycerol kinase) |
| OAA (from TCA) | Directly to PEPCK |
| Propionyl-CoA | Succinyl-CoA → OAA (requires B12) |

---

### The Clinical Bridge

| Condition | Gluconeogenesis Link |
|---|---|
| **Von Gierke** | G6Pase absent → gluconeogenesis works fine to G6P but cannot release glucose → hypoglycemia despite intact GNG enzymes |
| **Alcohol hypoglycemia** | NADH excess → lactate accumulates → cannot re-enter GNG (NADH blocks LDH reverse); glycerol also diverted away from DHAP |
| **Metformin** | Inhibits hepatic gluconeogenesis (main mechanism for lowering fasting glucose) |
| **Cortisol** | Increases GNG substrates (muscle proteolysis → amino acids) and induces PEPCK |
| **Fasting > 16 hours** | GNG becomes dominant glucose source (liver glycogen depleted by ~12–16 hours) |
| **B12 deficiency** | Propionate from odd-chain FA cannot enter succinyl-CoA → GNG impaired; methylmalonyl-CoA accumulates (diagnostic) |

---

### The PYQ Trap

**Distinction tested:** The Cori cycle involves lactate; the glucose-alanine cycle involves alanine. Both recycle 3-carbon precursors to glucose. The glucose-alanine cycle has the **additional** function of nitrogen disposal (prevents muscle from dumping toxic NH₃ into blood directly).

**Classic trap:** "Fatty acids can be converted to glucose" — FALSE (even-chain fatty acids cannot, because Acetyl-CoA produced by beta-oxidation cannot be converted back past PDH; net result: 0 glucose). Only the **glycerol backbone** of triglycerides contributes to gluconeogenesis.

---

## SM-9 | FED-STATE LIPOGENESIS (FATTY ACID SYNTHESIS)

**Clinical essence:** *How excess dietary carbohydrate becomes body fat — the citrate shuttle bridges the mitochondria to the cytoplasm, and malonyl-CoA is the first committed step. This pathway explains obesity biochemistry and the mechanism of obesity drugs.*

---

### The Irreducible Core

**Fatty acid synthesis occurs in the CYTOPLASM.** All steps use cytoplasmic acetyl-CoA, NADPH (from HMP shunt and malic enzyme), and the FAS complex.

**The pathway:**
```
Mitochondria:  Acetyl-CoA (from PDH, from glucose)
               ↓ [condenses with OAA → Citrate]
               ↓ [Citrate exits via TRICARBOXYLATE TRANSPORTER]
Cytoplasm:     Citrate → Acetyl-CoA + OAA [ATP-citrate lyase]
               OAA → Malate → Pyruvate [malic enzyme — generates NADPH]
               
               Acetyl-CoA + CO₂ + ATP → Malonyl-CoA [ACC — rate-limiting step]
               Malonyl-CoA + Acetyl-CoA → Palmitate (16C) [FAS — 7 cycles]
               Palmitate → elongated/desaturated → other fatty acids
```

**Acetyl-CoA Carboxylase (ACC) — the committed, rate-limiting step:**
- Requires: **Biotin**
- Activated by: Citrate (signals fuel surplus), insulin (dephosphorylation)
- Inhibited by: Palmitoyl-CoA (end-product), glucagon/adrenaline (via AMPK phosphorylation)
- **Malonyl-CoA** (the product of ACC) ALSO inhibits **Carnitine Acyltransferase 1 (CAT1)** — thereby blocking beta-oxidation. This is the key fed-state switch: malonyl-CoA simultaneously signals "make fat" AND "don't burn fat."

**Fatty Acid Synthase (FAS) complex:**
- A single multifunctional enzyme
- Each cycle adds 2C (from malonyl-CoA) to the growing chain
- Requires: NADPH (×2 per cycle)
- Product: Palmitate (16:0) — the universal fatty acid precursor

**Where the NADPH comes from:**
1. HMP shunt (primary)
2. Malic enzyme: malate → pyruvate + CO₂ + NADPH
3. Isocitrate DH (cytoplasmic isoform)

---

### The Clinical Bridge

| Condition | FA Synthesis Connection |
|---|---|
| **Obesity (high-carb diet)** | ↑ Glucose → ↑ PDH activity → ↑ Acetyl-CoA → ↑ citrate export → ↑ ACC → ↑ lipogenesis. All three steps (PDH, tricarboxylate transporter, ACC) contribute. |
| **Non-alcoholic Fatty Liver (NAFLD)** | Excess lipogenesis in liver > liver's export capacity → triglyceride accumulation → steatosis |
| **Alcohol-induced fatty liver** | NADH excess → ↑ FFA synthesis + ↓ FA oxidation + ↓ TCA → TAG accumulates |
| **Malonyl-CoA and the fed-fasted switch** | Fed: ↑ Malonyl-CoA → inhibits CAT1 → no beta-oxidation. Fasted: ↓ Malonyl-CoA (AMPK inhibits ACC) → CAT1 free → beta-oxidation proceeds |
| **Orlistat** | Inhibits pancreatic lipase → blocks dietary fat absorption (not de novo synthesis) |

---

### The PYQ Trap

**PYQ (INI-CET May '25):** In obesity + high-carb diet, the enzymes responsible for lipogenesis are: Acetyl-CoA carboxylase + PDH + tricarboxylate transporter — **ALL of the above.**
- Trap: Students pick only ACC (the textbook rate-limiting enzyme). The question tests whether you know the FULL pathway: glucose must be converted to Acetyl-CoA (PDH), citrate must exit (tricarboxylate transporter), and then ACC commits to lipogenesis.

**Remember:** Fatty acid synthesis and beta-oxidation CANNOT occur simultaneously in the same cellular compartment. Malonyl-CoA ensures this: high malonyl-CoA = synthesis ON, oxidation OFF.

---

## SM-10 | CHOLESTEROL SYNTHESIS, LIPOPROTEINS & DYSLIPIDEMIAS

**Clinical essence:** *Cholesterol is the precursor of steroid hormones, bile acids, and vitamin D — but too much LDL cholesterol kills through atherosclerosis. HMG-CoA reductase is the rate-limiting enzyme and the target of statins.*

---

### The Irreducible Core

**Cholesterol synthesis (in liver, in cytoplasm/ER):**
```
Acetyl-CoA (×2) → Acetoacetyl-CoA → HMG-CoA
HMG-CoA → Mevalonate [HMG-CoA reductase — rate-limiting; STATIN TARGET]
Mevalonate → Squalene → Cholesterol (via 30-step process)
```

**HMG-CoA reductase regulation:**
- **Inhibited by:** Cholesterol (end-product feedback), statins, glucagon (via phosphorylation), fasting
- **Activated by:** Insulin (dephosphorylation), thyroid hormone

Note: HMG-CoA is also the precursor to ketone bodies (in liver mitochondria). Different compartment: cholesterol synthesis uses cytoplasmic/ER HMG-CoA reductase; ketogenesis uses mitochondrial HMG-CoA synthase/lyase.

**Cholesterol derivatives (must know):**
- Bile acids (largest disposal route of cholesterol)
- Steroid hormones: Pregnenolone → Progesterone → Cortisol/Aldosterone/Testosterone/Oestrogen
- Vitamin D (7-dehydrocholesterol in skin → UV → cholecalciferol)

**Steroidogenesis pathway (PYQ):**
Cholesterol → 20,22-desmolase → Pregnenolone → 3β-HSD → Progesterone → 17α-hydroxylase → 17-OH Progesterone → 17,20-lyase → DHEA → Androstenedione → Testosterone

---

### Lipoproteins — The Fuel Transport Network

| Lipoprotein | Origin | Major Lipid | Apolipoprotein | Function |
|---|---|---|---|---|
| **Chylomicrons** | Intestine | Dietary TAG (90%) | ApoB-48, ApoC-II, ApoE | Transport dietary fat from gut to tissues |
| **VLDL** | Liver | Endogenous TAG | ApoB-100, ApoC-II, ApoE | Transport liver-made TAG to tissues |
| **IDL** | VLDL remnant | TAG+Chol | ApoB-100, ApoE | Intermediate; taken up by liver or → LDL |
| **LDL** | IDL (after TAG removed) | Cholesterol (50%) | **ApoB-100** | Delivers cholesterol to cells; atherogenic |
| **HDL** | Liver+intestine | Phospholipid | **ApoA-I** | Reverse cholesterol transport (peripheral → liver) |

**Key enzymes in lipoprotein metabolism:**

| Enzyme | Location | Action | Activator | Clinical |
|---|---|---|---|---|
| **Lipoprotein lipase (LPL)** | Capillary endothelium | Hydrolyses TAG in VLDL/chylomicrons | ApoC-II (activator); Insulin | Deficiency → Type I hyperlipoproteinaemia |
| **Hormone-sensitive lipase (HSL)** | Adipocytes | Hydrolyses stored TAG | Glucagon, adrenaline; cAMP | Activated in fasting/DM; releases FFA |
| **LCAT** | Plasma | Esterifies cholesterol on HDL | ApoA-I | Deficiency → fish-eye disease |
| **CETP** | Plasma | Transfers cholesterol ester from HDL to LDL | — | |

**Reverse Cholesterol Transport:**
HDL picks up free cholesterol from peripheral tissues → LCAT esterifies it → CETP transfers to LDL → LDL goes to liver → excreted as bile. ApoA-I is the functional protein.

**ABCA1 transporter:** Moves cholesterol from cell membrane to ApoA-I to form nascent HDL. Deficiency → **Tangier disease** (very low HDL, cholesterol deposits in tonsils — "orange tonsils").

---

### Dyslipidemias — Clinical Table

| Disease | Defect | Lipid Profile | Key Feature |
|---|---|---|---|
| **Familial Hypercholesterolaemia (FH)** | **LDL receptor** (or ApoB-100) deficiency | ↑↑ LDL, ↑ TC | Xanthomas, premature CAD, tendon xanthomas |
| **Type I Hyperlipoproteinaemia** | LPL or ApoC-II deficiency | ↑↑ Chylomicrons, ↑ TAG | Eruptive xanthomas, pancreatitis, no ↑ atherosclerosis |
| **Tangier Disease** | ABCA1 mutation | ↓↓ HDL, ↓ LDL | Orange tonsils, peripheral neuropathy |
| **Refsum's Disease** | Phytanoyl-CoA hydroxylase (α-oxidation of phytanic acid in peroxisome) | ↑ Phytanic acid | Retinitis pigmentosa, cerebellar ataxia |
| **Type IIb (combined)** | ↓ LDL receptor + ↑ VLDL production | ↑ LDL + ↑ VLDL | Most common combined hyperlipidaemia |

---

### The PYQ Trap

**PYQ (INI-CET May '24):** *Familial hypercholesterolaemia is caused by defect in LDL receptor (or ApoB-100).* Type 2a hyperlipoproteinaemia. Statin treatment: statins inhibit HMG-CoA reductase → cells need more cholesterol → upregulate LDL receptors → clear LDL from blood. In FH, LDL receptor absent/defective → statins less effective.

**PYQ (INI-CET Nov '22):** *Tangier disease = ABCA1 mutation → very low HDL.* ApoA-I cannot be lipidated → nascent HDL not formed → cholesterol deposits in RES.

**PYQ (INI-CET Nov '22):** *Refsum's disease = defect in α-oxidation of phytanic acid in peroxisomes.* Phytanic acid is a branched-chain fatty acid that cannot undergo beta-oxidation directly (because it has a methyl group at the α-carbon). It requires α-oxidation (removal of one carbon at α-position) in peroxisomes first. Enzyme: phytanoyl-CoA hydroxylase.

**PYQ (INI-CET Nov '22):** *Cholesterol → Testosterone sequence:* 20,22-desmolase → 3β-HSD → 17α-hydroxylase → 17,20-lyase.

---

## SM-11 | BETA-OXIDATION & SPECIAL OXIDATIONS

**Clinical essence:** *Fatty acids are the body's primary fuel during fasting. Beta-oxidation is efficient (106 ATP per palmitate), but requires carnitine to enter mitochondria — and fails catastrophically in MCADD, the most common disorder of fatty acid oxidation.*

---

### The Irreducible Core

**Steps before beta-oxidation:**
1. FFA + CoA + ATP → **Acyl-CoA** (fatty acid activation, outer mitochondrial membrane; uses 2 ATP equivalents)
2. Acyl-CoA + Carnitine → **Acylcarnitine** [CAT1/CPT1 — rate-limiting for beta-oxidation; inhibited by malonyl-CoA]
3. Acylcarnitine crosses inner mitochondrial membrane via **translocase**
4. Acylcarnitine + CoA → Acyl-CoA + Carnitine [CAT2/CPT2] — CoA released into **matrix** (not cytosol, not intermembrane space — PYQ trap)
5. Carnitine returned to cytoplasm via translocase

**The 4 steps of one beta-oxidation cycle:**
```
Acyl-CoA →[FAD-dependent acyl-CoA DH]→ trans-Enoyl-CoA (FADH₂)
         →[hydration]→ L-3-Hydroxyacyl-CoA
         →[NAD-dependent]→ 3-Ketoacyl-CoA (NADH)
         →[thiolysis by thiolase]→ Acyl-CoA (shortened by 2C) + Acetyl-CoA
```

**Energy yield from palmitate (16:0):**
- 7 cycles of beta-oxidation
- Produces: 8 Acetyl-CoA, 7 FADH₂, 7 NADH
- Acetyl-CoA (8 × 10 ATP) = 80 ATP
- FADH₂ (7 × 1.5 ATP) = 10.5 ATP
- NADH (7 × 2.5 ATP) = 17.5 ATP
- Minus activation cost: −2 ATP
- **Total: ~106 ATP** (compared to glucose's ~30-32 ATP)

**Unsaturated FA:** Require isomerase (odd-numbered double bonds) and reductase (even-numbered double bonds) → generate one fewer FADH₂ per double bond.

**Odd-chain fatty acids:** Last cycle produces propionyl-CoA (3C) → requires carboxylase (Biotin) → methylmalonyl-CoA → requires **B12** → succinyl-CoA → enters TCA. B12 deficiency blocks this step (methylmalonic aciduria is a specific B12 deficiency marker).

**Special oxidations:**
- **α-Oxidation:** Occurs in peroxisomes; removes 1 carbon from α-position. For branched-chain FA (phytanic acid — Refsum's disease).
- **ω-Oxidation:** In ER; terminal carbon oxidised; minor pathway; becomes important in MCADD when medium-chain FA cannot be beta-oxidised.

---

### The Clinical Bridge

| Condition | Defect | Key Features |
|---|---|---|
| **MCADD** (Medium-chain acyl-CoA DH deficiency) | Medium-chain acyl-CoA dehydrogenase | Hypoketotic hypoglycemia during fasting; sudden death in infants; ↑ octanoylcarnitine on newborn screen; Tx: avoid fasting |
| **Carnitine deficiency** | Primary: SLC22A5 transporter; Secondary: liver disease, valproate | Cannot transport FA into mitochondria → fatty acid oxidation blocked; cardiomyopathy, myopathy |
| **Zellweger syndrome** | Peroxisome biogenesis failure | VLCFA cannot be oxidised (peroxisomal beta-oxidation fails); ↑ VLCFA in plasma |
| **Refsum's disease** | Phytanoyl-CoA hydroxylase (α-oxidation) | ↑ Phytanic acid; retinitis, neuropathy, ataxia |
| **Jamaican vomiting sickness** | Hypoglycin A from ackee fruit inhibits acyl-CoA DH | Hypoketotic hypoglycemia, vomiting; same biochemistry as MCADD |
| **Barth syndrome** | Cardiolipin defect (mitochondrial phospholipid) | Cardiomyopathy, skeletal myopathy; cardiolipin is essential for Complex III function and inner membrane integrity |

---

### The PYQ Trap

**PYQ (INI-CET Nov '25):** *Which is NOT true about beta-oxidation?*
- "CoA is released into the cytosol during acylcarnitine formation" — **FALSE.** CoA is released into the **intermembrane space** (outer surface of inner membrane) when CAT1 forms acylcarnitine. Inside the matrix, CAT2 releases CoA into the **matrix**.
- The specific correct facts: Both CAT1 AND CAT2 are involved ✓; ATP is used in activation ✓; Carnitine is released into matrix ✓.

**PYQ (INI-CET May '23):** *Barth syndrome = cardiolipin defect.* Cardiolipin is a unique phospholipid of the inner mitochondrial membrane essential for cristae structure and ETC efficiency. Its defect causes mitochondrial dysfunction primarily in the heart.

---

## SM-12 | KETOGENESIS, KETOLYSIS & DKA BIOCHEMISTRY

**Clinical essence:** *Ketone bodies are the brain's emergency fuel during prolonged fasting or insulin absence. In Type 1 DM, their unregulated overproduction causes life-threatening DKA — every lab abnormality in DKA traces directly to a biochemical step in this module.*

---

### The Irreducible Core

**Ketogenesis (in liver mitochondria only):**
```
2 Acetyl-CoA → Acetoacetyl-CoA [Thiolase]
Acetoacetyl-CoA + Acetyl-CoA → HMG-CoA [HMG-CoA synthase — mitochondrial]
HMG-CoA → Acetoacetate + Acetyl-CoA [HMG-CoA lyase]
Acetoacetate → β-Hydroxybutyrate [β-Hydroxybutyrate DH; ratio βOHB:AcAc ↑ in alcoholism]
Acetoacetate → Acetone (spontaneous decarboxylation — fruity breath)
```

**Trigger:** OAA depletion in fasting (OAA consumed by gluconeogenesis → none available to condense with Acetyl-CoA → Acetyl-CoA diverts to ketogenesis).

**KEY RULE: The liver makes ketones but cannot use them.** Liver lacks **succinyl-CoA:3-ketoacid CoA transferase (Thiophorase)** — the enzyme needed to activate acetoacetate for energy.

**Ketolysis (in extrahepatic tissues: brain, muscle, heart, kidney):**
```
Acetoacetate + Succinyl-CoA → Acetoacetyl-CoA + Succinate [Thiophorase — present in brain/muscle]
Acetoacetyl-CoA → 2 Acetyl-CoA [Thiolase] → TCA cycle → ATP
```

**Ketone body regulation:**
- High insulin → inhibits HSL → ↓ FFA → ↓ acetyl-CoA → ↓ ketogenesis
- Low insulin (fasting, DM) → ↑ HSL → ↑ FFA → floods liver → ↑ acetyl-CoA → ↑ ketogenesis
- Malonyl-CoA (fed state) → inhibits CAT1 → FA cannot enter mitochondria → ketogenesis ↓

**Ketone body tests:**
- **Rothera's test:** Detects ketone bodies (AcAc and acetone) in urine — purple ring at interface with ammonium sulphate + sodium nitroprusside
- **β-Hydroxybutyrate assay:** Blood ketones (more accurate; AcAc may be negative in early/severe DKA due to high βOHB:AcAc ratio)

---

### DKA Biochemistry — Every Abnormal Lab Explained

In Type 1 DM, with NO insulin:
- No GLUT4 → glucose cannot enter muscle/adipose → **hyperglycemia**
- No LPL activity → VLDL not cleared → **hypertriglyceridaemia**
- HSL fully active → massive FFA release → **ketogenesis**
- Ketone bodies are acids → **metabolic acidosis**
- Acidosis → ↑ K⁺ shifts out of cells → **pseudohyperkalaemia** (total body K⁺ is LOW but serum K⁺ high)
- Hyperglycemia → osmotic diuresis → **dehydration, hyponatraemia**
- Acetone → **fruity breath**
- Compensatory hyperventilation (Kussmaul breathing) → **↓ pCO₂**

**DKA vs Starvation Ketosis (distinction):**
- Starvation ketosis: Ketones mild-moderate; glucose low-normal; no acidosis (compensated)
- DKA: Ketones severe; glucose very high (often >250 mg/dL); pH <7.3; bicarbonate <18

---

### The PYQ Trap

**PYQ (INI-CET May '23):** *A 12-year-old Type 1 DM presents unconscious — purple ring at junction of two liquids. Which test?*
**Rothera's test** (detects ketone bodies). Not Benedict's (that's for reducing sugars). The purple ring at the interface is pathognomonic of Rothera's.

**PYQ (INI-CET Nov '21):** *In prolonged starvation: Benedict's test NEGATIVE, Rothera's test POSITIVE.*
- Negative Benedict's: No excess glucose in urine (glucose is actually low in starvation)
- Positive Rothera's: Ketone bodies being produced from fat

**Exam trap:** The question says "prolonged starvation" not DKA — in starvation, Rothera's is positive (ketones) but Benedict's is NEGATIVE (no glucosuria). In DKA, BOTH can be positive (glucose + ketones).

---

## SM-13 | INTEGRATED STARVATION — THE HOUR-BY-HOUR FUEL SWITCH

**Clinical essence:** *Starvation is not a single state — it is a programmed sequence of metabolic switches that preserve brain function at the expense of everything else. Understanding this sequence explains hypoglycemia, muscle wasting, and ketoadaptation.*

---

### The Irreducible Core

**Timeline of starvation fuel use:**

| Phase | Time | Primary Fuel Source | Brain Fuel | Key Hormone |
|---|---|---|---|---|
| **Post-absorptive** | 0–4 hr | Blood glucose | Glucose | ↓ Insulin |
| **Early fasting** | 4–16 hr | Liver glycogen → blood glucose | Glucose | ↑ Glucagon |
| **Short fasting** | 16–24 hr | Gluconeogenesis (lactate, glycerol, AA) | Glucose | ↑ Glucagon + Cortisol |
| **Prolonged fasting** | 24–72 hr | Fat (beta-oxidation) + GNG | Glucose + early ketones | ↑ Glucagon, Cortisol, GH |
| **Starvation** | >3–5 days | Fat + ketones (dominant) | **Ketones** (major) + glucose | ↑ All counter-regulatory |
| **Prolonged starvation** | Weeks | Fat + protein catabolism | **Ketones** (primary) | Cortisol ↑↑ (muscle wasting) |

**The brain's adaptation to starvation:**
The brain normally REQUIRES glucose (cannot use FA, which don't cross the BBB). After 3–5 days of starvation, brain **ketoadapts** — upregulates thiophorase and other ketolytic enzymes → can derive 60–70% of its energy from ketone bodies. This REDUCES the brain's glucose demand, sparing muscle protein from gluconeogenesis.

**Glucose-dependent tissues (always need glucose):**
- RBCs (no mitochondria, obligate glycolysis)
- Renal medulla
- Testes
- Brain (partial — even ketoadapted brain needs ~30g glucose/day)

**The order of macronutrient depletion in starvation:**
1. Carbohydrate stores (glycogen) — exhausted in ~16–24 hours
2. Fat stores — primary fuel for days to weeks
3. Protein (structural) — sacrificed last (muscle wasting of starvation)

**Metabolic interrelationships between organs:**

| Organ | Fuel produced | Fuel consumed |
|---|---|---|
| **Liver** | Glucose (GNG), Ketone bodies, VLDL | Lactate, Glycerol, AA, FFA |
| **Muscle** | Lactate, Alanine | Glucose, FA, Ketones |
| **Adipose** | FFA, Glycerol | Glucose (in fed state) |
| **Brain** | Nothing | Glucose (fed), Ketones (starved) |
| **RBCs** | Lactate | Glucose (always) |
| **Kidney** | Glucose (GNG, inner cortex) | Glucose, Lactate, FA, Ketones |

---

### The Clinical Bridge

| Clinical State | Metabolic Phase | Key Abnormality |
|---|---|---|
| **Surgical fasting (NPO)** | Short fasting | Glycogen depleted; begin GNG; reason for IV glucose in prolonged NPO |
| **Marathon running** | Early-prolonged | Glycogen depletion ("hitting the wall"); glucose-alanine cycle active; fat burning |
| **Kwashiorkor vs Marasmus** | Chronic protein-energy malnutrition | Kwashiorkor: adequate calories, no protein → low albumin, oedema; Marasmus: total calorie deficit → muscle wasting, no oedema |
| **Anorexia nervosa** | Prolonged starvation | Ketoadaptation; low IGF-1; bradycardia; lanugo hair (cortisol↑ + fat loss) |
| **Refeeding syndrome** | Ending starvation | Sudden glucose load → ↑ insulin → K⁺/PO₄/Mg²⁺ rush into cells → life-threatening hypophosphataemia |

---

### The PYQ Trap

Starvation questions test the sequence of fuel use. The critical fact: **Fatty acid oxidation supplies ~60% of energy in fasting, but the brain cannot use FA.** Ketone bodies bridge this gap. Questions may give a clinical vignette and ask which fuel predominates at a given time point — match the timeline above.

---

## SM-14 | DIABETES MELLITUS — THE COMPLETE METABOLIC STORY

**Clinical essence:** *Diabetes is not a disease of glucose — it is a disease of fuel signalling. Type 1 is absolute insulin deficiency; Type 2 is insulin resistance. Both derange every pathway in this module simultaneously.*

---

### The Irreducible Core

**Type 1 DM: Absolute insulin deficiency**
- Autoimmune destruction of β-cells
- Zero insulin → every insulin-activated process fails
- Unopposed glucagon → all glucagon-activated processes maximised
- Net result: Hyperglycemia + DKA (see SM-12)

**Type 2 DM: Insulin resistance + relative deficiency**
- Peripheral resistance (GLUT4 fails to translocate despite insulin)
- Compensatory β-cell hypersecretion → eventually β-cell burnout
- Hyperglycemia without (early) ketosis (some insulin present suppresses ketogenesis)
- Can progress to HONK (Hyperosmolar Non-Ketotic state)

**Biochemical derangements in uncontrolled DM:**

| Parameter | Type 1 DM | Type 2 DM |
|---|---|---|
| Blood glucose | ↑↑↑ | ↑↑ |
| Insulin | ↓↓↓ | Normal/↑ (early), ↓ (late) |
| Glucagon | ↑↑ | ↑ |
| FFA | ↑↑ | ↑ |
| Ketones | ↑↑↑ (DKA) | Mild/absent |
| VLDL | ↑↑ | ↑ |
| LPL activity | ↓↓ | ↓ |
| HSL activity | ↑↑ | ↑ |
| HbA1c | ↑↑ | ↑ |

**Monitoring tools:**

| Test | Reflects | Time window | Notes |
|---|---|---|---|
| Blood glucose | Instant | At that moment | — |
| HbA1c | Average glycemia | 8–12 weeks (RBC lifespan) | Unreliable in haemolysis |
| **Fructosamine** | Average glycemia | **2–3 weeks** | Glycated **albumin** (not Hb); use in haemolysis |
| OGTT | Beta-cell response | 2 hours after 75g glucose | Diagnosis of DM |
| C-peptide | Endogenous insulin | — | Low in Type 1, normal/high in Type 2 or insulinoma |

**Complications — biochemical basis:**
- **Polyol pathway:** Glucose → sorbitol (aldose reductase) → fructose → osmotic damage → cataracts, neuropathy, retinopathy
- **AGE (Advanced Glycation End-products):** Non-enzymatic glycation of proteins → vessel wall damage → nephropathy
- **DAG/PKC activation:** From excess glucose → endothelial dysfunction
- **Oxidative stress:** ↑ ROS from hyperglycemia → cumulative vascular damage

**HbA1c formation:** Non-enzymatic glycation of N-terminal valine of Hb β-chain by glucose. Reflects the integrated glucose exposure over the RBC lifespan (~120 days; 8–12 week test window).

---

### The Clinical Bridge

| Drug | Mechanism | Relevant Biochemistry |
|---|---|---|
| **Insulin** | Replaces missing hormone | Activates GLUT4, inhibits HSL, activates LPL, glycogen synthase |
| **Metformin** | Inhibits Complex I of ETC → ↑ AMP:ATP → activates AMPK | AMPK inhibits ACC (↓ lipogenesis) and inhibits hepatic GNG (PEPCK ↓) |
| **Sulfonylureas** | Close KATP channels in β-cells → depolarisation → Ca²⁺ influx → insulin release | Acts at the glucokinase/GLUT2 sensing step downstream |
| **GLP-1 agonists** | Mimic incretin → glucose-dependent insulin release | Incretin effect: gut secretes GLP-1 after meals → enhances β-cell response |
| **SGLT2 inhibitors** | Block glucose reabsorption in renal tubule | Cause glucosuria; also reduce cardiac preload → heart failure benefit |
| **Thiazolidinediones** | Activate PPARγ → improve insulin sensitivity in adipose | ↑ GLUT4 expression |

---

### The PYQ Trap

**PYQ (INI-CET Nov '22):** *Fructosamine is a glycated product of albumin.* In haemolysis, HbA1c is falsely low (short RBC lifespan). Fructosamine (glycated albumin) reflects 2–3 weeks and is unaffected by RBC turnover.

**PYQ (INI-CET Nov '22):** *GLUT4 tissues = muscle + adipose + heart.* These three are insulin-dependent. Everything else (brain, RBCs, liver, kidney) is insulin-independent for glucose uptake.

**Key exam trap:** Type 2 DM patients do NOT typically present in DKA because residual insulin suppresses ketogenesis. They may present in HONK (very high glucose, high osmolality, no ketoacidosis, severe dehydration).

---

## SM-15 | LIPID DISORDERS, EICOSANOIDS, ALCOHOL & FATTY LIVER

**Clinical essence:** *The clinical endpoints of disordered lipid metabolism — from NSAID targets to the biochemistry of a fatty liver in an alcoholic.*

---

### The Irreducible Core

**Eicosanoids — autocrine/paracrine lipid mediators:**
All derived from **arachidonic acid (20:4, ω-6)** released from membrane phospholipids by phospholipase A₂.

```
Arachidonic acid
   ├── COX-1/COX-2 → Prostaglandins, Thromboxanes, Prostacyclin
   └── Lipoxygenase (LOX) → Leukotrienes
```

| Eicosanoid | Key Actions | Clinical |
|---|---|---|
| **PGE₂** | Vasodilation, pain sensitisation, fever, ↑ cAMP in many cells | NSAIDs reduce fever/pain by blocking PGE₂ |
| **Thromboxane A₂ (TXA₂)** | Platelet aggregation, vasoconstriction | Aspirin (irreversible COX-1 inhibition) → ↓ TXA₂ → antiplatelet |
| **Prostacyclin (PGI₂)** | Anti-platelet, vasodilation | Made by endothelium; opposes TXA₂ |
| **Leukotrienes (LTC₄, LTD₄, LTE₄)** | Bronchoconstriction, ↑ mucus | Montelukast (LT receptor antagonist) → asthma |
| **LTB₄** | Neutrophil chemotaxis | Inflammation |

**NSAIDs:** Block COX-1 and COX-2 → ↓ prostaglandins → analgesia/anti-pyrexia/anti-inflammatory. COX-1 is constitutive (gastric protection); COX-2 is inducible (inflammation). Selective COX-2 inhibitors (celecoxib) spare gastric mucosa but increase cardiovascular risk (↓ PGI₂ without ↓ TXA₂).

---

**Alcohol Metabolism:**
```
Ethanol → Acetaldehyde [Alcohol dehydrogenase (ADH); requires NAD⁺]
         → Acetate [Aldehyde dehydrogenase (ALDH); requires NAD⁺]
         → Acetyl-CoA (in liver cells)
```
- Both steps generate **NADH** → massive elevation of NADH:NAD⁺ ratio in liver
- NADH excess consequences:
  - ↓ Gluconeogenesis (NAD⁺ needed; OAA → Malate)
  - → Hypoglycaemia (alcohol hypoglycaemia)
  - ↑ Fatty acid synthesis
  - ↑ Lactate (LDH shifts pyruvate → lactate) → Lactic acidosis
  - ↑ Ketogenesis (acetyl-CoA + OAA deficit)
  - ↑ TG accumulation → **Alcoholic fatty liver (steatosis)**

**Disulfiram (Antabuse):** Inhibits ALDH → acetaldehyde accumulates → flushing, nausea, tachycardia → **alcohol aversion therapy**.

---

**Fatty Liver (Hepatic Steatosis):**
Occurs when TAG accumulation in hepatocytes exceeds export (as VLDL).

**Causes and mechanisms:**

| Cause | Biochemical Mechanism |
|---|---|
| **Alcohol** | ↑ NADH → ↓ FA oxidation + ↑ FA synthesis + ↓ VLDL secretion |
| **Obesity/NAFLD** | ↑ lipogenesis, insulin resistance → FFA flood liver |
| **Kwashiorkor** | Protein deficiency → ↓ ApoB-100 → cannot assemble VLDL → fat trapped in liver |
| **CCl₄ toxicity** | Free radical damage → destroys ER → VLDL assembly fails |
| **Tetracyclines** | Inhibit VLDL secretion |
| **Orotic acid accumulation** | (Urea cycle disorder treatment side effect) Blocks VLDL secretion |

---

### The PYQ Trap

**Eicosanoid PYQ logic:** Aspirin's unique mechanism is **irreversible** COX inhibition (acetylation of serine). All other NSAIDs are reversible. This is why low-dose aspirin works as an antiplatelet — platelets have no nucleus (cannot synthesise new COX), so aspirin permanently disables their COX for the platelet's lifespan (~7–10 days).

**Alcohol metabolism PYQ trap:** The high NADH ratio is the unifying explanation for FOUR consequences of alcoholism: hypoglycaemia, lactic acidosis, fatty liver, and ketosis. If a question describes any combination of these in a patient who "drinks heavily," the answer traces back to ↑ NADH.

---

# END-OF-MODULE CLINICAL MAP

## THE DKA DETECTIVE CASE
### *"How does one missing hormone produce 12 abnormal labs?"*

---

**The Patient:** 19-year-old with Type 1 DM. Missed insulin for 48 hours. Presents with vomiting, fruity breath, rapid deep breathing (Kussmaul), drowsiness. Labs show: ↑ glucose, ↑ ketones, metabolic acidosis (↓ pH, ↓ HCO₃⁻, ↓ pCO₂), ↑ serum K⁺, ↑ BUN, ↓ Na⁺, ↑ TG, ↑ amylase.

---

**Trace each finding through this module:**

```
ABSENT INSULIN
│
├─→ No GLUT4 translocation (SM-1, SM-14)
│    └─→ Glucose cannot enter muscle/adipose → ↑↑ Blood glucose
│         └─→ Glucose exceeds renal threshold (180 mg/dL) → Glucosuria
│              └─→ Osmotic diuresis → Dehydration, ↑ BUN (prerenal)
│                   └─→ Na⁺ lost in urine → ↓ Na⁺ (also diluted by osmotic shift)
│
├─→ Glucagon unopposed (SM-1)
│    ├─→ Glycogen phosphorylase activated → Glycogenolysis → more glucose (↑↑ BG)
│    ├─→ PEPCK/FBPase activated → Gluconeogenesis → more glucose
│    └─→ HSL activated (SM-10, SM-11)
│         └─→ Massive FFA release from adipose
│              ├─→ FFA floods liver → Acetyl-CoA↑↑
│              │    └─→ OAA depleted (used for GNG) → Acetyl-CoA cannot enter TCA
│              │         └─→ Ketogenesis ↑↑↑ (SM-12)
│              │              ├─→ Acetoacetate + β-Hydroxybutyrate → Metabolic acidosis
│              │              │    ├─→ ↓ pH, ↓ HCO₃⁻
│              │              │    ├─→ H⁺ enters cells → K⁺ exits cells → ↑ Serum K⁺
│              │              │    │    (But total body K⁺ is LOW from renal losses)
│              │              │    └─→ Compensatory hyperventilation → ↓ pCO₂ (Kussmaul breathing)
│              │              └─→ Acetone → Fruity breath
│              └─→ FFA also packaged into VLDL by liver (no LPL to clear it) → ↑ TG
│                   └─→ Lipaemia can cause spurious ↑ amylase (pancreatitis also triggered)
│
└─→ No inhibition of protein catabolism
     └─→ Amino acids → Gluconeogenesis substrate (↑↑ glucose further)
```

**The complete picture:**

| Lab Finding | Pathway | Module |
|---|---|---|
| ↑ Blood glucose | No GLUT4; ↑ GNG; ↑ glycogenolysis | SM-1, SM-7, SM-8 |
| Glucosuria | Exceeds transport maximum | SM-2 |
| ↑ Ketones (Rothera's +) | Unrestrained ketogenesis | SM-12 |
| ↓ pH, ↓ HCO₃⁻ | Ketoacids consume buffer | SM-12 |
| ↓ pCO₂ | Kussmaul hyperventilation (compensation) | SM-12 |
| ↑ Serum K⁺ (but low total body K⁺) | H⁺/K⁺ exchange; renal K⁺ loss in osmotic diuresis | SM-12 |
| ↓ Na⁺ | Osmotic dilution + urinary loss | SM-14 |
| ↑ BUN | Dehydration (prerenal) + protein catabolism | SM-8, SM-14 |
| ↑ TG (↑ VLDL) | ↑ FFA → liver VLDL packaging + no LPL | SM-10 |
| Fruity breath | Acetone (spontaneous decarboxylation of AcAc) | SM-12 |
| Kussmaul breathing | Respiratory compensation for metabolic acidosis | SM-12 |
| ↑ Amylase | Hypertriglyceridaemia-induced pancreatitis | SM-10, SM-15 |

---

**Treatment logic maps back through the pathways:**
- **Insulin:** Reverses EVERYTHING — activates GLUT4, inhibits HSL, inhibits ketogenesis, activates LPL, inhibits GNG
- **IV Fluids:** Corrects osmotic diuresis, dilutes glucose
- **K⁺ replacement:** Critical — as insulin drives K⁺ INTO cells, serum K⁺ drops precipitously; can cause fatal arrhythmia
- **Bicarbonate:** Only if pH <6.9 (controversial — worsens cerebrospinal alkalosis paradoxically)

---

## MODULE COMPLETION CHECKLIST

After completing this module, you should be able to:

- [ ] Explain every metabolic change in DKA by tracing back to absent insulin
- [ ] Name the enzyme defect, accumulated substrate, and clinical presentation for all 7 GSDs
- [ ] Distinguish Von Gierke, Cori's, Pompe's, and McArdle's disease from a clinical vignette
- [ ] Explain why fatty acids cannot contribute net carbons to gluconeogenesis
- [ ] Trace the path from a high-carbohydrate meal to triglyceride storage (5 enzymes)
- [ ] Name 4 inhibitors of Complex IV and explain their clinical presentation
- [ ] Explain why G6PD-deficient patients have haemolysis with primaquine
- [ ] Interpret the Lineweaver-Burk plot for competitive vs non-competitive inhibition
- [ ] Explain alcohol hypoglycaemia using the NADH ratio concept
- [ ] Explain why the brain shifts to ketones in starvation and the timeline of this switch
- [ ] Explain the mechanism of action of: Metformin, Statins, NSAIDs, Aspirin, Disulfiram, Sulfonylureas
- [ ] Explain Tangier disease, Refsum's disease, MCADD, and Familial Hypercholesterolaemia from mechanism to clinic

---

*Cross-references to other Pillars:*
- *Enzyme kinetics (Lineweaver-Burk, inhibition types) → Pillar 3 (SM-3)*
- *Vitamins as cofactors in these pathways (B1, B2, B3, B5, B6, B7, B12) → Pillar 4*
- *Haem synthesis (uses Succinyl-CoA from TCA) → Pillar 3*
- *Insulin receptor signalling (second messengers) → Pillar 4*
