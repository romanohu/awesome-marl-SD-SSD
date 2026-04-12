# Awesome MARL SD/SSD
[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT) ![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

An awesome list of papers, implementations, websites, and videos on Social Dilemmas(SD) and Sequential Social Dilemmas(SSD) in MARL(Multi-Agent Reinforcement Learning).

Contributions welcome! Feel free to open an Issue or Pull Request.

## Contents
We list resources that employ machine learning, multi-agent learning/reinforcement learning approaches to address the following types of problems: \

SD (Social Dilemma) : \
A situation where each agent maximizing its own benefit leads to an inefficient or harmful outcome for the group as a whole.
Cooperation is better for society overall, but each individual faces incentives to defect or free-ride.

SSD (Sequential Social Dilemma) : \
An extension of SD to repeated, time-extended interactions and policy learning.
Cooperation or conflict emerges not from a single choice, but from the accumulation of actions over time.


- [Papers](#papers)
  - [SD (Social Dilemmas)](#sd-social-dilemmas)
  - [SSD (Sequential Social Dilemmas)](#ssd-sequential-social-dilemmas)
- [Repositories](#repositories)
- [Websites](#websites)
- [Videos](#videos)

## Papers


### SD (Social Dilemmas)

**A multi-agent reinforcement learning model of common-pool resource appropriation** \
Julien Perolat, Joel Z. Leibo, Vinicius Zambaldi, Charles Beattie, Karl Tuyls, Thore Graepel \
2017, [[arXiv](https://arxiv.org/abs/1707.06600)]

**Learning Partner Selection Rules that Sustain Cooperation in Social Dilemmas with the Option of Opting Out** \
Chin-wing Leung, Paolo Turrini \
2024, [[AAMAS 2024 PDF](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1110.pdf)]

**Formal contracts mitigate social dilemmas in multi-agent reinforcement learning** \
Andreas Haupt, Phillip Christoffersen, Mehul Damani, Dylan Hadfield-Menell \
2024, [[Springer](https://link.springer.com/article/10.1007/s10458-024-09682-5)]

**Resolving social dilemmas with minimal reward transfer** \
Richard Willis, Yali Du, Joel Z. Leibo, Michael Luck \
2024, [[Springer](https://link.springer.com/article/10.1007/s10458-024-09675-4)]

**Multi-agent Reinforcement Learning in the All-or-Nothing Public Goods game on Networks** \
Benedikt Valentin Meylahn \
2025, [[AAMAS 2025 PDF](https://www.ifaamas.org/Proceedings/aamas2025/pdfs/p1492.pdf)]

**Evolutionary multi-agent reinforcement learning in group social dilemmas** \
Brian Mintz, Feng Fu \
2025, [[DOI](https://doi.org/10.1063/5.0246332)]

**Defection at First Sight: Learning Partner Selection in Optional Social Dilemmas without Prior Information** \
B. R. Russell, Chin-wing Leung, Paolo Turrini \
2026, [[OpenReview](https://openreview.net/forum?id=yGPJMcNPSI)]

**Scalable Evaluation of Multi-Agent Reinforcement Learning with Melting Pot** \
Joel Z. Leibo, Edgar Duéñez-Guzmán, Alexander Sasha Vezhnevets, John P. Agapiou, Peter Sunehag, Raphael Koster, Jayd Matyas, Charles Beattie, Igor Mordatch, Thore Graepel \
2021, [[arXiv](https://arxiv.org/abs/2107.06857)]

**Melting Pot 2.0** \
John P. Agapiou, Alexander Sasha Vezhnevets, Edgar A. Duéñez-Guzmán, Jayd Matyas, Yiran Mao, Peter Sunehag, Raphael Koster, Udari Madhushani, Kavya Kopparapu, Ramona Comanescu, DJ Strouse, Michael B. Johanson, Sukhdeep Singh, Julia Haas, Igor Mordatch, Dean Mobbs, Joel Z. Leibo \
2022, [[arXiv](https://arxiv.org/abs/2211.13746)]

**Quantifying the Self-Interest Level of Markov Social Dilemmas** \
Richard Willis, Yali Du, Joel Z. Leibo, Michael Luck \
2025, [[arXiv](https://arxiv.org/abs/2501.16138)]


### SSD (Sequential Social Dilemmas)

**Multi-agent Reinforcement Learning in Sequential Social Dilemmas** \
Joel Z. Leibo, Vinicius Zambaldi, Marc Lanctot, Janusz Marecki, Thore Graepel \
2017, [[arXiv](https://arxiv.org/abs/1702.03037)]

**Learning Reciprocity in Complex Sequential Social Dilemmas** \
Tom Eccles, Edward Hughes, János Kramár, Steven Wheelwright, Joel Z. Leibo \
2019, [[arXiv](https://arxiv.org/abs/1903.08082)]

**Inducing Cooperative behaviour in Sequential-Social dilemmas through Multi-Agent Reinforcement Learning using Status-Quo Loss** \
Pinkesh Badjatiya, Mausoom Sarkar, Abhishek Sinha, Siddharth Singh, Nikaash Puri, Jayakumar Subramanian, Balaji Krishnamurthy \
2020, [[arXiv](https://arxiv.org/abs/2001.05458)]

**Exploring the Impact of Tunable Agents in Sequential Social Dilemmas** \
David O'Callaghan, Patrick Mannion \
2021, [[arXiv](https://arxiv.org/abs/2101.11967)]

**LOPT: Learning Optimal Pigovian Tax in Sequential Social Dilemmas** \
Yun Hua, Shang Gao, Wenhao Li, Haosheng Chen, Bo Jin, Xiangfeng Wang, Jun Luo, Hongyuan Zha \
2023, [[arXiv](https://arxiv.org/abs/2305.06227)]

**Environment Complexity and Nash Equilibria in a Sequential Social Dilemma** \
Mustafa Yasir, Andrew Howes, Vasilios Mavroudis, Chris Hicks \
2024, [[arXiv](https://arxiv.org/abs/2408.02148)]

**SocialJax: An Evaluation Suite for Multi-agent Reinforcement Learning in Sequential Social Dilemmas** \
Zihao Guo, Shuqing Shi, Richard Willis, Tristan Tomilin, Joel Z. Leibo, Yali Du \
2025, [[arXiv](https://arxiv.org/abs/2503.14576)]

**Fairness over Equality: Correcting Social Incentives in Asymmetric Sequential Social Dilemmas** \
Alper Demir, Hüseyin Aydın, Kale-ab Abebe Tessera, David Abel, Stefano V. Albrecht \
2026, [[arXiv](https://arxiv.org/abs/2602.15407)]

**Cooperation and Exploitation in LLM Policy Synthesis for Sequential Social Dilemmas** \
Víctor Gallego \
2026, [[arXiv](https://arxiv.org/abs/2603.19453)] [[code](https://github.com/vicgalle/llm-policies-social-dilemmas)]

## Repositories

| Repository | Type | Description |
| --- | --- | --- |
| [google-deepmind/meltingpot](https://github.com/google-deepmind/meltingpot) | Benchmark / Env Suite | Evaluation suite for social interaction scenarios, including SD/SSD-style settings. |
| [cooperativex/SocialJax](https://github.com/cooperativex/SocialJax) | Benchmark / Env Suite | JAX-based SSD environment suite (e.g., Coins, Cleanup, Commons Harvest). |
| [wwxFromTju/deepmind_MAS_enviroment](https://github.com/wwxFromTju/deepmind_MAS_enviroment) | Environment implementation | Classic SSD environment implementations related to early SSD papers (e.g., Gathering/Cleanup-style tasks). |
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
