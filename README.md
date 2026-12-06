# Awesome MARL SD/SSD
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT) ![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

An awesome list of papers, implementations, websites, and videos on Social Dilemmas(SD) and Sequential Social Dilemmas(SSD) in MARL(Multi-Agent Reinforcement Learning).

Contributions welcome! Feel free to open an Issue or Pull Request.

## Contents
The list focuses on social dilemmas in multi-agent learning and includes related work on cooperation mechanisms, evaluation, and human and LLM behavior.

SD (Social Dilemma) : \
A situation where each agent maximizing its own benefit leads to an inefficient or harmful outcome for the group as a whole.
Cooperation is better for society overall, but each individual faces incentives to defect or free-ride.

SSD (Sequential Social Dilemma) : \
An extension of SD to repeated, time-extended interactions and policy learning.
Cooperation or conflict emerges not from a single choice, but from the accumulation of actions over time.

- [Papers](#papers)
  - [Foundations and Learning Dynamics](#foundations-and-learning-dynamics)
  - [Social Value Orientation (SVO) and Social Preferences](#social-value-orientation-svo-and-social-preferences)
  - [Partner Selection and Opting Out](#partner-selection-and-opting-out)
  - [Opponent Shaping](#opponent-shaping)
  - [Reciprocity and Reputation](#reciprocity-and-reputation)
  - [Incentives, Reward Transfers, and Contracts](#incentives-reward-transfers-and-contracts)
  - [Benchmarks and Evaluation](#benchmarks-and-evaluation)
  - [Human-Agent Cooperation](#human-agent-cooperation)
  - [LLMs in Social Dilemmas](#llms-in-social-dilemmas)
- [Repositories](#repositories)
- [Websites](#websites)
- [Videos](#videos)

## Papers

Machine-readable citations for every paper are available in [references.bib](references.bib). Load [bibliography-macro.bib](bibliography-macro.bib) alongside it for the venue names. Years refer to the published version when available and to the first arXiv release otherwise.

### Foundations and Learning Dynamics

**Reinforcement Learning Dynamics in Social Dilemmas** \
Segismundo S. Izquierdo, Luis R. Izquierdo, Nicholas M. Gotts \
2008, [[JASSS](https://www.jasss.org/11/2/1.html)]

**Multi-agent Reinforcement Learning in Sequential Social Dilemmas** \
Joel Z. Leibo, Vinicius Zambaldi, Marc Lanctot, Janusz Marecki, Thore Graepel \
2017, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2017/pdfs/p464.pdf)] [[arXiv](https://arxiv.org/abs/1702.03037)]

**A multi-agent reinforcement learning model of common-pool resource appropriation** \
Julien Perolat, Joel Z. Leibo, Vinicius Zambaldi, Charles Beattie, Karl Tuyls, Thore Graepel \
2017, [[NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2017/hash/2b0f658cbffd284984fb11d90254081f-Abstract.html)] [[arXiv](https://arxiv.org/abs/1707.06600)]

**Reinforcement learning account of network reciprocity** \
Takahiro Ezaki, Naoki Masuda \
2017, [[PLOS ONE](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0189220)] [[arXiv](https://arxiv.org/abs/1706.04310)]

**Status-quo policy gradient in Multi-Agent Reinforcement Learning** \
Pinkesh Badjatiya, Mausoom Sarkar, Nikaash Puri, Jayakumar Subramanian, Abhishek Sinha, Siddharth Singh, Balaji Krishnamurthy \
2022, [[AAMAS (Extended Abstract)](https://ifaamas.org/Proceedings/aamas2022/pdfs/p1530.pdf)] [[arXiv](https://arxiv.org/abs/2111.11692)] [[earlier preprint](https://arxiv.org/abs/2001.05458)]

**Intrinsic fluctuations of reinforcement learning promote cooperation** \
Wolfram Barfuss, Janusz M. Meylahn \
2023, [[Scientific Reports](https://www.nature.com/articles/s41598-023-27672-7)] [[arXiv](https://arxiv.org/abs/2209.01013)] [[code](https://github.com/wbarfuss/intrinsic-fluctuations-cooperation)]

**Environment Complexity and Nash Equilibria in a Sequential Social Dilemma** \
Mustafa Yasir, Andrew Howes, Vasilios Mavroudis, Chris Hicks \
2024, [[arXiv](https://arxiv.org/abs/2408.02148)] [[OpenReview](https://openreview.net/forum?id=Re59h4ew9o)]

**Multi-agent Reinforcement Learning in the All-or-Nothing Public Goods game on Networks** \
Benedikt Valentin Meylahn \
2025, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p1492.pdf)] [[arXiv](https://arxiv.org/abs/2412.20116)]

**Evolutionary multi-agent reinforcement learning in group social dilemmas** \
Brian Mintz, Feng Fu \
2025, [[DOI](https://doi.org/10.1063/5.0246332)] [[arXiv](https://arxiv.org/abs/2411.10459)]

### Social Value Orientation (SVO) and Social Preferences

**Inequity aversion improves cooperation in intertemporal social dilemmas** \
Edward Hughes, Joel Z. Leibo, Matthew Phillips, Karl Tuyls, Edgar Dueñez-Guzman, Antonio García Castañeda, Iain Dunning, Tina Zhu, Kevin McKee, Raphael Koster, Heather Roff, Thore Graepel \
2018, [[NeurIPS](https://papers.nips.cc/paper_files/paper/2018/hash/7fea637fd6d02b8f0adf6f7dc36aed93-Abstract.html)] [[arXiv](https://arxiv.org/abs/1803.08884)]

**Social Diversity and Social Preferences in Mixed-Motive Reinforcement Learning** \
Kevin R. McKee, Ian Gemp, Brian McWilliams, Edgar A. Duéñez-Guzmán, Edward Hughes, Joel Z. Leibo \
2020, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p869.pdf)] [[arXiv](https://arxiv.org/abs/2002.02325)]

**Exploring the Impact of Tunable Agents in Sequential Social Dilemmas** \
David O'Callaghan, Patrick Mannion \
2021, [[ALA Workshop](https://ala2021.vub.ac.be/papers/ALA2021_paper_14.pdf)] [[arXiv](https://arxiv.org/abs/2101.11967)]

**Fairness over Equality: Correcting Social Incentives in Asymmetric Sequential Social Dilemmas** \
Alper Demir, Hüseyin Aydın, Kale-ab Abebe Tessera, David Abel, Stefano V. Albrecht \
2026, [[AAMAS](https://ifmas.csc.liv.ac.uk/Proceedings/aamas2026/pdfs/CZPZ7833.pdf)] [[arXiv](https://arxiv.org/abs/2602.15407)]

### Partner Selection and Opting Out

**Aspiration-Based Partner Switching Boosts Cooperation in Social Dilemmas** \
Zhi Li, Zhihu Yang, Te Wu, Long Wang \
2014, [[PLOS ONE](https://doi.org/10.1371/journal.pone.0097866)]

**Partner Selection for the Emergence of Cooperation in Multi-Agent Systems Using Reinforcement Learning** \
Nicolas Anastassacos, Stephen Hailes, Mirco Musolesi \
2020, [[AAAI](https://doi.org/10.1609/aaai.v34i05.6190)] [[arXiv](https://arxiv.org/abs/1902.03185)]

**Learning Partner Selection Rules that Sustain Cooperation in Social Dilemmas with the Option of Opting Out** \
Chin-wing Leung, Paolo Turrini \
2024, [[AAMAS](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1110.pdf)]

**Defection at First Sight: Learning Partner Selection in Optional Social Dilemmas without Prior Information** \
Benedict Russell, Chin-wing Leung, Paolo Turrini \
2026, [[AAMAS](https://doi.org/10.65109/IBSZ1473)] [[accepted manuscript](https://wrap.warwick.ac.uk/id/eprint/197861/)]

### Opponent Shaping

**Learning with Opponent-Learning Awareness** \
Jakob N. Foerster, Richard Y. Chen, Maruan Al-Shedivat, Shimon Whiteson, Pieter Abbeel, Igor Mordatch \
2018, [[AAMAS](https://www.cs.ox.ac.uk/people/shimon.whiteson/pubs/foersteraamas18.pdf)] [[arXiv](https://arxiv.org/abs/1709.04326)]

**COLA: Consistent Learning with Opponent-Learning Awareness** \
Timon Willi, Alistair Letcher, Johannes Treutlein, Jakob Foerster \
2022, [[ICML](https://proceedings.mlr.press/v162/willi22a.html)] [[arXiv](https://arxiv.org/abs/2203.04098)]

**Model-Free Opponent Shaping** \
Chris Lu, Timon Willi, Christian Schroeder de Witt, Jakob Foerster \
2022, [[ICML](https://proceedings.mlr.press/v162/lu22d.html)] [[arXiv](https://arxiv.org/abs/2205.01447)] [[code](https://github.com/luchris429/model-free-opponent-shaping)]

**LOQA: Learning with Opponent Q-Learning Awareness** \
Milad Aghajohari, Juan Agustin Duque, Tim Cooijmans, Aaron Courville \
2024, [[ICLR](https://proceedings.iclr.cc/paper_files/paper/2024/hash/402542c2341e5d2eadc1dd0891275901-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2405.01035)]

### Reciprocity and Reputation

**Learning Reciprocity in Complex Sequential Social Dilemmas** \
Tom Eccles, Edward Hughes, János Kramár, Steven Wheelwright, Joel Z. Leibo \
2019, [[arXiv](https://arxiv.org/abs/1903.08082)]

**Learning Fair Cooperation in Mixed-Motive Games with Indirect Reciprocity** \
Martin Smit, Fernando P. Santos \
2024, [[IJCAI](https://www.ijcai.org/proceedings/2024/25)] [[arXiv](https://arxiv.org/abs/2408.04549)]

### Incentives, Reward Transfers, and Contracts

**Formal contracts mitigate social dilemmas in multi-agent reinforcement learning** \
Andreas Haupt, Phillip Christoffersen, Mehul Damani, Dylan Hadfield-Menell \
2024, [[Springer](https://link.springer.com/article/10.1007/s10458-024-09682-5)]

**Resolving social dilemmas with minimal reward transfer** \
Richard Willis, Yali Du, Joel Z. Leibo, Michael Luck \
2024, [[Springer](https://link.springer.com/article/10.1007/s10458-024-09675-4)]

**Learning to Balance Altruism and Self-interest Based on Empathy in Mixed-Motive Games** \
Fanqi Kong, Yizhe Huang, Song-Chun Zhu, Siyuan Qi, Xue Feng \
2024, [[NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2024/hash/f4fdb30c290191eacac8993079cb45b6-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2410.07863)]

**LOPT: Learning Optimal Pigovian Tax in Sequential Social Dilemmas** \
Yun Hua, Shang Gao, Wenhao Li, Haosheng Chen, Bo Jin, Xiangfeng Wang, Jun Luo, Hongyuan Zha \
2025, [[NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2025/hash/34321b2d5c5f5ce3f856df87648b12eb-Abstract-Conference.html)] [[arXiv](https://arxiv.org/abs/2305.06227)]

### Benchmarks and Evaluation

**Scalable Evaluation of Multi-Agent Reinforcement Learning with Melting Pot** \
Joel Z. Leibo, Edgar A. Dueñez-Guzman, Alexander Vezhnevets, John P. Agapiou, Peter Sunehag, Raphael Koster, Jayd Matyas, Charlie Beattie, Igor Mordatch, Thore Graepel \
2021, [[ICML](https://proceedings.mlr.press/v139/leibo21a.html)] [[arXiv](https://arxiv.org/abs/2107.06857)]

**Melting Pot 2.0** \
John P. Agapiou, Alexander Sasha Vezhnevets, Edgar A. Duéñez-Guzmán, Jayd Matyas, Yiran Mao, Peter Sunehag, Raphael Köster, Udari Madhushani, Kavya Kopparapu, Ramona Comanescu, DJ Strouse, Michael B. Johanson, Sukhdeep Singh, Julia Haas, Igor Mordatch, Dean Mobbs, Joel Z. Leibo \
2022, [[arXiv](https://arxiv.org/abs/2211.13746)]

**Quantifying the effects of environment and population diversity in multi-agent reinforcement learning** \
Kevin R. McKee, Joel Z. Leibo, Charlie Beattie, Richard Everett \
2022, [[Springer](https://link.springer.com/article/10.1007/s10458-022-09548-8)] [[arXiv](https://arxiv.org/abs/2102.08370)]

**Quantifying the Self-Interest Level of Markov Social Dilemmas** \
Richard Willis, Yali Du, Joel Z. Leibo, Michael Luck \
2025, [[IJCAI](https://www.ijcai.org/proceedings/2025/33)] [[arXiv](https://arxiv.org/abs/2501.16138)]

**SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas** \
Zihao Guo, Shuqing Shi, Richard Willis, Tristan Tomilin, Joel Z. Leibo, Yali Du \
2026, [[ICLR](https://openreview.net/forum?id=Qg6kHVN91t)] [[arXiv](https://arxiv.org/abs/2503.14576)]

### Human-Agent Cooperation

**Cooperating with machines** \
Jacob W. Crandall, Mayada Oudah, Tennom, Fatimah Ishowo-Oloko, Sherief Abdallah, Jean-François Bonnefon, Manuel Cebrian, Azim Shariff, Michael A. Goodrich, Iyad Rahwan \
2018, [[Nature Communications](https://www.nature.com/articles/s41467-017-02597-8)] [[arXiv](https://arxiv.org/abs/1703.06207)]

**Scaffolding cooperation in human groups with deep reinforcement learning** \
Kevin R. McKee, Andrea Tacchetti, Michiel A. Bakker, Jan Balaguer, Lucy Campbell-Gillingham, Richard Everett, Matthew Botvinick \
2023, [[Nature Human Behaviour](https://www.nature.com/articles/s41562-023-01686-7)]

### LLMs in Social Dilemmas

**Playing repeated games with large language models** \
Elif Akata, Lion Schulz, Julian Coda-Forno, Seong Joon Oh, Matthias Bethge, Eric Schulz \
2025, [[Nature Human Behaviour](https://www.nature.com/articles/s41562-025-02172-y)] [[arXiv](https://arxiv.org/abs/2305.16867)] [[code](https://github.com/eliaka/repeatedgames)]

**Beyond Scalar Rewards: Dense Feedback for LLM Policy Synthesis in Sequential Social Dilemmas** \
Víctor Gallego \
2026, [[NExT-Game Workshop](https://openreview.net/forum?id=cnBEqoLMFz)] [[arXiv](https://arxiv.org/abs/2603.19453)] [[code](https://github.com/vicgalle/llm-policies-social-dilemmas)]

## Repositories

| Repository | Type | Description |
| --- | --- | --- |
| [google-deepmind/meltingpot](https://github.com/google-deepmind/meltingpot) | Benchmark / Env Suite | Evaluation suite for social interaction scenarios, including SD/SSD-style settings. |
| [cooperativex/SocialJax](https://github.com/cooperativex/SocialJax) | Benchmark / Env Suite | JAX-based SSD environment suite (e.g., Coins, Cleanup, Commons Harvest). |
| [wwxFromTju/deepmind_MAS_enviroment](https://github.com/wwxFromTju/deepmind_MAS_enviroment) | Environment implementation | Implementations of Gathering and other multi-agent tasks, including Fetch, Checkers, and Switch. |
| [quantaji/AMD-SSD](https://github.com/quantaji/AMD-SSD) | Experimental Code | Experimental code for Adaptive Mechanism Design in SSD settings. |
| [vicgalle/llm-policies-social-dilemmas](https://github.com/vicgalle/llm-policies-social-dilemmas) | Experimental Code | SSD experiments with LLM-based policy synthesis. |

## Websites

- [Melting Pot documentation](https://github.com/google-deepmind/meltingpot/blob/main/docs/index.md)
- [Melting Pot Contest at NeurIPS 2023 (AIcrowd)](https://www.aicrowd.com/challenges/meltingpot-challenge-2023)
- [NeurIPS 2023 Melting Pot contest page](https://neurips.cc/virtual/2023/competition/66585)
- [SocialJax blog](https://sites.google.com/view/socialjax/home)
- [PMLR page: Scalable Evaluation of MARL with Melting Pot](https://proceedings.mlr.press/v139/leibo21a.html)

## Videos

- [Scalable Evaluation of Multi-Agent Reinforcement Learning with Melting Pot (ICML 2021)](https://www.youtube.com/watch?v=tfFSpyzYiYY)
- [Multi-agent Reinforcement Learning in Sequential Social Dilemmas (talk/video)](https://www.youtube.com/watch?v=brvXEaoA9dI)
