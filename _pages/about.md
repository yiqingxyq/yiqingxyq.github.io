---
layout: about
title: about
permalink: /
description: >
    <a href="https://lti.cmu.edu/people/students/xie-yiqing.html">Language Technologies Institute, CMU</a>. <a href="mailto:yiqingxi@andrew.cmu.edu?subject=Hi">yiqingxi@andrew.cmu.edu</a>
profile:
  align: right
  image: website_photo.jpg
  address: >
    <p>Rm 6413, Gates and Hillman Centers, CMU</p>
    <p>4902 Forbes Ave</p>
    <p>Pittsburgh, PA 15213, USA</p>

news: true  # includes a list of news items
sections: true
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true  # includes social icons at the bottom of the page
---

I am a final year Ph.D. student at the Language Technologies Institute of Carnegie Mellon University and I am advised by [Carolyn Rosé](https://cp3a.github.io/) and [Daniel Fried](https://dpfried.github.io){:target="\_blank"} on **agentic post-training and coding agents**.
Previously, I obtained my Master degree in the data mining group at the University of Illinois Urbana-Champaign supervised by [Jiawei Han](http://hanj.cs.illinois.edu){:target="\_blank"} and obtained my Bachelor degree in Hong Kong University of Science and Technology, where I received the Academic Achievement Medal.

My research mainly focuses on agentic post-training, coding agents, and factuality and reliability:
* **Agentic Post-Training.** I construct scalable and effective agent training environments, design lightweight training tasks that generalize to multiple coding agent benchmarks, and tackle reward-hacking for rubric-based RL.<br>
[Hybrid-Gym](https://arxiv.org/abs/2602.16819) (ICML'26) · [RepoST](https://repost-code-gen.github.io/) (COLM'25) · [FORK](https://arxiv.org/abs/2610.33512) (preprint) · [USI](https://arxiv.org/abs/2603.11245) (COLM'26) · [Ditto](https://arxiv.org/abs/2605.20506) (preprint)

* **Coding Agents.** I develop multi-agent inference settings that are effective, flexible, and cost-efficient, design automatic analysis methods that efficiently discover the influential factors of coding agent training demonstrations, and build evaluation benchmarks for realistic workplace tasks.<br>
[Steer](https://arxiv.org/abs/2606.21811) (EMNLP'26 Oral) · [CATRadar](https://catradar-coding-agent.github.io/static/pdfs/CATRadar.pdf) (preprint) · [RouteMatrix](https://agenticse-aaai.github.io) (AgenticSE @AAAI'27) · [Hybrid-Gym](https://arxiv.org/abs/2602.16819) (ICML'26) · [MetaLint](https://arxiv.org/abs/2507.11687) (COLM'26) · [RepoST](https://repost-code-gen.github.io/) (COLM'25) · [TAC](https://arxiv.org/abs/2412.14161) (Neurips'25) · [SW-Collab](https://arxiv.org/abs/2505.20182) (EMNLP'25) · [SACL](https://arxiv.org/abs/2506.20081) (EMNLP Findings'25) · [CodeRAG-Bench](https://arxiv.org/abs/2406.14497) (NAACL Findings'25) · [CMTrans](https://aclanthology.org/2023.findings-emnlp.917/) (EMNLP Findings'23)

* **Factuality and Reliability.** I train critique-based evaluators that substantially improve factuality training, design evaluation frameworks for reliable and trustworthy clinical text generation, and continuous pretrain LLMs for better generalizability.<br>
[FenCE](https://arxiv.org/abs/2410.18359) (ACL'25) · [DocLens](https://arxiv.org/abs/2311.09581) (ACL'24) · [AnchorDR](https://arxiv.org/abs/2305.05834) (SIGIR'23) · [METRO-T0](https://arxiv.org/abs/2305.12567) (ACL'23)


<p style="color: var(--job-market-color); font-weight: bold;">👩‍💻 I am on the industry job market in 2027! Please check out my <a href="{{ '/assets/pdf/Yiqing_Xie_CV.pdf' | relative_url }}" style="color: inherit; text-decoration: underline;">CV</a>.</p>

<!-- <br> -->

<!-- **Scalable Synthetic Training Data**
 * Scalable training environment construction [[Hybrid-Gym, ICML'26]](https://arxiv.org/abs/2602.16819) [[RepoST, COLM'25]](https://repost-code-gen.github.io/) 
 * Model-generated Training Signals [[FenCE, ACL'25]](https://arxiv.org/abs/2410.18359)
 * Pretraining & continuous pretraining [[Anchor-DR, SIGIR'23]](https://arxiv.org/abs/2305.05834) [[METRO-T0, ACL'23]](https://arxiv.org/abs/2305.12567)
 * Data augmentation [[FenCE, ACL'25]](https://arxiv.org/abs/2410.18359) [[CMTrans, EMNLP'23]](https://arxiv.org/abs/2311.00317) [[Anchor-DR, SIGIR'23]](https://arxiv.org/abs/2305.05834) [[Eider, ACL'22]](https://arxiv.org/abs/2106.08657)
 * Guidance under heuristic metrics or prior knowledge [[KoMen, WWW'22]](https://www.cs.emory.edu/~jyang71/files/komen.pdf) [[RL-MMR, EMNLP'20]](https://arxiv.org/abs/2010.00117) [[AlaGCN, IJCAI'20]](https://www.cs.emory.edu/~jyang71/files/alagnn.pdf)

**Training Models for Task Generalization**
 * Training coding agents for task generalization [[Hybrid-Gym, ICML'26]](https://arxiv.org/abs/2602.16819)
 * Training NLP and graph-based methods for task generalization and easy-to-hard generalization [[MetaLint, COLM'26]](https://arxiv.org/abs/2507.11687) [[Anchor-DR, SIGIR'23]](https://arxiv.org/abs/2305.05834) [[METRO-T0, ACL'23]](https://arxiv.org/abs/2305.12567) [[KoMen, WWW'22]](https://www.cs.emory.edu/~jyang71/files/komen.pdf)

**Auxiliary Model Training and Benchmark Construction**
  * Evaluation Benchmarks and Frameworks [[USI, COLM'26]](https://arxiv.org/abs/2603.11245) [[RepoST, COLM'25]](https://repost-code-gen.github.io/) [[TheAgentCompany, Neurips'25]](https://arxiv.org/abs/2412.14161) [[CodeRAG-Bench, NAACL'25]](https://arxiv.org/abs/2406.14497) [[DocLens, ACL'24]](https://arxiv.org/abs/2311.09581)
  * Auxiliary models in training and inference [[Steer, EMNLP'26]](https://arxiv.org/abs/2606.21811) [[Strong-Weak-Colab, EMNLP'25]](https://arxiv.org/abs/2505.20182) [[SACL, EMNLP'25]](https://arxiv.org/abs/2506.20081) [[FenCE, ACL'25]](https://arxiv.org/abs/2410.18359)
 -->
