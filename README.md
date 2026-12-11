# Disease-Mutation-Mapping-on-3D-Structures

### Project Summary: 3D Mapping of *TP53* (`P04637`) Missense Variants

* **Protein & Variant Selection**
* Selected human cellular tumor antigen p53 (`TP53`, UniProt `P04637`, 393 amino acids) and curated 7 missense variants (excluding frameshifts and duplications).
* Grouped 5 pathogenic/likely pathogenic variants in the DNA-binding core domain (`Q144L`, `V173L`, `M243T`, `V274I`, `C277S`) and 2 benign variants near N-terminal/linker boundaries (`L93M`, `Q100H`).


* **Reference Structures Retrieved**
* **Experimental structure (`2OCJ`):** Wild-type *Homo sapiens* p53 DNA-binding core domain determined by X-ray crystallography at $2.05\text{ \AA}$ resolution with a bound zinc (`ZN`) ion (4 chains `A–D`, spanning roughly UniProt `~94–312`).
* **Predicted full-length structure (`AF-P04637-F1`, v6):** Complete 393-residue AlphaFold model (average pLDDT `75.06`) with PAE confidence data covering the folded core alongside low-confidence/disordered N- and C-terminal regions.


* **3D Mapping & Structural Analysis in PyMOL**
* Loaded `2OCJ` and `AF-P04637-F1` into separate PyMOL sessions, isolated Chain A of `2OCJ`, removed solvent, and confirmed canonical UniProt residue numbering (`144`, `173`, `243`, `274`, `277`, and `100` present; `93` absent in `2OCJ`).
* Highlighted the 5 pathogenic core residues in red, benign `Q100` and AlphaFold `L93` in cyan, and the bound `ZN` ion in yellow, then labelled residues and measured the proximity of `M243` to `ZN`.


* **Key Structural Findings**
* Pathogenic variants disrupt the folded core via steric clashes/core destabilization (`V173L`, `V274I`), local hydrogen-bonding disruption (`Q144L`), perturbation near the $\text{Zn}^{2+}$-binding environment (`M243T`), or direct alteration of a DNA-contacting residue (`C277S`).
* Benign variants (`L93M`, `Q100H`) sit outside the buried core—at a flexible/disordered boundary or solvent-exposed edge—where substitutions are tolerated without disrupting core stability, $\text{Zn}^{2+}$ binding, or DNA contacts.





### Suggested GitHub Repo Layout

* `README.md` — Project overview, variant table, structural findings, and key PyMOL commands
* `structures/` — `2OCJ` coordinate file (`.cif`/`.pdb`) and `AF-P04637-F1-model_v6` structure/PAE files
* `scripts/` — PyMOL command log / `.pml` script for reproducing chain isolation, residue selections, labels, and `ZN` distance measurements
* `figures/` — Screenshots of `2OCJ` Chain A (mapped variants, labels, and `M243`–`ZN` distance) and the AlphaFold `L93` view

Would you like this formatted directly into a ready-to-copy `README.md` file?
