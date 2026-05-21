# neurovascular-robotics-notes
Robotic assisted platform for neurovascular intervention not available


# Reading Notes

Learning roadmap for the FAMS & Su's Lab @ NYU Tandon. 
Goal: understand the field end-to-end by end of May 2026, then keep expanding.


## How to use this

- Check boxes as you go: `- [x]`
- Add notes in `/notes/` as you read — one file per topic
- Add papers at the bottom of each section as you find them


## Stage 1 — Clinical Foundation 

> You need to know *why* the robots exist before you understand *how* they work. These cover the procedures neurovascular robots are designed to assist with.

- [ ] **Bravo et al. (2022)** — "Robotics and Artificial Intelligence in Endovascular Neurosurgery" — *Cureus* — good broad overview of the clinical landscape. [DOI: 10.7759/cureus.23662](https://doi.org/10.7759/cureus.23662)
- [ ] Read up on **mechanical thrombectomy** (stroke treatment) and **aneurysm coiling** — these are the two main target procedures. Wikipedia is fine to start.
- [ ] Learn basic **cerebrovascular anatomy**: Circle of Willis, ICA, MCA, ACA, basilar artery — draw it out, don't just read it.
- [ ] **"Toward AI-Powered Neurovascular Intervention"** — *Stroke* (AHA Journals, 2025) — covers imaging-to-robot pipeline, good for connecting clinical and engineering sides. [Link](https://www.ahajournals.org/doi/10.1161/STROKEAHA.125.053121)

---

## Stage 2 — Robot Mechanics

> The two main robot types in this space: continuum/concentric tube robots for navigating tight anatomy, and catheter-based systems for endovascular access.

### Continuum & Concentric Tube Robots (CTRs)
- [ ] **Webster & Jones (2010)** — "Design and Kinematic Modeling of Constant Curvature Continuum Robots" — *IEEE TRO* — the foundational continuum robot paper. [DOI: 10.1109/TRO.2010.2044152](https://doi.org/10.1109/TRO.2010.2044152)
- [ ] **Bergeles et al. (2015)** — "Concentric Tube Robot Design and Optimization Based on Task and Anatomical Constraints" — *IEEE TRO* — core CTR design paper, Dupont Lab (Harvard). [DOI: 10.1109/TRO.2014.2378431](https://doi.org/10.1109/TRO.2014.2378431)
- [ ] **Nwafor et al. (2023)** — "Design and Fabrication of Concentric Tube Robots: A Survey" — good if you want a comprehensive overview of the whole CTR design space. [PDF](https://gjlaurent.github.io/assets/papers/Nwafor2023design.pdf)

### Endovascular Catheter Robots
- [ ] **Stamhankar et al. (2025)** — "An Anatomy-specific Guidewire Shaping Robot for Improved Vascular Navigation" — WPI FuTURE Lab — directly relevant to neurovascular catheter navigation. [arXiv](https://arxiv.org/pdf/2602.04050)
- [ ] **Kim et al. (2022)** — "Dexterous Helical Magnetic Robot for Improved Endovascular Access" — *Science Robotics* — magnetic steering approach, important design paradigm.

---

## Stage 3 — Sensing & Imaging

> You can't control what you can't see. This section covers how robots "see" inside the body.

- [ ] Read about **DSA (Digital Subtraction Angiography)** and **fluoroscopy** — the standard intraoperative imaging for neurovascular procedures. These are what the surgeon sees in the OR.
- [ ] **Force/haptic feedback** — read the Bergholz et al. (2023) meta-analysis: "The Benefits of Haptic Feedback in Robot-Assisted Surgery" — *Scientific Reports*. [DOI: 10.1038/s41598-023-46641-8](https://doi.org/10.1038/s41598-023-46641-8)
- [ ] Look into **tip force sensing** and **sensorized catheters** — search IEEE Xplore: "force sensing endovascular catheter"

---

## Stage 4 — Control & Autonomy

> How do you make these robots actually move safely and intelligently?

- [ ] **"Autonomous Guidewire Navigation for Robot-assisted Endovascular Interventions"** — knowledge-driven visual guidance. [arXiv:2403.05748](https://arxiv.org/abs/2403.05748)
- [ ] **Reinforcement learning for catheter navigation** — search: "deep reinforcement learning endovascular catheter navigation" — Behr et al. (2019) is a cited entry point. https://www.researchgate.net/publication/335944376_Deep_Reinforcement_Learning_for_the_Navigation_of_Neurovascular_Catheters

