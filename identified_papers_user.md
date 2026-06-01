# Identified papers — user-curated stack VISION-based (Stack 3-VISION cap-stone)

Each entry is a paper from a user-curated folder/tree, identified by reading the PDF's actual page-1 content visually (not pdftotext regex). Cross-checked against OpenAlex via title-search + two-axis cross-check (title-Jaccard + filename-Jaccard). SUSPICIOUS entries are BLOCKED by the validate gate by default — any SUSPICIOUS entries appearing here mean the user explicitly opted in via `--include-suspicious`, and they carry a visible ⚠ SUSPICIOUS [FLAGGED] marker in the header for manual review.

---

1) Beber 2026 — Autonomous Robotic Tissue Palpation and Abnormalities Characterisation via Ergodic Exploration — Open MIND — DOI:10.48550/arxiv.2602.14287

   **Metadata (OpenAlex):**
   - **Title:** Autonomous Robotic Tissue Palpation and Abnormalities Characterisation via Ergodic Exploration
   - **DOI:** 10.48550/arxiv.2602.14287
   - **OpenAlex ID:** https://openalex.org/W7129694635
   - **Year:** 2026
   - **Venue:** Open MIND
   - **Type:** preprint  |  **Language:** None  |  **Refs:** 0  |  **Cited by:** 0  |  **OA status:** green
   - **Authors:**
     - Luca Beber
     - Edoardo Lamon
     - Saveriano, Matteo
     - Daniele Fontanelli
     - Luigi Palopoli
   - **Topics:** Soft Robotics and Applications, Ultrasound Imaging and Elastography, Piezoelectric Actuators and Control
   - **Concepts:** Computer science, Imaging phantom, Artificial intelligence, Computer vision, Morphing, Kalman filter
   - **Abstract:** We propose a novel autonomous robotic palpation framework for real-time elastic mapping during tissue exploration using a viscoelastic tissue model. The method combines force-based parameter estimation using a commercial force/torque sensor with an ergodic control strategy driven by a tailored Expected Information Density, which explicitly biases exploration toward diagnostically relevant regions by jointly considering model uncertainty, stiffness magnitude, and spatial gradients. An Extended Kalman Filter is employed to estimate viscoelastic model parameters online, while Gaussian Process Regression provides spatial modelling of the estimated elasticity, and a Heat Equation Driven Area Coverage controller enables adaptive, continuous trajectory planning. Simulations on synthetic stiffness maps demonstrate that the proposed approach achieves better reconstruction accuracy, enhanced segmentation capability, and improved robustness in detecting stiff inclusions compared to Bayesian Optimisation-based techniques. Experimental validation on a silicone phantom with embedded inclusions emulating pathological tissue regions further corroborates the potential of the method for autonomous tissue characterisation in diagnostic and screening applications.
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/application/Autonomous_Robotic_Tissue_Palpation_and_Abnormalities_Characterisation_via_Ergodic_Exploration.pdf

---

2) Higuera 2024 — Sparsh: Self-supervised touch representations for vision-based tactile sensing — arXiv (Cornell University) — DOI:10.48550/arxiv.2410.24090

   **Metadata (OpenAlex):**
   - **Title:** Sparsh: Self-supervised touch representations for vision-based tactile sensing
   - **DOI:** 10.48550/arxiv.2410.24090
   - **OpenAlex ID:** https://openalex.org/W4404348674
   - **Year:** 2024
   - **Venue:** arXiv (Cornell University)
   - **Type:** preprint  |  **Language:** en  |  **Refs:** 0  |  **Cited by:** 1  |  **OA status:** green
   - **Authors:**
     - Carolina Higuera
     - Akash Sharma
     - Chaithanya Krishna Bodduluri
     - Taosha Fan
     - Patrick Lancaster
     - Mrinal Kalakrishnan
     - Michael Kaess
     - Byron Boots
     - Mike Lambeta
     - Tingfan Wu
     - Mustafa Mukadam
   - **Topics:** Tactile and Sensory Interactions
   - **Concepts:** Computer vision, Computer science, Artificial intelligence, Multi-touch, Human–computer interaction
   - **Abstract:** In this work, we introduce general purpose touch representations for the increasingly accessible class of vision-based tactile sensors. Such sensors have led to many recent advances in robot manipulation as they markedly complement vision, yet solutions today often rely on task and sensor specific handcrafted perception models. Collecting real data at scale with task centric ground truth labels, like contact forces and slip, is a challenge further compounded by sensors of various form factor differing in aspects like lighting and gel markings. To tackle this we turn to self-supervised learning (SSL) that has demonstrated remarkable performance in computer vision. We present Sparsh, a family of SSL models that can support various vision-based tactile sensors, alleviating the need for custom labels through pre-training on 460k+ tactile images with masking and self-distillation in pixel and latent spaces. We also build TacBench, to facilitate standardized benchmarking across sensors and models, comprising of six tasks ranging from comprehending tactile properties to enabling physical perception and manipulation planning. In evaluations, we find that SSL pre-training for touch representation outperforms task and sensor-specific end-to-end training by 95.1% on average over TacBench, and Sparsh (DINO) and Sparsh (IJEPA) are the most competitive, indicating the merits of learning in latent space for tactile images. Project page: https://sparsh-ssl.github.io/
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/application/sparsh_paper.pdf

---

3) Nakamura 1994 — Global uniqueness for an inverse boundary problem arising in elasticity — Inventiones mathematicae — DOI:10.1007/bf01231541

   **Metadata (OpenAlex):**
   - **Title:** Global uniqueness for an inverse boundary problem arising in elasticity
   - **DOI:** 10.1007/bf01231541
   - **OpenAlex ID:** https://openalex.org/W4248913130
   - **Year:** 1994
   - **Venue:** Inventiones mathematicae
   - **Type:** article  |  **Language:** en  |  **Refs:** 10  |  **Cited by:** 115  |  **OA status:** closed
   - **Authors:**
     - Gen Nakamura (Tokyo University of Science; The University of Tokyo)
     - Günther Uhlmann (University of Washington)
   - **Topics:** Numerical methods in inverse problems, Advanced Mathematical Modeling in Engineering, Composite Material Mechanics
   - **Concepts:** Mathematics, Uniqueness, Isotropy, Elasticity (physics), Mathematical analysis, Boundary (topology)
   - **Abstract:** _No abstract in OpenAlex._
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/math/Exisetence_of_Unique_solution_InvProblem_Nakamura.pdf

---

4) Molinaro 2023 — Neural Inverse Operators for Solving PDE Inverse Problems — arXiv (Cornell University) — DOI:10.48550/arxiv.2301.11167

   **Metadata (OpenAlex):**
   - **Title:** Neural Inverse Operators for Solving PDE Inverse Problems
   - **DOI:** 10.48550/arxiv.2301.11167
   - **OpenAlex ID:** https://openalex.org/W4318350421
   - **Year:** 2023
   - **Venue:** arXiv (Cornell University)
   - **Type:** preprint  |  **Language:** en  |  **Refs:** 0  |  **Cited by:** 10  |  **OA status:** green
   - **Authors:**
     - R. Molinaro
     - Yunan Yang
     - Björn Engquist
     - Siddhartha Mishra
   - **Topics:** Neural Networks and Applications, Image and Signal Denoising Methods, Model Reduction and Neural Networks
   - **Concepts:** Inverse, Inverse problem, Variety (cybernetics), Computer science, Mathematics, Mathematical optimization
   - **Abstract:** A large class of inverse problems for PDEs are only well-defined as mappings from operators to functions. Existing operator learning frameworks map functions to functions and need to be modified to learn inverse maps from data. We propose a novel architecture termed Neural Inverse Operators (NIOs) to solve these PDE inverse problems. Motivated by the underlying mathematical structure, NIO is based on a suitable composition of DeepONets and FNOs to approximate mappings from operators to functions. A variety of experiments are presented to demonstrate that NIOs significantly outperform baselines and solve PDE inverse problems robustly, accurately and are several orders of magnitude faster than existing direct and PDE-constrained optimization methods.
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/math/SidMishra_Neural_Inverse_Operators.pdf

---

5) Krenn 2022 — On scientific understanding with artificial intelligence — Nature Reviews Physics — DOI:10.1038/s42254-022-00518-3

   **Metadata (OpenAlex):**
   - **Title:** On scientific understanding with artificial intelligence
   - **DOI:** 10.1038/s42254-022-00518-3
   - **OpenAlex ID:** https://openalex.org/W4304185479
   - **Year:** 2022
   - **Venue:** Nature Reviews Physics
   - **Type:** review  |  **Language:** en  |  **Refs:** 121  |  **Cited by:** 345  |  **OA status:** bronze
   - **Authors:**
     - Mario Krenn (University of Toronto; Max Planck Institute for the Science of Light; Vector Institute)
     - Robert Pollice (University of Toronto)
     - Si Yue Guo (University of Toronto)
     - Matteo Aldeghi (University of Toronto; Vector Institute)
     - Alba Cervera-Lierta (University of Toronto)
     - Pascal Friederich (Karlsruhe Institute of Technology; University of Toronto)
     - Gabriel dos Passos Gomes (University of Toronto)
     - Florian Häse (Harvard University; University of Toronto; Vector Institute)
     - Adrián Jinich (Cornell University)
     - AkshatKumar Nigam (University of Toronto)
     - Zhenpeng Yao (Shanghai Jiao Tong University; University of Toronto)
     - Alán Aspuru‐Guzik (Canadian Institute for Advanced Research; University of Toronto; Vector Institute)
   - **Topics:** Scientific Computing and Data Management, Explainable Artificial Intelligence (XAI), Cell Image Analysis Techniques
   - **Concepts:** Multidisciplinary approach, Computer science, Function (biology), Perspective (graphical), Field (mathematics), Data science
   - **Abstract:** _No abstract in OpenAlex._
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/philosophical/krenn_2022_scientific_understanding_with_ai.pdf

---

6) Schwartz 2022 — Should artificial intelligence be interpretable to humans? — Nature Reviews Physics — DOI:10.1038/s42254-022-00538-z

   **Metadata (OpenAlex):**
   - **Title:** Should artificial intelligence be interpretable to humans?
   - **DOI:** 10.1038/s42254-022-00538-z
   - **OpenAlex ID:** https://openalex.org/W4307921445
   - **Year:** 2022
   - **Venue:** Nature Reviews Physics
   - **Type:** review  |  **Language:** en  |  **Refs:** 8  |  **Cited by:** 6  |  **OA status:** closed
   - **Authors:**
     - Matthew D. Schwartz (Harvard University)
   - **Topics:** Explainable Artificial Intelligence (XAI), Philosophy and History of Science, Innovation, Sustainability, Human-Machine Systems
   - **Concepts:** Artificial intelligence, Cognitive science, Computer science, Applications of artificial intelligence, Psychology, Data science
   - **Abstract:** _No abstract in OpenAlex._
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/philosophical/schwartz_2022_should_ai_be_interpretable.pdf

---

7) Klowden 2026 — Mathematical methods and human thought in the age of AI — ArXiv.org — DOI:10.48550/arxiv.2603.26524

   **Metadata (OpenAlex):**
   - **Title:** Mathematical methods and human thought in the age of AI
   - **DOI:** —
   - **Cross-check DOI:** 10.48550/arxiv.2603.26524
   - **Cross-check verdict:** BROWSER_VERIFIED
   - **OpenAlex ID:** https://openalex.org/W7144391503
   - **Year:** 2026
   - **Venue:** ArXiv.org
   - **Type:** article  |  **Language:** None  |  **Refs:** 0  |  **Cited by:** 0  |  **OA status:** green
   - **Authors:**
     - Tanya Klowden
     - Terence Tao
   - **Topics:** Knowledge Management and Technology, Computability, Logic, AI Algorithms, Diverse Interdisciplinary Research Innovations
   - **Concepts:** Human intelligence, Existentialism, Cognitive science, Cognition, Artificial intelligence, Quality (philosophy)
   - **Abstract:** Artificial intelligence (AI) is the name popularly given to a broad spectrum of computer tools designed to perform increasingly complex cognitive tasks, including many that used to solely be the province of humans. As these tools become exponentially sophisticated and pervasive, the justifications for their rapid development and integration into society are frequently called into question, particularly as they consume finite resources and pose existential risks to the livelihoods of those skilled individuals they appear to replace. In this paper, we consider the rapidly evolving impact of AI to the traditional questions of philosophy with an emphasis on its application in mathematics and on the broader real-world outcomes of its more general use. We assert that artificial intelligence is a natural evolution of human tools developed throughout history to facilitate the creation, organization, and dissemination of ideas, and argue that it is paramount that the development and application of AI remain fundamentally human-centered. With an eye toward innovating solutions to meet human needs, enhancing the human quality of life and expanding the capacity for human thought and understanding, we propose a pathway to integrating AI into our most challenging and intellectually rigorous fields to the benefit of all humankind.
   - **Source paths:**
     - /home/vivekkarmarkar/Python Files/merge-skills-t11/goodpapers/philosophical/tao_klowden_2026_math_ai.pdf

---

