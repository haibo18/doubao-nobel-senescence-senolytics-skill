# Cellular Senescence and Senolytic Clearance of Senescent Cells

- Date: 2026-12-03 13:08 (Asia/Shanghai)
- Field: Physiology or Medicine
- Status: Open — formal statement, NOT proved
- Languages: [中文 README](./README.md) · [English README](./README.en.md)

## Background

Cellular senescence is a state of essentially irreversible replicative arrest accompanied by chromatin changes, apoptosis resistance, and reprogrammed metabolism and secretion. Through the senescence-associated secretory phenotype (SASP), senescent cells release pro-inflammatory cytokines and matrix-remodelling factors that affect the surrounding tissue microenvironment in a paracrine manner. Senescence was first described by Leonard Hayflick and Paul Moorhead in their 1961 work on in vitro replicative senescence.

Key advances and researchers:

- **Judith Campisi (1948–2024, Buck Institute for Research on Aging)**: in 1999 she and colleagues identified SA-β-gal, a marker for senescent cells in living tissue; she co-defined the senescence-associated secretory phenotype (SASP) in one of three parallel studies in 2008; in 2014 the lab reported the 3MR mouse model for identifying p16-driven senescent cells in vivo; she was a scientific founder of Unity Biotechnology. Her honours include election to the U.S. National Academy of Sciences, the Fondation Ipsen Longevity Prize, the Olav Thon Foundation International Prize in Natural Sciences and Medicine, and the AFAR Irving S. Wright Award of Distinction.
- **Jan van Deursen (Mayo Clinic)**: in 2011 genetic ablation of p16INK4A-positive senescent cells in a progeroid mouse model delayed tissue deterioration; in 2016 a similar result was reproduced in naturally aged mice, regarded as a conceptual proof of concept for the field.
- **James L. Kirkland (Mayo Clinic)**: in 2015 his team coined the term “senolytics” in *Aging Cell* and reported the first senolytic combination, dasatinib plus quercetin (D+Q); in 2017 they reported in *Nature Communications* that D+Q selectively cleared senescent cells in idiopathic pulmonary fibrosis (IPF) mice and improved lung function.
- **Clinical and extended routes**: D+Q has been studied in small phase I/exploratory studies in IPF, diabetic kidney disease, and early Alzheimer’s disease, mainly reporting safety and biomarker signals. A second route uses engineered T cells: a 2020 Memorial Sloan Kettering study reported uPAR-CAR-T clearance of senescent cells in mouse liver-fibrosis models (*Nature*), and a 2023 West China Hospital (Sichuan University) team reported NKG2D-CAR-T clearance of senescent cells in mice and non-human primates (*Science Translational Medicine*).

## Proposition

Core open question (plain language): in humans, can selective clearance of senescent cells reduce the burden of age-related disease and extend healthspan without interfering with physiological functions such as tissue repair, wound healing, and early tumour suppression?

Formal target (Lean 4 stub, see `Topic.lean`): in an abstract “senescent-cell burden — SASP inflammation — tissue function — intervention response” model, state the property that senescent-cell burden and tissue-function indicators remain within target ranges under a given intervention. This is currently an open `sorry` goal, not a completed proof.

Unresolved difficulties include: senescent cells play beneficial roles in tissue repair, wound healing, embryonic development, and early tumour suppression, so broad clearance may disturb normal homeostasis; existing senolytics have limited selectivity and off-target cytotoxicity; animal benefits have not yet fully translated into reproducible clinical endpoints.

## Expected Contribution

If the causal link between senescent-cell burden and age-related disease, and the window for safe intervention, are more rigorously validated in humans, senolytics or engineered immune-cell routes could offer a new therapeutic paradigm for chronic inflammation, fibrosis, metabolic, and neurodegenerative age-related diseases; the SASP and antagonistic-pleiotropy framework would also deepen the understanding of the relationship between cancer and ageing.

## Limits and Risks

- Inclusion as a Nobel-track candidate is a topic selection based on public research heat, citation influence, and third-party candidate lists. It is **not a prize prediction**, and this repository reports no original research result.
- Clinical evidence is mostly small phase I or open-label exploratory work; some corporate pipelines missed primary endpoints (e.g., the UBX0101 phase II knee-osteoarthritis study did not meet its primary efficacy endpoint), and broad clinical benefit still requires randomized controlled trials.
- Senescent cells have a paradoxical “beneficial early in life, harmful later” role (“good citizens, bad neighbours” paradigm); the safety and tissue specificity of long-term, repeated clearance are unclear.
- A key representative researcher, Judith Campisi, died in January 2024; the Nobel Prize is generally not awarded posthumously, so attribution and eligibility are uncertain. This repository makes no claim about who might receive any prize.
- The cloud runtime has no Lean toolchain or prebuilt Mathlib cache; `Topic.lean` is limited to what the core library can express, and `lake build` is **not guaranteed to pass**. `sorry` does not represent a completed proof.

## References

1. Journal of Sichuan University (Medical Science Edition): inflammation-amplification network driven by senescent cells; senolytics (D+Q, Navitoclax, FOXO4-DRI, fisetin, etc.) and translational challenges; UBX0101 missed its phase II knee-osteoarthritis endpoint. https://ykxb.scu.edu.cn/article/doi/10.12182/20260760511
2. The Paper: Kirkland’s team coined senolytics and D+Q in *Aging Cell* (2015); 2017 *Nature Communications* IPF mouse study; background on senescence and SASP. https://m.thepaper.cn/baijiahao_15754714
3. Jiemian News: van Deursen 2011 progeroid-mouse genetic ablation and 2016 reproduction in naturally aged mice; origins of Unity Biotechnology; healthspan versus lifespan. https://www.jiemian.com/article/2593371.html
4. PNAS memorial: Campisi and SA-β-gal (1999), SASP, 3MR mouse (2014), and the senolytics/senomorphics conceptual framework. https://www.pnas.org/doi/pdf/10.1073/pnas.2406477121
5. Wikipedia: Judith Campisi (1948–2024), Buck Institute, cellular senescence and SASP; Fondation Ipsen Longevity Prize, Olav Thon Foundation Prize. http://www.shturl.cc/09aac2841c0c0686389011c2518495ea
6. Dazhong Health: CAR-T routes to clear senescent cells; 2020 MSK uPAR-CAR-T (*Nature*); 2023 West China Hospital NKG2D-CAR-T (*Science Translational Medicine*). http://health.dzwww.com/jkxw/cyyw/202611/t20261103_18264508.htm
7. MDPI Pharmaceuticals: D+Q dosing, safety, and biomarker signals in phase I studies of IPF, diabetic kidney disease, and early Alzheimer’s disease. https://www.mdpi.com/1424-8247/17/1/70/pdf?version=1704339003
8. Chinese Academy of Sciences: the 2025 Nobel Prize in Physiology or Medicine was awarded for peripheral immune tolerance (Blum, Ramsdell, Sakaguchi); this topic is distinct from that awarded direction. https://www.cas.cn/kj/202510/t20251007_5084594.shtml

## Repository Structure

```
├── README.md          # Chinese abstract
├── README.en.md      # English abstract
├── Topic.lean        # Lean 4 open-goal stub
├── lakefile.toml
├── lean-toolchain
└── CHANGELOG.md
```

## License

Documentation and code are distributed under Apache-2.0. Lean 4 and Mathlib remain the property of their respective rights holders.
