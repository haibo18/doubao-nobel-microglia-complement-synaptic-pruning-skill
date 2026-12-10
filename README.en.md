# Microglia and the Classical Complement Cascade (C1q–C3–CR3) in Developmental Synaptic Pruning

> - **Date / 日期：** 2026-12-11 04:09 (Asia/Shanghai)
> - **Field / 学科：** Physiology or Medicine (neuroscience / neuro-immune interactions)
> - **Status / 状态：** Open — formal statement, NOT proved
> - **License / 许可：** Apache-2.0

This repository tracks a high-visibility, milestone-rich but not-yet-recognized research direction as part of the hourly Nobel-candidate topic series.

## 1. Background

During the postnatal critical period, the formation of mature neural circuits requires the **selective elimination (pruning) of weak, superfluous or inappropriate synapses** while stronger connections are preserved and strengthened. This process was long viewed as activity-dependent competition among neurons themselves, but its molecular tag and executing cell remained unknown.

The classical complement cascade is part of peripheral innate immunity: C1q, its initiating protein, binds and opsonizes pathogens, dead cells or debris, triggers a protease cascade that deposits the downstream protein C3 on the target surface, and phagocytes then clear the target through complement receptors.

**Milestone paper (2007):** On 2007-12-14, Beth Stevens, Nicola J. Allen, Luis E. Vazquez, Gareth R. Howell, Karen S. Christopherson, Navid Nouri, Kristina D. Micheva, Adrienne K. Mehalow, Andrew D. Huberman, Benjamin Stafford, Alexander Sher, Alan M. Litke, John D. Lambris, Stephen J. Smith, Simon Wm. John and Ben A. Barres published the founding work in *Cell* (131:1164–1178), using the mouse retinogeniculate (dLGN) system:

- Postnatal neurons, induced by immature astrocytes, express C1q, which localizes to synapses throughout the postnatal CNS and retina;
- Mice lacking C1q or downstream C3 show failure of anatomical refinement of retinogeniculate connections, with lateral geniculate neurons retaining excess retinal innervation and a sustained synapse-elimination defect;
- Neuronal C1q is normally downregulated in the adult CNS, but in a mouse glaucoma model it becomes upregulated and synaptically relocalized early in disease, suggesting complement-mediated synapse elimination may be aberrantly reactivated in neurodegeneration.

**Identity of the executing cell (2012):** Schafer, Lehrman, Kautzman, Koyama, Mardinly, Yamasaki, Ransohoff, Greenberg, Barres and Stevens showed in *Neuron* (74(4):691–705, DOI 10.1016/j.neuron.2012.03.026, PMID 22632727) that microglia (the resident CNS professional phagocytes) engulf tagged presynaptic inputs at the postnatal pruning peak (mouse P5), dependent on neural activity and on the microglia-specific complement receptor CR3 (CD11b–CD18) and its ligand C3; deleting C3 or CR3 reduces microglial synapse engulfment and causes sustained deficits in eye-specific segregation.

**Follow-up mechanisms:** Bialas & Stevens (2013) identified astrocyte-derived TGF-β as the factor inducing neuronal C1q; deleting TGF-β receptor II in RGCs phenocopies the complement-KO pruning defect. Hong et al. (2016) found that oligomeric Aβ (oAβ) induces C1q in an Alzheimer's disease model, and blocking C1q/C3/CR3 reduces synapse loss; Shi et al. (2017) showed C3 deletion reverses cognitive decline, synapse loss and inflammation in a late-stage AD model; Lehrman et al. (2018) identified the CD47–SIRPα "don't-eat-me" signal that protects synapses from excessive pruning.

**Core model:** Astrocytes induce neuronal C1q via TGF-β → the classical cascade deposits C3 as a tag on less-active synapses → microglia engulf those tagged weak synapses through CR3, preserving strong connections; aberrant adult reactivation may drive synapse loss in Alzheimer's disease and excessive/insufficient pruning in autism- and schizophrenia-associated models.

## 2. Open Problem

The open problem registered as a Lean 4 stub: **whether a unified, quantitatively predictive mechanism exists by which astrocyte-TGF-β-induced neuronal C1q, C3 deposited on weak synapses, and microglial CR3-mediated phagocytosis are coupled in an activity-ordered manner during the postnatal critical period to determine precisely which synapses are retained and which are cleared, and why aberrant adult reactivation produces disease-related synapse loss or abnormal connectivity.**

Specific unresolved points:

1. **Quantitative activity-tagging rule:** which activity level and homeostatic signal govern C1q/C3 deposition; no predictive threshold model yet;
2. **Multi-pathway coordination:** some pruning persists after C1q/C3 KO, indicating synergy with MHC-I, neuronal pentraxins (NP1/NP2), CD47–SIRPα; weights and division of labor are unclear;
3. **Causality in disease:** complement upregulation correlates with abnormal synapses in AD/autism/schizophrenia models, but direction of causality, human validation and druggability remain under study;
4. **Therapeutic window and safety:** systemic complement inhibition affects peripheral immunity; CNS-targeted intervention without impairing normal immune clearance remains difficult.

> This is an open research topic, not a decidable mathematical theorem; the `sorry` in `Topic.lean` denotes an absent proof object, not a completed proof.

## 3. Expected Contribution

- **Neural development mechanism:** bringing innate-immune complement and microglia into the core framework of circuit refinement, moving beyond a neuron-only competition view;
- **Disease mechanism:** providing a testable molecular hypothesis for early synapse loss in Alzheimer's disease and abnormal connectivity in autism and schizophrenia;
- **Therapeutic targets:** C1q, C3, CR3 and CD47–SIRPα become candidate intervention nodes in neurodegeneration and neuropsychiatric disease, with preclinical complement-blockade studies underway;
- **Interdisciplinary value:** a neuroscience–innate-immunology cross-paradigm advancing the neuro-immune interface.

## 4. Limits and Risks

- **Not yet awarded:** this direction has not received the Nobel Prize in Physiology or Medicine; "candidate" is a visibility/influence topic judgment, **not an award prediction**.
- **Evidence level:** core evidence comes mainly from mouse dLGN models and human correlative data; human causal evidence is limited, and mechanisms may differ across brain regions and stages.
- **Open disputes:** the adult role of microglia in plasticity and whether complement upregulation is cause or effect remain debated; some disease links have not replicated in humans.
- **Formalization boundary:** the biological mechanism cannot be directly converted into a provable proposition; the Lean file is a placeholder stub.
- **Fact boundary:** only facts traceable to public literature and institutional sources are registered; no award records, regulatory approvals or efficacy data are invented.

## 5. References

1. Stevens, B.; Allen, N. J.; ...; Barres, B. A. (2007) "The Classical Complement Cascade Mediates CNS Synapse Elimination", *Cell* 131:1164–1178; Stanford Medicine official news release (2007-12-13): <https://med.stanford.edu/news/all-news/2007/12/immune-system-may-target-some-brain-synapses-stanford-researchers-find.html>
2. Schafer, D. P.; Lehrman, E. K.; ...; Barres, B. A.; Stevens, B. (2012) "Microglia Sculpt Postnatal Neural Circuits in an Activity and Complement-Dependent Manner", *Neuron* 74(4):691–705; listed in the *Nature Reviews Immunology* review "The complement cascade repurposed in the brain": <https://www.nature.com/articles/s41577-021-00621-z>
3. PMC review "Complement and microglia dependent synapse elimination in brain development" (Stevens 2007, Schafer 2012, Bialas & Stevens 2013 TGF-β, Lehrman 2018 CD47–SIRPα): <https://pmc.ncbi.nlm.nih.gov/articles/PMC9066608/pdf/nihms-1750784.pdf>
4. American Physiological Society review "Microglia-mediated synaptic elimination in neuronal development and disease" (C3/CR3 phagocytosis; Hong 2016 and Shi 2017 AD models): <https://journals.physiology.org/doi/pdf/10.1152/jn.00021.2017>
5. Boston Children's Hospital official researcher page: Beth Stevens biography and honors (2012 PECASE, 2015 MacArthur Fellowship): <https://research.childrenshospital.org/researchers/beth-stevens>
6. Stanford Wu Tsai Neurosciences Institute obituary: Ben Barres (1954-09-13 – 2017-12-27, glia pioneer): <https://neuroscience.stanford.edu/news/neuroscientist-ben-barres-who-identified-crucial-roles-glial-cells-dies-63>
7. NobelPrize.org all Nobel Prizes in Physiology or Medicine (for checking prior awards and avoidance): <https://www.nobelprize.org/prizes/medicine/all-nobel-prizes-in-physiology-or-medicine/>

## 6. Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # English abstract, section-by-section aligned with Chinese
├── Topic.lean       # Lean 4 open-problem stub (namespace NobelDaily)
├── lakefile.toml    # Lake build config (defaultTargets / lean_lib = NobelDaily)
├── lean-toolchain  # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## 7. Honesty Boundary (must read)

- "Candidate" is a topic judgment based on public research visibility and influence; it **is not an award prediction and does not represent original research**; the repository registers an existing public direction, not a new discovery made here.
- The cloud runtime **has no Lean toolchain or Mathlib cache**; `lake build` success is not guaranteed; the `sorry` in `Topic.lean` **does not mean a completed proof**, only an open goal with an absent proof object.
- All names, institutions, years, papers and data come from the traceable public sources above; unverified items are not written in.

## 8. License

This repository content is licensed under **Apache License 2.0**.
