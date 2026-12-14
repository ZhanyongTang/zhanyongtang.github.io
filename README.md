# Zhanyong Tang (汤战勇)

**Professor, College of Computer Science**  
[Northwest University](https://english.nwu.edu.cn/) · Xi’an, China

[Email](mailto:zytang@nwu.edu.cn) · [Google Scholar](https://scholar.google.com/citations?user=SgNEtJwAAAAJ&hl=en) · [DBLP](https://dblp.org/pid/38/7487.html) · [ORCID](https://orcid.org/0000-0002-4333-2334) · [NWU faculty profile](https://cs.nwu.edu.cn/info/1083/1538.htm)

I lead the **Xi’an Key Laboratory of Advanced Computing and Software Security** at Northwest University. My research spans software and systems security, programming languages and compilers, and wireless sensing.

My students and I study how to make software run efficiently while protecting the people who use it. Our work ranges from scheduling instructions for modern processors to keeping data private during machine learning inference. We also study what everyday devices can sense, including how a smartwatch can track changes in sleeping position.

## Research highlights

- **Compilers.** [GRASP](https://doi.org/10.1145/3797905.3807840) uses graph reinforcement learning to schedule instructions. Our recent work on [FuseOpt](https://cs.nwu.edu.cn/info/1027/2438.htm), accepted at AAAI 2027, studies which tensor operations a compiler should combine on GPUs.
- **Security and privacy.** We studied the reliability of [Android pattern locks](https://doi.org/10.14722/ndss.2017.23130) and [text CAPTCHAs](https://doi.org/10.1145/3243734.3243754). More recently, we [compared private inference systems](https://www.usenix.org/conference/usenixsecurity26/presentation/chen-yuntian) for transformer models and developed [StickShield](https://doi.org/10.1145/3830454.3846544) to protect microphones.
- **Wireless sensing.** [Tagtag](https://doi.org/10.1145/3356250.3360027) identifies materials with ordinary RFID tags. [CrossSense](https://doi.org/10.1145/3241539.3241570) studies how Wi-Fi sensing transfers between locations. [SleepGuard](https://doi.org/10.1145/3264908) uses a smartwatch to recognize sleeping positions and movements.

## Publications

The **49 papers** below include 48 published works and one paper accepted at AAAI 2027. Each appears once under its primary research area, with the newest work first. The [homepage](index.html) includes full author lists, short summaries, and search by research area, year, or keyword.

Venue labels follow the [2026 China Computer Federation list](https://lib.zjgsu.edu.cn/_upload/article/files/f5/b1/f4f7201343b88c0f10564f590ebe/854a3c68-36a6-4698-a359-5184d5e30a0c.pdf). The four ACM IMWUT papers carry the label for [UbiComp’s main technical track](https://www.ubicomp.org/ubicomp-iswc-2026/imwut-papers/). See [Google Scholar](https://scholar.google.com/citations?user=SgNEtJwAAAAJ&hl=en) for other work, including preprints.

### Compilers & languages (12)

| Year | Venue | Paper | Label |
| --- | --- | --- | --- |
| 2027 | AAAI (accepted) | [FuseOpt: Bridging the Semantic Gap in GPU Tensor Compilation via Active Learning on Multi-Level IR](https://cs.nwu.edu.cn/info/1027/2438.htm) | CCF A |
| 2026 | ACM ICS | [GRASP: Optimizing VLIW Instruction Scheduling via Graph Reinforcement Learning](https://doi.org/10.1145/3797905.3807840) | CCF B |
| 2026 | ACL | [Lifting Optimized Binaries to Canonical Compiler IR via Structure-Aware Retrieval and Iterative Verification](https://aclanthology.org/2026.acl-long.527/) | CCF A |
| 2025 | IEEE ICSME | [Nüwa: Enhancing MLIR Fuzzing with LLM-Driven Generation and Adaptive Mutation](https://doi.org/10.1109/icsme64153.2025.00055) | CCF B |
| 2025 | ACM FSE | [Directed Testing in MLIR: Unleashing Its Potential by Overcoming the Limitations of Random Fuzzing](https://doi.org/10.1145/3729372) | CCF A |
| 2024 | IEEE ISSRE | [History-driven Compiler Fuzzing via Assembling and Scheduling Bug-triggering Code Segments](https://doi.org/10.1109/issre62328.2024.00040) | CCF B |
| 2024 | ACM ISSTA | [UPBEAT: Test Input Checks of Q# Quantum Libraries](https://doi.org/10.1145/3650212.3652120) | CCF A |
| 2023 | ESEC/FSE | [A Generative and Mutational Approach for Synthesizing Bug-Exposing Test Cases to Guide Compiler Fuzzing](https://doi.org/10.1145/3611643.3616332) | CCF A |
| 2023 | IEEE CLUSTER | [Optimizing HPC I/O Performance with Regression Analysis and Ensemble Learning](https://doi.org/10.1109/cluster52292.2023.00027) | CCF B |
| 2022 | ACM CC | [Automating Reinforcement Learning Architecture Design for Code Optimization](https://doi.org/10.1145/3497776.3517769) | CCF B |
| 2021 | ACM PLDI | [Automated Conformance Testing for JavaScript Engines via Deep Compiler Fuzzing](https://doi.org/10.1145/3453483.3454054) | CCF A |
| 2020 | PACT | [Deep Program Structure Modeling Through Multi-Relational Graph-based Learning](https://doi.org/10.1145/3410463.3414670) | CCF B |

### Software & systems security (20)

| Year | Venue | Paper | Label |
| --- | --- | --- | --- |
| 2026 | ACM CCS | [StickShield: Flexible Acoustic Metamaterial Defense for Securing Microphones Against Voice Attacks](https://doi.org/10.1145/3830454.3846544) | CCF A |
| 2026 | JSS | [VIBRANT: Visual in-memory representation analysis for binary similarity detection](https://doi.org/10.1016/j.jss.2026.113023) | CCF B |
| 2026 | ACM WWW | [SuperEar: Eavesdropping on Mobile Voice Calls via Stealthy Acoustic Metamaterials](https://dblp.org/rec/conf/www/NingTHMCZW26) | CCF A |
| 2026 | UbiComp · ACM IMWUT | [MetAegis: Defend Against Physical-layer Wireless Sensing Leakage via Metasurface Obfuscation](https://doi.org/10.1145/3790113) | CCF A |
| 2026 | USENIX Security | [Towards Generality: Task-Adaptive Binary Analysis via Semantic Retrieval and Verifiable Reasoning](https://www.usenix.org/conference/usenixsecurity26/presentation/liu-yuzhe) | CCF A |
| 2026 | USENIX Security | [SoK: Private Transformer-Based Model Inference](https://www.usenix.org/conference/usenixsecurity26/presentation/chen-yuntian) | CCF A |
| 2025 | ACM MobiCom | [MetaGuardian: Enhancing Voice Assistant Security through Advanced Acoustic Metamaterials](https://doi.org/10.1145/3680207.3765246) | CCF A |
| 2025 | IEEE TIFS | [A Portable and Stealthy Inaudible Voice Attack Based on Acoustic Metamaterials](https://doi.org/10.1109/tifs.2025.3597233) | CCF A |
| 2025 | IEEE TIFS | [Accelerating Private Large Transformers Inference Through Fine-Grained Collaborative Computation](https://doi.org/10.1109/tifs.2025.3584639) | CCF A |
| 2025 | IEEE TDSC | [Scenario: User-Device Authentication on Smart IoTs Using Commodity RFID](https://doi.org/10.1109/tdsc.2024.3525101) | CCF A |
| 2024 | ICSE | [Combining Structured Static Code Information and Dynamic Symbolic Traces for Software Vulnerability Prediction](https://doi.org/10.1145/3597503.3639212) | CCF A |
| 2021 | IEEE TIFS | [Combining Graph-Based Learning With Automated Data Collection for Code Vulnerability Detection](https://doi.org/10.1109/tifs.2020.3044773) | CCF A |
| 2020 | Computers & Security | [Semantics-Aware Obfuscation Scheme Prediction for Binary](https://doi.org/10.1016/j.cose.2020.102072) | CCF B |
| 2020 | Computers & Security | [Compile-Time Code Virtualization for Android Applications](https://doi.org/10.1016/j.cose.2020.101821) | CCF B |
| 2020 | ACM TOPS | [Using Generative Adversarial Networks to Break and Protect Text Captchas](https://doi.org/10.1145/3378446) | CCF B |
| 2019 | Computers & Security | [Find Me a Safe Zone: A Countermeasure for Channel State Information Based Attacks](https://doi.org/10.1016/j.cose.2018.09.017) | CCF B |
| 2018 | ACM CCS | [Yet Another Text Captcha Solver: A Generative Adversarial Network Based Approach](https://doi.org/10.1145/3243734.3243754) | CCF A |
| 2018 | ACM TOPS | [A Video-based Attack for Android Pattern Lock](https://doi.org/10.1145/3230740) | CCF B |
| 2018 | Computers & Security | [Enhance Virtual-Machine-Based Code Obfuscation Security Through Dynamic Bytecode Scheduling](https://doi.org/10.1016/j.cose.2018.01.008) | CCF B |
| 2017 | NDSS | [Cracking Android Pattern Lock in Five Attempts](https://doi.org/10.14722/ndss.2017.23130) | CCF A |

### Wireless & mobile sensing (17)

| Year | Venue | Paper | Label |
| --- | --- | --- | --- |
| 2023 | IEEE/ACM ToN | [Toward Wide-Area Contactless Wireless Sensing](https://doi.org/10.1109/tnet.2022.3196744) | CCF A |
| 2021 | ACM MobiCom | [RISE: Robust Wireless Sensing Using Probabilistic and Statistical Assessments](https://doi.org/10.1145/3447993.3483253) | CCF A |
| 2021 | Computer Networks | [Towards Practical 3D Ultrasound Sensing on Commercial-Off-the-Shelf Mobile Devices](https://doi.org/10.1016/j.comnet.2021.107990) | CCF B |
| 2021 | UbiComp · ACM IMWUT | [CrossGR: Accurate and Low-Cost Cross-Target Gesture Recognition Using Wi-Fi](https://doi.org/10.1145/3448100) | CCF A |
| 2020 | IEEE INFOCOM | [Camel: Smart, Adaptive Energy Optimization for Mobile Web Interactions](https://doi.org/10.1109/infocom41043.2020.9155489) | CCF A |
| 2019 | ACM SenSys | [Tagtag: Material Sensing with Commodity RFID](https://doi.org/10.1145/3356250.3360027) | CCF B |
| 2019 | ACM SenSys | [WideSee: Towards Wide-Area Contactless Wireless Sensing](https://doi.org/10.1145/3356250.3360031) | CCF B |
| 2019 | IEEE ICDCS | [WiMi: Target Material Identification with Commodity Wi-Fi Devices](https://doi.org/10.1109/icdcs.2019.00075) | CCF B |
| 2019 | ACM TOSN | [Low-Cost and Robust Geographic Opportunistic Routing in a Strip Topology Wireless Network](https://doi.org/10.1145/3309701) | CCF B |
| 2018 | UbiComp · ACM IMWUT | [SleepGuard: Capturing Rich Sleep Information Using Smartwatch Sensing Data](https://doi.org/10.1145/3264908) | CCF A |
| 2018 | ACM MobiCom | [CrossSense: Towards Cross-Site and Large-Scale WiFi Sensing](https://doi.org/10.1145/3241539.3241570) | CCF A |
| 2018 | Computer Networks | [Maximizing Throughput for Low Duty-Cycled Sensor Networks](https://doi.org/10.1016/j.comnet.2018.03.017) | CCF B |
| 2018 | IJCAI | [Evaluating Brush Movements for Chinese Calligraphy: A Computer Vision Based Approach](https://doi.org/10.24963/ijcai.2018/146) | CCF B |
| 2018 | IEEE PerCom | [Towards Large-Scale RFID Positioning: A Low-cost, High-precision Solution Based on Compressive Sensing](https://doi.org/10.1109/percom.2018.8444586) | CCF B |
| 2018 | UbiComp · ACM IMWUT | [RF-Copybook: A Millimeter Level Calligraphy Copybook Based on Commodity RFID](https://doi.org/10.1145/3161191) | CCF A |
| 2017 | IEEE/ACM ToN | [FitLoc: Fine-Grained and Low-Cost Device-Free Localization for Multiple Targets Over Various Areas](https://doi.org/10.1109/tnet.2017.2669339) | CCF A |
| 2016 | IEEE INFOCOM | [FitLoc: Fine-Grained and Low-Cost Device-Free Localization for Multiple Targets Over Various Areas](https://doi.org/10.1109/infocom.2016.7524390) | CCF A |

## Background and recognition

I joined Northwest University in 2014 after eight years in industry at Huawei, IBM, and NSFOCUS. I was a visiting scholar at Lancaster University in the UK from 2018 to 2019. I hold a PhD and a master’s degree in Computer Science and Technology from Northwest University and a bachelor’s degree in the same field from Hunan Normal University.

I am a [Distinguished Member of the China Computer Federation](https://www.ccf.org.cn/Membership/Individual_member/Only/2023-09-27/795935.shtml). My team received the [2025 Shaanxi Natural Science Award, Second Prize](https://cs.nwu.edu.cn/info/1070/2272.htm), for research on wireless sensing across environments. I received the ACM China Rising Star Award from the Xi’an Chapter in 2019.

## Teaching and supervision

I teach operating systems, distributed systems, sensor networks, and IoT security. I supervise doctoral and master’s students and advise undergraduate research projects. For research inquiries, please [email me](mailto:zytang@nwu.edu.cn).

[Courses](https://faculty.nwu.edu.cn/ZhanyongTang/zh_CN/skxx/46462/list/index.htm) · [Students and alumni](https://faculty.nwu.edu.cn/ZhanyongTang/zh_CN/xsxx/46466/list/index.htm) · [Academic background](https://faculty.nwu.edu.cn/ZhanyongTang/zh_CN/index.htm)

## Contact

**Zhanyong Tang** · [zytang@nwu.edu.cn](mailto:zytang@nwu.edu.cn)  
Room 812, College of Computer Science, Northwest University  
1 Xuefu Avenue, Chang’an District, Xi’an, Shaanxi 710127, China

