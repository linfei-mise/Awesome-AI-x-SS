<!--
   ================================
   README for "Awesome AI x SS"
   ================================
-->

<h1 align="center">
  Awesome AI x Social Sciences
</h1>

<p align="center">
  <a href="https://awesome.re" target="_blank">
    <img src="https://awesome.re/badge.svg" alt="Awesome Badge"/>
  </a>
  <img src="https://img.shields.io/badge/Scope-AI%20x%20SS-6B5B95?style=flat-square" alt="Scope Badge"/>
  <img src="https://img.shields.io/badge/Curation-Active-2E8B57?style=flat-square" alt="Curation Badge"/>
  <img src="https://img.shields.io/badge/License-MIT-1F6FEB?style=flat-square" alt="License Badge"/>
</p>

<p align="center">
  <strong>A curated survey repository for the bidirectional co-evolution of Artificial Intelligence and Social Sciences.</strong>
</p>

<p align="center">
  <a href="#overview"><strong>Overview</strong></a> |
  <a href="#table-of-contents"><strong>Navigate</strong></a> |
  <a href="#citation"><strong>Citation</strong></a> |
  <a href="#license"><strong>License</strong></a>
</p>

<hr/>

<p align="center">
  <img src="ai_x_ss_framework.png" alt="A Bidirectional Co-evolution Framework of AI and Social Sciences" width="95%"/>
</p>
<p align="center"><em>A Bidirectional Co-evolution Framework of AI and Social Sciences.</em></p>

<hr/>

<a id="overview"></a>
## 🏡 Overview
This repository accompanies the survey paper **AI and Social Sciences: New AI, New Studies, and New Social Sciences**.

**Repository maintainers:** [Qinghua Ni](mailto:qinghua.ni@ieee.org), [Fei Lin](mailto:feilin@ieee.org), and [Tengchao Zhang](mailto:zhangtengchao@ieee.org).

This repository is designed as a structured, citation-oriented companion resource rather than a plain paper appendix. It organizes literature, tools, benchmarks, and representative domain studies under a unified `AI x SS` perspective.

If you find it useful, please star ⭐ this repo and [cite](#citation) the paper.

<a id="repository-scope"></a>
## 🧭 Repository Scope
This repository primarily curates the tables and resources referenced in the survey. The coverage includes:

- **Concepts and Scope** of Social Sciences, AI, and Parallel Intelligence
- **Data Representation** in AI x SS
- **Analysis and Modeling** approaches
- **Simulation and Experiments** platforms and studies
- **Decision and Optimization** methods
- **Representative Domains** including Finance, Communication, Management, Art, and Education

<a id="updates"></a>
## 🔥 Updates
- **[2026-04]** This repository is actively curated as a structured resource for the intersection of **Artificial Intelligence (AI)** and **Social Sciences (SS)**.

> If you have any questions or suggestions, please feel free to open an [issue](https://github.com/linfei-mise/Awesome-AI-x-SS/issues) or contact us via [email](mailto:feilin@ieee.org).

<a id="table-of-contents"></a>
## 🗂️ Table of Contents

- [Overview](#overview)
- [Repository Scope](#repository-scope)
- [Updates](#updates)
- [Concepts and Scope of Social Sciences](#concepts-and-scope-of-social-sciences)
- [The Concept and Scope of AI](#the-concept-and-scope-of-ai)
- [Parallel Intelligence and Related Theoretical Extensions](#parallel-intelligence-and-related-theoretical-extensions)
- [Data Representation](#data-representation)
  - [Measurement Foundations](#measurement-foundations)
  - [Synthetic and Hybrid Data](#synthetic-and-hybrid-data)
  - [Trustworthy Representation](#trustworthy-representation)
- [Analysis and Modeling](#analysis-and-modeling)
- [Simulation and Experiments](#simulation-and-experiments)
- [Decision and Optimization](#decision-and-optimization)
- [Representative Domains under AI x SS](#representative-domains-under-ai-x-ss)
  - [Finance](#finance)
  - [Communication](#communication)
  - [Management](#management)
  - [Art](#art)
  - [Education](#education)
- [Star History](#star-history)
- [Citation](#citation)
- [License](#license)
- [Contact](#contact)

---

## Concepts and Scope of Social Sciences

<table>
  <thead>
    <tr>
      <th align="center">Stage</th>
      <th align="left">Orientation / Methodological Shift</th>
      <th align="left">Key Point in the Subsection</th>
      <th align="left">Representative Reference</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="4" align="center" valign="middle"><strong>Traditional SS</strong></td>
      <td>Field formation and core problem orientation</td>
      <td>Modern social transformation gradually gave SS relatively stable research objects and a basic problem orientation.</td>
      <td><a href="https://doi.org/10.1017/9781316795514.005">Selcer (2017)</a></td>
    </tr>
    <tr>
      <td>Social facts tradition</td>
      <td>Social facts should be treated as observable things that can be systematically analyzed.</td>
      <td><a href="https://doi.org/10.1007/978-1-349-16939-9">Durkheim (1895/1982)</a></td>
    </tr>
    <tr>
      <td>Interpretive sociology</td>
      <td>Social inquiry must also attend to the meanings actors attach to their actions.</td>
      <td><a href="https://doi.org/10.1525/9780520350090">Weber (1922/1978)</a></td>
    </tr>
    <tr>
      <td>Core social research methods</td>
      <td>Surveys, interviews, ethnography, archival research, and statistical analysis formed a mature methodological repertoire.</td>
      <td><a href="https://doi.org/10.4135/9781446212165">Alasuutari et al. (eds., 2008)</a></td>
    </tr>
    <tr>
      <td rowspan="5" align="center" valign="middle"><strong>Computational SS</strong></td>
      <td>Digital trace data</td>
      <td>Platforms, social media, and digital systems make large-scale behavioral traces available for near-real-time observation.</td>
      <td><a href="https://doi.org/10.1146/annurev-soc-071913-043145">Golder and Macy (2014)</a></td>
    </tr>
    <tr>
      <td>Field-defining program</td>
      <td>Computational social science became a recognizable research direction rather than an ad hoc use of digital data.</td>
      <td><a href="https://doi.org/10.1126/science.1167742">Lazer et al. (2009)</a></td>
    </tr>
    <tr>
      <td>Data access, privacy, and theory linkage</td>
      <td>Expanded scale also brought unequal data access, platform closure, privacy constraints, and theory-method integration challenges.</td>
      <td><a href="https://doi.org/10.1126/science.aaz8170">Lazer et al. (2020)</a></td>
    </tr>
    <tr>
      <td>Sociology-computation integration</td>
      <td>Computational methods must still be connected to sociological explanation rather than reduced to data mining.</td>
      <td><a href="https://doi.org/10.1146/annurev-soc-121919-054621">Edelmann et al. (2020)</a></td>
    </tr>
    <tr>
      <td>New research object</td>
      <td>Intelligent machines can themselves become behavioral actors and thus objects of social-scientific inquiry.</td>
      <td><a href="https://doi.org/10.1038/s41586-019-1138-y">Rahwan et al. (2019)</a></td>
    </tr>
    <tr>
      <td rowspan="7" align="center" valign="middle"><strong>AI-Enabled SS</strong></td>
      <td>LLM-assisted annotation and content analysis</td>
      <td>Large models can directly participate in text annotation and content analysis with high efficiency and consistency.</td>
      <td><a href="https://doi.org/10.1073/pnas.2305016120">Gilardi et al. (2023)</a></td>
    </tr>
    <tr>
      <td>LLMs in computational SS workflows</td>
      <td>Large language models may substantially reshape coding, analysis, and workflow design in computational social science.</td>
      <td><a href="https://doi.org/10.1162/coli_a_00502">Ziems et al. (2024)</a></td>
    </tr>
    <tr>
      <td>Simulated subjects and experimental rehearsal</td>
      <td>LLMs can simulate multiple humans and help replicate selected human-subject studies.</td>
      <td><a href="https://proceedings.mlr.press/v202/aher23a.html">Aher et al. (2023)</a></td>
    </tr>
    <tr>
      <td>Synthetic respondents for survey research</td>
      <td>Model-generated substitutes can support survey rehearsal, but they also foreground validity risks.</td>
      <td><a href="https://doi.org/10.1017/pan.2024.3">Bisbee et al. (2024)</a></td>
    </tr>
    <tr>
      <td>LLM-driven social simulation and ABM</td>
      <td>Agent-based modeling and simulation are increasingly being rebuilt around large-model capabilities.</td>
      <td><a href="https://doi.org/10.1057/s41599-024-03611-3">Gao et al. (2024)</a></td>
    </tr>
    <tr>
      <td>Evaluation and methodological rigor</td>
      <td>Stronger model capabilities increase the need for explicit evaluation criteria and careful research design.</td>
      <td><a href="https://doi.org/10.1177/25152459251318413">Abdurahman et al. (2025)</a></td>
    </tr>
    <tr>
      <td>Bidirectional AI x SS framing</td>
      <td>AI for social science and social science of AI should be understood together rather than as isolated directions.</td>
      <td><a href="https://doi.org/10.1016/j.ipm.2024.103665">Xu et al. (2024)</a></td>
    </tr>
  </tbody>
</table>

---


## The Concept and Scope of AI

The table below follows the taxonomy in the paper subsection and separates **historical stage** from **specific technical line**, so symbolic AI, statistical ML, RL, deep learning, foundation models, and agentic AI are not conflated into one label.

| **Stage** | **Paradigm / Technical Line** | **Representative Model / Work** | **Year** | **Link** |
|:---:|:---|:---|:---:|:---:|
| Traditional AI | Foundational agenda | Dartmouth Proposal | 1956 | [Link](https://doi.org/10.1609/aimag.v27i4.1904) |
| Traditional AI | Early neural networks | Perceptron | 1958 | [Link](https://doi.org/10.1037/h0042519) |
| Traditional AI | Symbolic AI / expert systems | DENDRAL | 1969 | [Link](https://doi.org/10.1016/B978-0-934613-01-0.50023-9) |
| Traditional AI | Symbolic AI / expert systems | MYCIN | 1975 | [Link](https://doi.org/10.1016/0010-4809(75)90018-0) |
| Traditional AI | CNN precursor | Neocognitron | 1980 | [Link](https://doi.org/10.1007/BF00344251) |
| Traditional AI | Deep learning foundations | Backpropagation | 1986 | [Link](https://doi.org/10.1038/323533a0) |
| Traditional AI | Recurrent neural networks | RNN | 1990 | [Link](https://doi.org/10.1016/0364-0213(90)90002-E) |
| Traditional AI | Reinforcement learning | Q-Learning | 1992 | [Link](https://doi.org/10.1007/BF00992698) |
| Traditional AI | Canonical field synthesis | AI: A Modern Approach | 1995 | [Link](https://aima.cs.berkeley.edu/) |
| Traditional AI | Statistical machine learning | SVM | 1995 | [Link](https://doi.org/10.1007/BF00994018) |
| Traditional AI | Recurrent neural networks | LSTM | 1997 | [Link](https://doi.org/10.1162/neco.1997.9.8.1735) |
| Traditional AI | CNN breakthrough | AlexNet | 2012 | [Link](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) |
| Traditional AI | Deep reinforcement learning | DQN (Atari) | 2013 | [Link](https://arxiv.org/abs/1312.5602) |
| Traditional AI | Very deep CNNs | ResNet | 2016 | [Link](https://doi.org/10.1109/CVPR.2016.90) |
| Traditional AI | Transformer architecture | Transformer | 2017 | [Link](https://papers.nips.cc/paper/2017/hash/3f5ee243547dee91fbd053c1c4a845aa-Abstract.html) |
| Traditional AI | Vision transformers | Vision Transformer (ViT) | 2020 | [Link](https://arxiv.org/abs/2010.11929) |
| Generative AI | Latent-variable generative models | VAE | 2013 | [Link](https://arxiv.org/abs/1312.6114) |
| Generative AI | Adversarial generative models | GAN | 2014 | [Link](https://papers.nips.cc/paper/2014/hash/5ca3e9b122f61f8f06494c97b1afccf3-Abstract.html) |
| Generative AI | Diffusion models | Diffusion Models | 2015 | [Link](https://arxiv.org/abs/1503.03585) |
| Generative AI | Denoising diffusion models | DDPM | 2020 | [Link](https://papers.nips.cc/paper/2020/hash/4c5bcfec8584af0d967f1ab10179ca4b-Abstract.html) |
| Generative AI | Large language models | GPT-3 | 2020 | [Link](https://papers.nips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html) |
| Generative AI | Vision-language pretraining | CLIP | 2021 | [Link](https://arxiv.org/abs/2103.00020) |
| Generative AI | Vision foundation models | DINO | 2021 | [Link](https://arxiv.org/abs/2104.14294) |
| Generative AI | Large multimodal models | Gemini | 2023 | [Link](https://arxiv.org/abs/2312.11805) |
| Generative AI | Open-weight LLMs | LLaMA | 2023 | [Link](https://arxiv.org/abs/2302.13971) |
| Generative AI | Open-weight LLMs | Qwen | 2023 | [Link](https://arxiv.org/abs/2309.16609) |
| Generative AI | Vision foundation models | SAM | 2023 | [Link](https://arxiv.org/abs/2304.02643) |
| Generative AI | Vision-language models | LLaVA | 2023 | [Link](https://arxiv.org/abs/2304.08485) |
| Generative AI | Diffusion transformers | DiT | 2023 | [Link](https://arxiv.org/abs/2212.09748) |
| Generative AI | Large multimodal models | GPT-4o | 2024 | [Link](https://openai.com/index/gpt-4o-system-card/) |
| Generative AI | Open-source LLMs | DeepSeek series | 2024 | [Link](https://arxiv.org/abs/2401.02954) |
| Generative AI | Vision-language models | InternVL | 2024 | [Link](https://arxiv.org/abs/2312.14238) |
| Generative AI | Reasoning models | OpenAI o1 | 2024 | [Link](https://www.openai.com/index/openai-o1-system-card/) |
| Generative AI | Video generation | Sora | 2024 | [Link](https://openai.com/index/sora/) |
| Generative AI | Reasoning models | DeepSeek-R1 | 2025 | [Link](https://arxiv.org/abs/2501.12948) |
| AI Agent | Early software agents | Software Agents (early) | 1996 | [Link](https://doi.org/10.1007/BF00142924) |
| AI Agent | Reinforcement-learning agents | RL Agents | 1996 | [Link](https://doi.org/10.1613/jair.301) |
| AI Agent | LLM-based agents | LLM-based Agents Survey | 2024 | [Link](https://arxiv.org/abs/2308.11432) |
| Agentic AI | Agentic systems paradigm | Agentic AI Survey | 2025 | [Link](https://doi.org/10.1007/s10462-025-11155-2) |

---

## Parallel Intelligence and Related Theoretical Extensions

The table below follows the subsection in the paper and focuses on the concepts actually used to build the AI x SS framework, rather than the broader set of PI-related application examples.

| **Component in the Subsection** | **Theoretical Focus** | **Role in the AI x SS Framework** | **Representative Reference** |
|:---|:---|:---|:---|
| PI foundation | Parallel intelligence as an approach to complex systems | Replaces one-time modeling with continual learning, experimentation, and optimization through virtual-real parallelism. | [Wang et al. (2016)](https://doi.org/10.1109/JAS.2016.7510067) |
| PI historical review | Three decades of PI, ACP, and CPSS development | Provides the broader historical framing for PI and its later theoretical extensions. | [Wang et al. (2024)](https://doi.org/10.1007/s10462-024-10884-2) |
| ACP method | Artificial systems, computational experiments, and parallel execution | Serves as the methodological backbone connecting modeling, experimentation, and continuous feedback between virtual and real systems. | [Wang et al. (2016)](https://doi.org/10.1016/j.trit.2016.11.002) |
| CPSS | Cyber-Physical-Social Systems | Defines the research object as a coupled technical-physical-social composite system rather than an isolated technical system. | [Wang (2010)](https://doi.org/10.1109/MIS.2010.104) |
| Circular causality / MetaControl | Recursive loops of modeling, experimentation, execution, feedback, and revision | Clarifies the dynamic operating logic of CPSS and the recursive virtual-real interaction emphasized by PI. | [Wang (2022)](https://doi.org/10.1109/JAS.2022.105962) |
| Three-class Human System and three modes | Biological humans, robots, and digital humans; autonomous, parallel, and expert/emergency modes | Extends PI from methodology into system organization, participation structure, and control logic. | [Wang et al. (2024)](https://doi.org/10.1007/s10462-024-10884-2) |
| 6S objective | Safety, security, sustainability, sensitivity, service, and smartness | Provides the system-level evaluative orientation beyond efficiency or task performance alone. | [Wang et al. (2023)](https://doi.org/10.1109/JAS.2023.123321) |

---

## Data Representation

Representative directions of Data Representation in AI x SS.

### Measurement Foundations

| **Direction** | **SS Anchor** | **AI Mechanism** | **Reference Lens** |
|:---|:---|:---|:---|
| Concept validity | [Adcock & Collier (2001)](https://doi.org/10.1017/S0003055401003100) | [King (2011)](https://doi.org/10.1093/pan/mpr030) | [Snorkel (2017)](https://papers.nips.cc/paper/2017/hash/4c56ff4ce4aaf9573aa5dff913df997a-Abstract.html) |
| Text as data | -- | [LDA (2003)](https://www.jmlr.org/papers/v3/blei03a.html) | [Karim et al. (2025)](https://doi.org/10.3390/fi17080353) |
| Relational structure | [Borgatti et al. (2009)](https://doi.org/10.1126/science.1165821) | [GraphSAGE (2017)](https://papers.nips.cc/paper/2017/hash/5dd9db5e033da9c6fb5ba83c7a7ebea9-Abstract.html), [GLCN (2019)](https://doi.org/10.1109/CVPR.2019.00544) | [TEA-GLM (2024)](https://arxiv.org/abs/2408.14512) |
| Reproducibility & auditability | [King (2011)](https://doi.org/10.1093/pan/mpr030) | [Snorkel (2017)](https://papers.nips.cc/paper/2017/hash/4c56ff4ce4aaf9573aa5dff913df997a-Abstract.html) | -- |

### Synthetic and Hybrid Data

| **Direction** | **SS Anchor** | **AI Mechanism** | **Reference Lens** |
|:---|:---|:---|:---|
| Synthetic text | [Halterman (2025)](https://doi.org/10.1017/pan.2024.31) | [SentiGAN (2018)](https://arxiv.org/abs/1712.02173), [CTGGAN (2024)](https://doi.org/10.3390/app14010286) | [Veselovsky et al. (2023)](https://arxiv.org/abs/2308.09381) |
| Tabular & EHR data | [Reiter (2005)](https://doi.org/10.1111/j.1467-985X.2005.00353.x) | [TabDDPM (2023)](https://arxiv.org/abs/2209.15421), [ScoEHR (2023)](https://proceedings.mlr.press/v219/naseer23a.html) | [Dankar et al. (2022)](https://doi.org/10.1109/ACCESS.2022.3144765) |
| Agent-based simulation | [AgentSociety (2025)](https://arxiv.org/abs/2502.08691) | [GenSim (2025)](https://arxiv.org/abs/2410.04360) | [Rossi et al. (2024)](https://doi.org/10.6092/issn.1971-8853/19576) |
| Interaction-derived data | [Synatra (2024)](https://arxiv.org/abs/2409.15637) | [Learn-by-Interact (2025)](https://arxiv.org/abs/2501.10893) | [Das et al. (2024)](https://arxiv.org/abs/2401.14698) |

### Trustworthy Representation

| **Direction** | **SS Anchor** | **AI Mechanism** | **Reference Lens** |
|:---|:---|:---|:---|
| Faithfulness | [Rossi et al. (2024)](https://doi.org/10.6092/issn.1971-8853/19576) | [Veselovsky et al. (2023)](https://arxiv.org/abs/2308.09381) | [Das et al. (2024)](https://arxiv.org/abs/2401.14698) |
| Utility & adequacy | [Reiter (2005)](https://doi.org/10.1111/j.1467-985X.2005.00353.x) | [Dankar et al. (2022)](https://doi.org/10.1109/ACCESS.2022.3144765) | [Rottger et al. (2025)](https://doi.org/10.1609/aaai.v39i26.34975) |
| Coverage, bias & audit | [Tourangeau & Yan (2007)](https://doi.org/10.1037/0033-2909.133.5.859) | [Rottger et al. (2025)](https://doi.org/10.1609/aaai.v39i26.34975) | [King (2011)](https://doi.org/10.1093/pan/mpr030) |

---

## Analysis and Modeling

Representative studies in Analysis and Modeling under AI x SS.

| **Name** | **Year** | **Track** | **Stage** | **Focus** | **Method** | **Role** |
|:---|:---:|:---:|:---:|:---|:---|:---|
| [SNA](https://search.worldcat.org/title/56137876) | 2004 | Classical | Analysis | Network structure | Graph analysis | Structural baseline |
| [SEM](https://lexjansen.com/wuss/2006/tutorials/TUT-Suhr.pdf) | 2006 | Classical | Modeling | Latent relations | Equation modeling | Causal-stat baseline |
| [MAS](https://doi.org/10.7551/mitpress/4587.001.0001) / [ABM](https://www.routledge.com/Multi-Agent-Systems-Simulation-and-Applications/Uhrmacher-Weyns/p/book/9781420070231) | 1999/2009 | Classical | Modeling | Multi-agent systems | Rule-based agents | ABM baseline |
| [SABM](https://arxiv.org/abs/2311.06330) | 2023 | AI4SS | Modeling | ABM upgrade | LLM+ABM | Generative agents |
| [ChatLogo](https://arxiv.org/abs/2308.08102) | 2023 | AI4SS | Interface | ABM workflow | NL-programming | Lower barrier |
| [AutoGen](https://arxiv.org/abs/2308.08155) | 2024 | AI4SS | Architecture | Multi-agent apps | Agent conversations | Infra framework |
| [Social Simulator Review I](https://arxiv.org/abs/2510.18271) / [II](https://arxiv.org/abs/2601.14296) | 2025/2026 | AI4SS | Survey | Social simulator | ABM+Comp. experiments | Causal-method review |
| [CompExp+LLM](https://arxiv.org/abs/2402.00262) | 2024 | AI4SS | Survey | Comp. experiments | LLM agents | Paradigm bridge |
| [Generative Agent Sims](https://arxiv.org/abs/2411.10109) | 2024 | AI4SS | Simulation | Social behavior | Generative agents | Scalable simulation |
| [LLM Sim Position](https://arxiv.org/abs/2504.02234) | 2025 | AI4SS | Methodology | Social simulation | Prompt/finetune | Research method |
| [ABM Cycle Review](https://arxiv.org/abs/2507.05723) | 2025 | AI4SS | Lifecycle | Modeling cycle | LLM-in-cycle | Workflow redesign |
| [Hybrid ABM+LLM](https://arxiv.org/abs/2507.19364) | 2025 | AI4SS | Architecture | ABM integration | LLM+ABM platforms | Transparent hybridization |
| [Shachi](https://arxiv.org/abs/2509.21862) | 2025 | AI4SS | Architecture | Cognitive design | Config+Mem+Tools | Principled MAS |
| [Public-Crisis Sim](https://arxiv.org/abs/2311.06957) | 2023 | AI4SS | Simulation | Public admin | Generative agents | Social crisis lab |
| [SocioVerse](https://arxiv.org/abs/2504.10157) | 2025 | AI4SS | Simulation | Macro dynamics | World model | Population-scale sim |
| [Social-LLM](https://doi.org/10.3390/sci7040138) | 2025 | AI4SS | Analysis | User modeling | LLM+network | Scalable modeling |
| [Social Identity Bias](https://doi.org/10.1038/s43588-024-00741-1) | 2025 | AI4SS | Analysis | Social identity | Bias evaluation | Behavioral diagnostics |
| [Personality Emulation](https://doi.org/10.1038/s41598-024-84109-5) | 2025 | AI4SS | Evaluation | Personality modeling | LLM assessment | Behavioral comparison |
| [Port of Mars](https://arxiv.org/abs/2506.05555) | 2025 | AI4SS | Experiment | Human behavior | LLM subjects | In-silico CRSD |
| [Open-Ended Sim](https://aclanthology.org/2026.eacl-long.89/) | 2026 | AI4SS | Measurement | Opinion simulation | Free-text design | Better validity |
| [Explainable ML for Science](https://doi.org/10.1109/ACCESS.2020.2976199) | 2020 | SS4AI | Explanation | Scientific modeling | Explainable ML | Scientific interpretability |
| [iLLuMinaTE](https://doi.org/10.1609/aaai.v39i27.30187) | 2025 | SS4AI | Explanation | Student feedback | LLM-XAI | Theory-grounded XAI |
| [LLM+Causal Survey](https://aclanthology.org/2025.findings-naacl.427/) | 2025 | SS4AI | Survey | Causal reasoning | Causal-LLM map | Causal agenda |
| [CauSciBench](https://openreview.net/forum?id=EO8mTLqDuT) | 2025 | SS4AI | Evaluation | Scientific causality | Benchmark | Pipeline assessment |
| [Causal Robustness](https://aclanthology.org/2023.acl-long.32/) | 2023 | SS4AI | Evaluation | Reasoning robustness | Causal framework | Mechanism test |
| [CAPRI](https://doi.org/10.1109/ACCESS.2025.10916629) | 2025 | SS4AI | Governance | Privacy | Context-aware guardrail | Deployment control |
| [AutoUrbanCI](https://arxiv.org/abs/2504.12345) | 2025 | Hybrid | Workflow | Urban causality | Modular agents | AI4SS x SS4AI |
| [G-Sim](https://arxiv.org/abs/2506.09272) | 2025 | Hybrid | Calibration | Simulator design | LLM+GF calibration | Causal simulator |

---

## Simulation and Experiments

Representative open resources for LLM-based social simulation and experiments. Years follow the resource-debut convention used in the paper table; resource names link directly to the corresponding project or repository.

| **Name** | **Year** | **Type** | **Description** |
|:---|:---:|:---|:---|
| [NetLogo](https://ccl.northwestern.edu/netlogo/) | 1999 | ABM Platform | Programmable environment for agent-based simulation |
| [GAMA](https://github.com/gama-platform/gama) | 2007 | ABM Platform | Spatially explicit open-source ABM platform |
| [Mesa](https://github.com/projectmesa/mesa) | 2015 | Python ABM | Python library for ABM, visualization, and analysis |
| [AgentPy](https://github.com/jofmi/agentpy) | 2021 | Python ABM | Python toolkit for ABM design and experiments |
| [Mesa-Geo](https://github.com/mesa/mesa-geo) | 2023 | GIS Extension | Geospatial extension for map-based Mesa simulations |
| [Repast HPC](https://github.com/Repast/repast.hpc) | 2011 | Large-scale ABM | HPC toolkit for large-scale agent-based modeling |
| [MASON](https://github.com/eclab/mason) | 2005 | ABM Toolkit | Fast Java toolkit for computational experiments |
| [AutoGen](https://github.com/microsoft/autogen) | 2023 | Multi-agent Framework | Open-source framework for conversational multi-agent workflows |
| [AgentScope](https://github.com/agentscope-ai/agentscope) | 2024 | Multi-agent Framework | Developer-centric platform for agent building and evaluation |
| [AgentVerse](https://github.com/OpenBMB/AgentVerse) | 2023 | Multi-agent Framework | Multi-agent framework for collaboration and simulation |
| [Generative Agents](https://github.com/joonspk-research/generative_agents) | 2023 | Social Simulation | Sandbox with memory, reflection, and planning |
| [Concordia](https://github.com/google-deepmind/concordia) | 2023 | Social Sim. Library | Library for generative agent-based social simulation |
| [SOTOPIA](https://github.com/sotopia-lab/sotopia) | 2023 | Social Interaction Env. | Open-ended environment for social interaction evaluation |
| [OASIS](https://github.com/camel-ai/oasis) | 2024 | Social Simulation | Large-scale social media simulator with LLM agents |
| [AgentSociety](https://github.com/tsinghua-fib-lab/AgentSociety) | 2025 | Social Simulation | Framework for large-scale LLM-agent social simulation |
| [AgentSociety SIM](https://github.com/tsinghua-fib-lab/agentsociety-sim-oss) | 2025 | Simulator | Mobility-and-economy simulator for AgentSociety |
| [AgentSociety Challenge](https://github.com/tsinghua-fib-lab/AgentSocietyChallenge) | 2025 | Benchmark / Simulator | Open benchmark for user simulation and recommendation |
| [GenSim](https://github.com/TangJiakai/GenSim) | 2025 | Social Simulation | Large-scale, correctable social simulation platform |
| [Shachi](https://github.com/SakanaAI/shachi) | 2025 | ABM Framework | Modular ABM framework with memory, tools, and reasoning |
| [LMAgent](https://github.com/yijunL/LMAgent) | 2026 | Multimodal Agent Society | Multimodal agent society for multi-user simulation |

---

## Decision and Optimization

Representative studies in decision support, closed-loop optimization, and governance under the AI x SS perspective. Approach names link directly to the cited study.

### AI for SS: Decision Support

| **Approach** | **Year** | **Focus** | **Key Contribution** |
|:---|:---:|:---|:---|
| [Grossmann et al.](https://doi.org/10.1126/science.adi1778) | 2023 | AI-enabled social science | Careful bias management and data fidelity in AI-augmented social science |
| [Argyle et al.](https://doi.org/10.1017/pan.2023.2) | 2023 | LLMs simulate human samples | Virtual subjects and opinion forecasting |
| [Santurkar et al.](https://proceedings.mlr.press/v202/santurkar23a.html) | 2023 | LLM opinion alignment | Reveals whose opinions language models reflect |
| [Jakesch et al.](https://doi.org/10.1073/pnas.2208839120) | 2023 | AI-generated language detection | Shows human heuristics for AI-generated language are unreliable |
| [Kim and Lee](https://arxiv.org/abs/2305.09620) | 2023 | AI-augmented surveys | Integrates surveys and LLMs for opinion prediction and retrodiction |
| [Goetz et al.](https://doi.org/10.1037/met0000540) | 2024 | Automatic item generation | Scale development with neural networks |
| [Ye et al.](https://doi.org/10.1109/JAS.2025.125474) | 2025 | Parallel experiments | Virtual-real hybrid paradigm |

### Cognitive Agents and Scenario Engineering

| **Approach** | **Year** | **Focus** | **Key Contribution** |
|:---|:---:|:---|:---|
| [Ye et al.](https://doi.org/10.1109/TCYB.2019.2957574) | 2020 | Population evolution | Two-layered integrated decision cycle |
| [Ge et al.](https://ieeexplore.ieee.org/document/10966067) | 2025 | Personalized travel | LLM-driven cognitive modeling |
| [Wang et al.](https://ieeexplore.ieee.org/document/10057228) | 2023 | Digital personality | Fuzzy-logic-based MBTI |
| [Li et al.](https://doi.org/10.1109/IV55156.2024.10588661) | 2024 | Autonomous driving | Interpretable cognitive RL |
| [Li et al.](https://doi.org/10.1109/MIS.2022.3197950) | 2022 | Trustworthy AI | Features to scenarios engineering |
| [Li et al.](https://doi.org/10.1109/TSMC.2022.3228594) | 2022 | Foundation models | Scenarios engineering for metaverse |
| [Ye et al.](https://ieeexplore.ieee.org/document/10745584) | 2024 | Driving style | Dynamic driving style recognition |
| [Ye et al.](https://ieeexplore.ieee.org/document/10621018) | 2024 | Personality shaping | Virtual-real human interaction |
| [Qi et al.](https://ieeexplore.ieee.org/document/10570307) | 2024 | Virtual driver | Cognitive reinforcement learning |
| [Ni et al.](https://doi.org/10.11959/j.issn.2096-6652.202344) | 2023 | Theatrical art | Human-machine collaborative creation |
| [Wang](https://doi.org/10.3969/j.issn.1674-1579.2025.01.003) | 2025 | Decision intelligence | Historical reflection from ISDOS to parallel theaters |
| [Ye and Wang](https://doi.org/10.1109/MIS.2022.3208362) | 2022 | Parallel human | Cyber-physical social approach |
| [Ye et al.](https://ieeexplore.ieee.org/document/10375505) | 2023 | Safe driving | Counterfactual evolutionary reasoning |
| [Ye et al.](https://ieeexplore.ieee.org/document/10920083) | 2024 | Travel behaviors | Interpretable analytics via knowledge automation |

### SS for AI: Governance, Trust, and Decision Constraints

| **Approach** | **Year** | **Focus** | **Key Contribution** |
|:---|:---:|:---|:---|
| [Tsvetkova et al.](https://doi.org/10.1038/s41562-024-02001-8) | 2024 | Humans and machines | New sociology of human-machine systems |
| [Huang et al.](https://doi.org/10.1145/3703155) | 2025 | LLM hallucination | Hallucination taxonomy and mitigation agenda |
| [Perkovic et al.](https://doi.org/10.1109/MIPRO60963.2024.10569854) | 2024 | LLM challenges | Hallucinations understanding and addressing |
| [Ramos et al.](https://doi.org/10.1039/D4SC03921A) | 2025 | Chemistry agents | LLMs and autonomous agents review |
| [Gan et al.](https://doi.org/10.1016/j.aei.2024.102786) | 2024 | ITS and autonomous vehicles | Large models survey |
| [Miller](https://doi.org/10.1016/j.artint.2018.07.007) | 2019 | Explainability | Social science insights for XAI |
| [Liao and Sundar](https://doi.org/10.1145/3531146.3533182) | 2022 | Trust calibration | Designing for responsible trust in AI |
| [Stahl et al.](https://doi.org/10.1007/s10462-023-10420-8) | 2023 | Impact assessment | AI impact assessments review |
| [Camilleri](https://doi.org/10.1111/exsy.13406) | 2024 | AI governance | Ethical considerations and social responsibility |
| [Lindgren and Holmstrom](https://doi.org/10.33621/jdsr.v2i3.65) | 2020 | SS perspective on AI | Building blocks for a research agenda |
| [Matsumi and Solove](https://illinoislawreview.org/print/vol-2025-no-1/the-prediction-society/) | 2025 | Prediction society | AI and the problems of forecasting the future |

---

## Representative Domains under AI x SS

The domain tables below compress the manuscript's domain overview. Study names link directly to the source. `AI4SS` marks studies where AI primarily supports social-scientific research, analysis, modeling, decision-making, or experimentation; `SS4AI` marks studies where social-scientific constraints, interpretations, or governance logics feed back into AI.

### Finance

| **Study** | **Year** | **AI4SS** | **SS4AI** | **Type** |
|:---|:---:|:---:|:---:|:---|
| [BloombergGPT](https://arxiv.org/abs/2303.17564) | 2023 | Yes | - | Foundation |
| [FinGPT](https://arxiv.org/abs/2310.04793) | 2023 | Yes | - | Foundation |
| [Open-FinLLMs](https://arxiv.org/abs/2408.11878) | 2024 | Yes | - | Foundation |
| [FinBen](https://arxiv.org/abs/2402.12659) | 2024 | Yes | - | Benchmark |
| [InvestorBench](https://arxiv.org/abs/2412.18174) | 2024 | Yes | - | Benchmark |
| [AI & Opinion in Finance](https://www.nber.org/papers/w34807) | 2026 | Yes | Yes | Analysis |
| [Fairness in Credit Ratings](https://doi.org/10.1016/j.eswa.2024.125184) | 2024 | - | Yes | Governance |
| [AI Risk Measurement](https://doi.org/10.1016/j.eswa.2023.121220) | 2024 | - | Yes | Governance |
| [Financial XAI Review](https://doi.org/10.1007/s10462-024-11077-7) | 2025 | - | Yes | Review |
| [LLM Agents for Investment](https://doi.org/10.1145/3716661.3716676) | 2025 | Yes | - | Review |
| [Multi-Agent Stock Prediction](https://doi.org/10.1145/3677052.3698614) | 2024 | Yes | - | Decision |
| [TradingAgents](https://arxiv.org/abs/2412.20138) | 2024 | Yes | - | Decision |
| [StockAgent](https://arxiv.org/abs/2407.18957) | 2024 | Yes | - | Decision |
| [Machines Move Markets](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=5689202) | 2025 | Yes | Yes | Experiment |
| [Responsible ML in Credit](https://doi.org/10.1007/s00521-025-11168-0) | 2025 | - | Yes | Governance |
| [LLMs in Finance Survey](https://doi.org/10.1145/3604237.3626869) | 2023 | Yes | - | Review |
| [LLMs for Financial Applications Survey](https://arxiv.org/abs/2406.11903) | 2024 | Yes | - | Review |

### Communication

| **Study** | **Year** | **AI4SS** | **SS4AI** | **Type** |
|:---|:---:|:---:|:---:|:---|
| [Recalibrating Journalism & AI](https://arxiv.org/abs/2505.19402) | 2025 | Yes | - | Review |
| [AI and Journalism Review](https://doi.org/10.1016/j.chbr.2025.100830) | 2025 | Yes | - | Review |
| [AI in the Newsroom](https://doi.org/10.1080/1461670X.2025.2460137) | 2025 | - | Yes | Experiment |
| [Source Disclosure Effect](https://doi.org/10.1016/j.chbah.2024.100058) | 2024 | - | Yes | Experiment |
| [AI-reporters Credibility](https://doi.org/10.1177/14648849251314133) | 2025 | - | Yes | Experiment |
| [AI Disclosure Dilemma](https://doi.org/10.1177/19401612251320091) | 2025 | - | Yes | Experiment |
| [Algorithmic Recommendations](https://doi.org/10.1080/1369118X.2025.2466765) | 2025 | - | Yes | Analysis |
| [Responsible AI Journalism](https://doi.org/10.1177/14648849251323735) | 2025 | - | Yes | Governance |
| [Algorithm Awareness](https://doi.org/10.1016/j.actpsy.2025.105383) | 2025 | - | Yes | Analysis |
| [Algorithm for Public Service Media](https://doi.org/10.1177/27523543241283175) | 2024 | - | Yes | Governance |
| [Bot News & Emotion](https://doi.org/10.1177/14648849241302416) | 2025 | - | Yes | Experiment |

### Management

| **Study** | **Year** | **AI4SS** | **SS4AI** | **Type** |
|:---|:---:|:---:|:---:|:---|
| [Knowledge Management & GenAI](https://doi.org/10.1145/3709711) | 2025 | Yes | - | Analysis |
| [Organizations & GenAI](https://doi.org/10.1016/j.bushor.2024.10.001) | 2025 | Yes | - | Analysis |
| [GenAI in Innovation Mgmt](https://doi.org/10.1016/j.jbusres.2024.114542) | 2024 | Yes | - | Review |
| [Replace, Augment, Disrupt](https://doi.org/10.1007/s41469-025-00188-w) | 2025 | Yes | - | Decision |
| [AI & Strategic Decision](https://doi.org/10.1287/stsc.2023.0029) | 2024 | Yes | - | Decision |
| [GenAI Transforms Hiring](https://doi.org/10.1007/s41469-024-00181-5) | 2025 | - | Yes | Governance |
| [AI & Work Policy](https://doi.org/10.1177/00221856251313946) | 2025 | - | Yes | Policy |
| [GenAI & Strategy Evaluation](https://doi.org/10.1002/smj.3671) | 2025 | Yes | - | Decision |
| [AI as Organizing Capability](https://doi.org/10.1111/joms.13148) | 2026 | - | Yes | Theory |
| [Rethinking AI in Organization](https://doi.org/10.1111/joms.13152) | 2026 | - | Yes | Theory |
| [GenAI Adoption (TOE)](https://doi.org/10.1016/j.ijinfomgt.2025.102982) | 2026 | Yes | - | Analysis |

### Art

| **Study** | **Year** | **AI4SS** | **SS4AI** | **Type** |
|:---|:---:|:---:|:---:|:---|
| [Understanding AI Art](https://doi.org/10.1007/s10462-021-10118-z) | 2022 | Yes | - | Review |
| [GenAI in Creative Contexts](https://doi.org/10.1007/s11301-025-00499-w) | 2025 | Yes | - | Review |
| [GenAI Art Interactions](https://doi.org/10.1145/3715428.3720690) | 2025 | Yes | - | Review |
| [GenAI in Creative Practices](https://doi.org/10.1007/s00146-025-02231-2) | 2025 | Yes | - | Review |
| [Social AI Author](https://doi.org/10.1007/s00146-025-02253-w) | 2025 | Yes | Yes | Experiment |
| [Creative Agencies in AI Art](https://doi.org/10.1080/14626268.2025.2461345) | 2025 | - | Yes | Analysis |
| [Agency & Authorship in AI Art](https://doi.org/10.1016/j.ijhcs.2025.103652) | 2025 | - | Yes | Governance |
| [Curating AI-driven Art](https://doi.org/10.1080/09647775.2025.2461839) | 2025 | - | Yes | Governance |
| [AI and Art: Functions & Frictions](https://doi.org/10.14361/zkmm-2025-0102) | 2025 | - | Yes | Governance |
| [Authorial Positioning in AI Music](https://doi.org/10.1177/20594364251326070) | 2026 | - | Yes | Analysis |
| [Human-AI Creative Agency](https://doi.org/10.1080/10400419.2025.2476534) | 2025 | Yes | Yes | Analysis |
| [From Deepfaking to Deeptaking](https://doi.org/10.1080/17411912.2024.2444530) | 2025 | - | Yes | Governance |
| [Rigorous Creativity](https://doi.org/10.1080/14702029.2025.2479610) | 2025 | - | Yes | Analysis |

### Education

| **Study** | **Year** | **AI4SS** | **SS4AI** | **Type** |
|:---|:---:|:---:|:---:|:---|
| [Human-Centred LA & AI](https://doi.org/10.1016/j.caeai.2024.100215) | 2024 | Yes | Yes | Review |
| [Human-Centered LA & AI Design](https://doi.org/10.1080/0144929X.2024.2422582) | 2025 | Yes | Yes | Review |
| [Hybrid Intelligence in Education](https://doi.org/10.1111/bjet.13504) | 2025 | Yes | Yes | Theory |
| [LLMs in Education](https://doi.org/10.1016/j.caeai.2025.100529) | 2026 | Yes | - | Review |
| [GenAI in Higher Education](https://doi.org/10.1016/j.caeai.2025.100407) | 2025 | Yes | - | Review |
| [GenAI Social Robots](https://doi.org/10.1080/0144929X.2025.2476285) | 2026 | Yes | - | Experiment |
| [AI Policy Framework](https://doi.org/10.1186/s41239-023-00408-3) | 2023 | - | Yes | Policy |
| [AI Policy in Higher Education](https://doi.org/10.1016/j.caeai.2025.100496) | 2025 | - | Yes | Policy |
| [GenAI HE Policies (Global)](https://doi.org/10.1016/j.caeai.2025.100348) | 2025 | - | Yes | Policy |
| [AI Policies (5 Countries)](https://doi.org/10.1007/s44227-025-00049-2) | 2025 | - | Yes | Policy |
| [AI Governance in Education](https://doi.org/10.1080/17439884.2025.2474629) | 2026 | - | Yes | Governance |
| [Ethics of GenAI in Education](https://doi.org/10.1007/s44370-025-00031-y) | 2025 | - | Yes | Governance |
| [Ethical Scenarios for AI in Ed](https://doi.org/10.1080/17439884.2025.2476217) | 2025 | - | Yes | Governance |

<a id="star-history"></a>
## 📈 Star History
Star history will be added once the repository is publicly available on GitHub.

<a id="citation"></a>
## 📚 Citation
If this repository contributes to your work, please consider citing the manuscript below:

```bibtex
@unpublished{ni2025aixss,
  title={AI and Social Sciences: New AI, New Studies, and New Social Sciences},
  author={Ni, Qinghua and Lin, Fei and Zhang, Hui and Zhang, Tengchao and Xue, Xiao and Lyu, Linyuan and Zhang, Bohan and Lu, Yue and Li, Dong and Yang, Linyao and Ye, Peijun and Li, Xuan and Zheng, Xiaolong and Jia, Xiao-Feng and Wang, Fei-Yue},
  year={2025},
  note={Manuscript under review}
}
```

*This entry will be updated with venue, DOI, and/or arXiv information once the manuscript is public.*

<a id="license"></a>
## ⚖️ License
This repository is released under the [MIT License](LICENSE).

<a id="contact"></a>
## 📮 Contact
If you have any questions about this repository, feel free to contact **Qinghua Ni** [📧](mailto:qinghua.ni@ieee.org) or **Fei Lin** [📧](mailto:feilin@ieee.org).

*(If you would like to contribute to this repo, please open an Issue or Pull Request.)*
