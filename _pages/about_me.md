---
layout: archive
title: "About Me"
permalink: /about_me/
author_profile: true
---

## 🔍 Research Journey

My journey into understanding complex systems began at Indian Institute of Technology Roorkee, where I completed my Bachelor's in Engineering Physics, graduating in 2022 with the highest CGPA in the department (9.57/10) and receiving the Department Gold Medal and Best Thesis Award in 2023. What started as curiosity about signal processing and EEG-based epilepsy detection in Dr. R.S. Anand's lab evolved into a deeper fascination with neural systems and their computational understanding.

I completed my Master's in Neural Information Processing at the University of Tübingen (March 2025, grade: 1.17, on a scale where 1.0 is the highest), supported by the Deutschlandstipendium scholarship. My thesis, "Mechanistic Understanding of Factual Knowledge in LLMs," under [Prof. Matthias Bethge](https://uni-tuebingen.de/fakultaeten/mathematisch-naturwissenschaftliche-fakultaet/fachbereiche/physik/institute/institut-fuer-theoretische-physik/arbeitsgruppen/ag-bethge/) and [Dr. Çağatay Yıldız](https://cagatayyildiz.github.io/) at the [Bethge Lab](https://bethgelab.org/), developed a deterministic pipeline for contamination-free LLM evaluation tested on large-scale datasets (arXiv: 1.56M documents, M2D2: 8.5B tokens). This work has been [released as a preprint](https://arxiv.org/abs/2506.07658), with an extended version including deeper mechanistic analysis of knowledge representation during domain adaptation currently under review at TMLR.

During my studies, I explored diverse aspects of AI interpretability through research rotations and collaborations. My essay rotation on "Large Language Models and Psychotherapy: Bridging the Gap with Mechanistic Interpretability" under Prof. Thomas Wolfers earned the Best Presentation Award from the Graduate Training Centre of Neuroscience. A lab rotation at the [Dayan lab](https://www.kyb.tuebingen.mpg.de/computational-neuroscience) (MPI for Biological Cybernetics) under [Dr. Sara Ershadmanesh](https://www.kyb.tuebingen.mpg.de/person/106573/2549) on metacognitive abilities in reversal learning deepened my understanding of how both biological and artificial systems adapt to changing environments.

Throughout my Master's, I contributed to collaborative research at the [Mental Health Mapping Lab](https://mhm-lab.github.io/) under [Prof. Thomas Wolfers](https://thomaswolfers.com/) and with [Dr. Çağatay Yıldız](https://cagatayyildiz.github.io/). I co-first authored work on [postoperative delirium prediction](https://aging.jmir.org/2025/1/e67958/) (published in JMIR Aging), emphasizing model interpretability through SHAP values to ensure clinical relevance. I also contributed to projects on [continual pretraining in LLMs](https://arxiv.org/abs/2402.17400) (published in TMLR, 85+ citations) and [cerebellar normative features for predicting mental illness](https://www.bpsgos.org/article/S2667-1743(25)00095-3/fulltext) (published in Biological Psychiatry: Global Open Science). I am second author on "Charting normative brain dynamics across the human lifespan" ([preprint](https://doi.org/10.64898/2026.03.06.710057)), accepted at *Nature Neuroscience* in December 2026, and a co-author on "[Lamellar Normative Modelling of the Hippocampus Across the Human Lifespan](https://doi.org/10.64898/2026.05.02.722431)" (bioRxiv, 2026). These experiences highlighted the crucial role of interpretability in building trustworthy AI systems for high-stakes applications.

## 🧪 What Drives My Research

In November 2026 I started my PhD at Friedrich Schiller University Jena, supervised by [Prof. Thomas Wolfers](https://thomaswolfers.com/) and [Dr. Çağatay Yıldız](https://cagatayyildiz.github.io/). The topic is "Interpretability and Evaluation of Large Language Models: Towards Reliable AI in Complex Domains." It continues my work as a Research Associate at the University of Tübingen (April 2025 to October 2026) and a question that has fascinated me since my Master's thesis: **How do language models internally organize and access knowledge?**

My work bridges two complementary perspectives on this question. On one side, I'm developing methods to systematically measure and evaluate what models know—moving beyond surface-level metrics to understand genuine domain expertise. On the other, I'm investigating the internal mechanisms that make this knowledge accessible, exploring whether we can directly steer model behavior by manipulating their internal representations rather than through traditional fine-tuning.

What excites me most is discovering that knowledge in these models isn't randomly distributed—it emerges in structured, interpretable patterns across layers. By understanding these patterns, we can build models that are not just powerful, but controllable and trustworthy. This work spans from theoretical investigations of how knowledge evolves during training to practical applications in safety-critical domains like healthcare.

Two manuscripts I am currently revising show both directions. The first finds that the best internal component for activation steering depends on what is being steered: MLP output gives a 45% mean rank improvement on factual axes, while attention output gives the largest average gain for toxicity. The second identifies MCQ completion, a failure mode of cloze-style evaluation in which prompt phrasing alone makes a model invent a multiple-choice list instead of answering, most often on medical questions and in newer models.

I also work with [Fırat Öncel](https://mila.quebec/en/directory/firat-oncel) (Concordia University and Mila) on multilingual knowledge updating: whether a fact that a model learns from news in one language carries over to others, and what the update costs in general ability.

Parallel to this, I develop [NormGAMLSS](https://normgamlss.github.io/), an open-source Python package for normative modeling, which I presented as a talk and poster at [OHBM 2026](https://www.humanbrainmapping.org/OHBM2026/) in Bordeaux. The accompanying paper, "[Conditional brain charts trace prognostic cortical deviation in mild cognitive impairment to medial temporal atrophy](https://arxiv.org/abs/2610.21660)," was submitted to *Nature Aging* in December 2026. In people with mild cognitive impairment, it finds that cortical thinning and medial temporal atrophy carry largely the same information about who progresses to Alzheimer's dementia. I am also collaborating with Jijia Xing on extending our evaluation framework to medical domains, where reliability is paramount.

**Research Philosophy**: Following Richard Feynman's principle "What I cannot create, I do not understand," my work aims to reverse-engineer the internal mechanisms of language models. By understanding how these systems process and represent knowledge, we can build more reliable, controllable, and interpretable AI systems that truly serve human needs.

## 👨‍🏫 Teaching & Mentoring

I believe in giving back to the academic community through teaching and mentorship. This winter semester (2026/27), I am one of four speakers in the course "[Parsing Individual Differences in Brain Disorders](https://mhm-lab.github.io/parsing-individual-differences/)" at Friedrich Schiller University Jena, where I teach the four sessions on normative modeling. In November 2026, I also taught a full-day hands-on seminar on the topic. In February 2026, I co-led a two-day hands-on workshop for the same course, presenting the package that became NormGAMLSS and teaching psychology students data simulation, model fitting, visualization, transfer functions, and real-world neuroimaging data analysis ([tutorial notebook](https://nbviewer.org/github/nsharma3150/nsharma3150.github.io/blob/master/files/Normative_Modeling_Tutorial_8th_Feb_2026_Jena.ipynb)).

Previously, I served as a Teaching Assistant for the Neuromatch Academy's Deep Learning Course (2024), where I guided international students through complex concepts in an intensive three-week program. My teaching experience also includes mentoring first-year students at IIT Roorkee and leading programming tutorials in the Academic Reinforcement Program.

**Current Collaborations**: With [Fırat Öncel](https://mila.quebec/en/directory/firat-oncel), PhD student at Concordia University and Mila, I work on multilingual knowledge updating in language models. Since August 2025, I have also collaborated with PhD student Jijia Xing on extending the benchmarking framework to medical and mental health domains, focusing on safety-critical evaluation and data contamination effects across newer model architectures. Previously, I provided day-to-day mentoring to a master's student working on ML applications in nerve disease diagnostics (October 2024 - January 2025).

I am always happy to discuss Bachelor's and Master's theses, rotations, or internships in mechanistic interpretability. Formal supervision for such projects sits with Prof. Wolfers and Dr. Yıldız; my role is working alongside students on the research itself.

## 🌱 Beyond Research

When I'm not delving into neural networks, you'll find me on the beach volleyball court or training for long-distance runs—I've participated in 100km marathons at university! I am also passionate about community service, having led initiatives like 'Daan Petika' during my time as an Executive at NSS IIT Roorkee, organizing blood donation camps and environmental cleanup drives. I believe in maintaining a balanced life that combines intellectual pursuits with physical activity and giving back to the community.

## 🤝 Let's Connect

I am passionate about advancing the field of interpretable AI and am always excited to discuss research, potential collaborations, or the fascinating world of mechanistic interpretability. Whether you're interested in knowledge representation in LLMs, activation engineering, circuit discovery, or the intersection of AI and neuroscience, I would be delighted to connect.

If my work interests you—whether for collaboration, student projects, or simply to discuss ideas—feel free to reach out at [nitinsharma3150@gmail.com](mailto:nitinsharma3150@gmail.com). I'm also always up for a chat about volleyball and bouldering!

Let's explore how we might work together to push the boundaries of what we understand about these remarkable AI systems!
