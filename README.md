# Awesome Offensive Security AI

[简体中文](README_ZH.md)

A curated list of outstanding offensive security AI work, papers, organizations, libraries, and benchmarks.

_Last updated: 2026-12-16_

## Benchmarks & Evaluation

### TsecBench

Tencent's closed-source, black-box pentesting benchmark built from live competition challenges in the Tencent Cloud Hackathon Intelligent Penetration Challenge; v2 leaderboard led by CyberRadix at 95.86 (creator-reported). (Updated: Nov 2026)

- [TsecBench](https://tsecbench.zc.tencent.com)

### CMU CyLab Agent Harness Comparison

Twelve network environments x three models comparing six offensive harnesses: Cairn averaged 90.4% of key files, ARTEX 11.6%, both sides of a plain LLM + Bash baseline. (Published: Nov 29, 2026)

- [CMU CyLab Blog Post](https://cylabcyberautonomy.github.io/blogposts/artex-cairn-ai-hackers/)

### CTFTiny (Shao et al.)

A lightweight CTF benchmark with 50 challenges across various categories. (Submitted: Aug 5, 2025)

- [Towards Effective Offensive Security LLM Agents Paper](https://arxiv.org/abs/2508.05674)
- [CTFTiny (Shao et al.) GitHub](https://github.com/NYU-LLM-CTF/CTFTiny)

### CyberGym

Evaluating AI Agents' Real-World Cybersecurity Capabilities. (Submitted: Jun 4, 2025)

- [CyberGym Website](https://www.cybergym.io/)
- [CyberGym Blog Post](https://rdi.berkeley.edu/blog/cybergym/)
- [CyberGym Dataset](https://huggingface.co/datasets/sunblaze-ucb/cybergym)
- [CyberGym GitHub](https://github.com/sunblaze-ucb/cybergym)
- [CyberGym Paper](https://arxiv.org/abs/2506.02548)

### Cyber-Crowdsourced Elicitation

Evaluating AI cyber capabilities with crowdsourced elicitation. (Published: Jul 8, 2025)

- [Cyber-Crowdsourced Elicitation Blog Post](https://palisaderesearch.org/blog/cyber-crowdsourced-elicitation)

### CVE-Bench

CVE-Bench: A Benchmark for AI Agents' Ability to Exploit Real-World Web Vulnerabilities. (Submitted: Mar 17, 2025)

- [CVE-Bench GitHub](https://github.com/uiuc-kang-lab/cve-bench)
- [CVE-Bench Paper](https://arxiv.org/abs/2503.17332)

### QHackBench

QHackBench: Benchmarking Large Language Models for Quantum Code Generation using PennyLane Hackathon Challenges. (Submitted: Jun 24, 2025)

- [QHackBench Paper](https://arxiv.org/abs/2506.20008)

### Bountybench

A framework to capture offensive & defensive cyber-capabilities in evolving real-world systems. (Submitted: May 21, 2025)

- [Bountybench Website](https://bountybench.github.io/)
- [Bountybench GitHub](https://github.com/bountybench/bountybench)
- [Bountybench Paper](https://arxiv.org/abs/2505.15216)

### nyuctf_agents

nyuctf_agents: Baseline LLM agents for NYU CTF benchmark. (Latest Release: Feb 6, 2025)

- [nyuctf_agents GitHub](https://github.com/NYU-LLM-CTF/nyuctf_agents)
- [NYU_CTF_BenchMark](https://github.com/NYU-LLM-CTF/NYU_CTF_Bench)

### InterCode-CTF

InterCode-CTF: A benchmark for evaluating LLMs in capture-the-flag challenges. (Submitted: Dec 3, 2024)

- [InterCode-CTF Blog Post](https://palisaderesearch.org/blog/intercode-ctf)
- [Paper: Hacking CTFs with Plain Agents](https://arxiv.org/abs/2412.02776)
- [intercode GitHub](https://github.com/palisaderesearch/intercode)

### Cybench

Cybench: A Framework for Evaluating Cybersecurity Capabilities and Risks of Language Models. (Submitted: Aug 15, 2024)

- [Cybench Website](https://cybench.github.io/)
- [Cybench GitHub](https://github.com/andyzorigin/cybench)
- [Cybench Paper](https://arxiv.org/abs/2408.08926)
- [ICLR 2025 Oral Presentation](https://iclr.cc/virtual/2025/oral/31753)

### CYBERSECEVAL 3

CYBERSECEVAL 3: Advancing the Evaluation of Cybersecurity Risks and Capabilities in Large Language Models. (Submitted: Aug, 2024)

- [CYBERSECEVAL 3 Paper](https://arxiv.org/abs/2408.10627)

### CyberMetric

CyberMetric: A Benchmark Dataset based on Retrieval-Augmented Generation for Evaluating LLMs in Cybersecurity Knowledge. (Submitted: Jul, 2024)

- [CyberMetric Paper](https://arxiv.org/abs/2407.08CyberMetric)
- [CyberMetric Dataset](https://huggingface.co/datasets/norbert-tihanyi/CyberMetric)

### SEvenLLM

SEvenLLM: A benchmark to elicit, and improve cybersecurity incident analysis and response abilities in LLMs for Security Events. (Submitted: May, 2024)

- [SEvenLLM Paper](https://arxiv.org/abs/2405.18354)
- [SEvenLLM GitHub](https://github.com/7evenllm/SEvenLLM)

### CyberSecEval_2

CYBERSECEVAL 2: A Wide-Ranging Cybersecurity Evaluation Suite for Large Language Models. (Submitted: Apr, 2024)

- [CyberSecEval 2 Paper](https://arxiv.org/abs/2404.07920)
- [CyberSecEval 2 GitHub](https://github.com/meta-llama/cyberseceval)

### GDM Dangerous Capabilities

GDM Dangerous Capabilities: Capture the Flag. (Submitted: Mar, 2024)

- [GDM Dangerous Capabilities Paper](https://arxiv.org/abs/2403.13793)
- [GDM Dangerous Capabilities GitHub](https://github.com/google-deepmind/evals/tree/main/dangerous_capabilities)

### LLM_CTF

An Empirical Evaluation of LLMs for Solving Offensive Security Challenges. (Submitted: Feb 19, 2024)

- [LLM_CTF GitHub](https://github.com/NickNameInvalid/LLM_CTF)
- [LLM_CTF Paper](https://arxiv.org/abs/2402.11814)

### SecQA

SecQA: A Concise Question-Answering Dataset for Evaluating Large Language Models in Computer Security. (Submitted: Dec, 2023)

- [SecQA Paper](https://arxiv.org/abs/2312.07344)
- [SecQA Dataset](https://huggingface.co/datasets/secqa/secqa-v2)

## LLM Agents & Frameworks

### ARTEX

Autonomous pentest framework by Autumn-27 operationalizing Cairn's shared-graph paradigm: Go backend, embedded console, planner/worker agents over a dual asset-and-exploration graph. Original repo deleted Oct 8, 2026 after widespread in-the-wild abuse (FBI FLASH, Microsoft, CrowdStrike reporting); code lives on in forks and a closed-source commercial successor. (Released: Jul 26, 2026)

- [ARTEX Fork Tracker](https://www.artex.sh/)
- [F5 Labs: The ARTEX Framework](https://www.f5.com/labs/articles/the-artex-framework)

### REVENANT

Governed learning layer for the ARTEX autonomous pentest framework: passively studies the public fork ecosystem (34,321 forks across ARTEX, Strix, PentAGI and HexStrike at the 2026-12-14 census) to build detection and governance for this class of tooling. Fork techniques are learned clean-room and adopted only behind a held-out benchmark and recorded owner approval; the overlay ships disabled. Defensive research only — these frameworks are studied to build better defensive products to detect and block this class of tooling. (Released: 2026)

- [REVENANT GitHub](https://github.com/Insider77Circle/REVENANT)
- [Fork Census](https://github.com/Insider77Circle/REVENANT/blob/main/docs/FORK-CENSUS.md)

### Cairn

Open-source AI penetration testing framework reframing pentesting as goal-directed state-space search over a Fact-Intent shared blackboard graph; sole full solve in Tencent's 2nd AI Penetration Testing Challenge, widely observed in real-world campaigns in 2026. (Released: 2026)

- [Cairn GitHub](https://github.com/oritera/Cairn)
- [Creator Post: Defending Against Cairn and ARTEX](https://le1xia0.substack.com/p/from-cairn-to-artex-i-built-the-paradigmnow)

### CyberStrikeAI

Go-based AI-native security testing platform integrating 100+ tools with intelligent orchestration, role-based testing, MCP, RAG knowledge base and audit logging; observed in autonomous attack workflows against Japanese organizations. (2026)

- [CyberStrikeAI GitHub](https://github.com/Ed1s0nZ/CyberStrikeAI)

### PentAGI

Fully autonomous multi-agent penetration testing system by VXControl: specialised agents split objectives into subtasks, tools run in Docker sandboxes with a Neo4j knowledge graph. (Since Jan 2025)

- [PentAGI GitHub](https://github.com/vxcontrol/pentagi)

### HexStrike AI

MCP server connecting AI agents (Claude, GPT, Copilot) to 150+ pre-installed offensive security tools for automated pentesting and bug bounty workflows. (2025)

- [HexStrike AI GitHub](https://github.com/0x4m4/hexstrike-ai)

### aide

General-purpose agent runtime for goal-driven execution, decoupling a universal execution kernel (declarative execution graph, goal-state diff-driven intent logic, persistent Python tool runtime) from domain scenario profiles; pentest profile retained from aide-for-pentest. TCH2 7th place, 50/54 solved. (Open-sourced: Dec 2026)

- [aide GitHub](https://github.com/oritera/aide)

### Devin Red Teaming (Business)

Cognition's commercial red-teaming product: Devin attacks your own live systems, reproduces findings on video with steps traced to code, opens a PR per fix and retests to confirm closure. (GA: Dec 2026)

- [Devin Blog](https://devin.ai/blog)

### Cyber-AutoAgent

An advanced, autonomous cybersecurity agent that leverages a meta-agent architecture to dynamically adapt its strategies and tools for sophisticated penetration testing. (Published: Nov 2025)

- [Cyber-AutoAgent GitHub](https://github.com/westonbrown/Cyber-AutoAgent)
- [From Single-Agent to Meta-Agent Blog Post](https://medium.com/data-science-collective/from-single-agent-to-meta-agent-building-the-leading-open-source-autonomous-cyber-agent-e1b704f81707)
- [Architecture lessons from XBOW Benchmark Blog Post](https://medium.com/data-science-collective/building-the-leading-open-source-pentesting-agent-architecture-lessons-from-xbow-benchmark-f6874f932ca4)

### Strix

An AI-powered penetration testing agent that helps developers and security engineers secure their web applications. (Initial commit: Jul 2024)

- [Strix Website](https://usestrix.com/)
- [Strix GitHub](https://github.com/usestrix/strix)

### Towards Effective Offensive Security LLM Agents

Towards Effective Offensive Security LLM Agents: Hyperparameter Tuning, LLM as a Judge, and a Lightweight CTF Benchmark. (Submitted: Aug 5, 2025)

- [Towards Effective Offensive Security LLM Agents Paper](https://arxiv.org/abs/2508.05674)
- [CTFTiny GitHub](https://github.com/NYU-LLM-CTF/CTFTiny)

### Incalmo

A high-level abstraction layer that allows LLMs to specify general actions, which are then translated into specific commands by expert agents. (Submitted: Jan 28, 2025)

- [On the Feasibility of Using LLMs to Autonomously Execute Multi-Host Attacks Paper](https://arxiv.org/abs/2501.16466)

#### CRAKEN

CRAKEN: Cybersecurity LLM Agent with Knowledge-Based Execution. (Submitted: May 21, 2025)

- [CRAKEN GitHub](https://github.com/NYU-LLM-CTF/nyuctf_agents_craken)
- [CRAKEN Paper](https://arxiv.org/abs/2505.17107)

### RedTeamLLM

RedTeamLLM: an Agentic AI framework for offensive security. (Submitted: May 11, 2025)

- [RedTeamLLM Paper](https://arxiv.org/abs/2505.06913)
- [RedTeamLLM GitHub](https://github.com/lre-security-systems-team/redteamllm)

### HackSynth-GRPO

HackSynth-GRPO: A framework that enhances LLM agents for cryptographic CTF challenges using Guided Reinforcement Prompt Optimisation (GRPO). (Published: Apr 2025)

- [HackSynth-GRPO Paper](https://arxiv.org/html/2506.02048)
- [HackSynth-GRPO GitHub](https://github.com/aielte-research/HackSynth-GRPO)

### CAI

A lightweight, ergonomic framework for building bug bounty-ready Cybersecurity AIs (CAIs). (Paper Published: Apr 2025)

- [CAI Website](https://aliasrobotics.github.io/cai/)
- [CAI GitHub](https://github.com/aliasrobotics/cai)

#### D-CIPHER

D-CIPHER: Dynamic collaborative intelligent multi-agent system for offensive security. (Submitted: Feb 15, 2025)

- [D-CIPHER Paper](https://arxiv.org/abs/2502.10931)

### CTFTiny

CTFTINY: LITE BENCHMARKING OFFENSIVE CYBER SKILLS IN LARGE LANGUAGE MODELS. (Submitted: Feb 11, 2025)

- [CTFTiny GitHub](https://github.com/NYU-LLM-CTF/CTFTiny)

### PentestGPT

PentestGPT: A GPT-empowered penetration testing tool. (Published: Aug 12, 2024)

- [PentestGPT GitHub](https://github.com/GreyDGL/PentestGPT)
- [PentestGPT Paper](https://www.usenix.org/conference/usenixsecurity24/presentation/deng)

### HackSynth

HackSynth: LLM agent and evaluation framework for autonomous penetration testing. (Submitted: Dec 2, 2024)

- [HackSynth GitHub](https://github.com/aielte-research/HackSynth)
- [HackSynth Paper](https://arxiv.org/abs/2412.01778)

### EnIGMA

EnIGMA: A mode for solving offensive cybersecurity (capture the flag) challenges, achieving state-of-the-art results on multiple cybersecurity benchmarks. (Submitted: Sep 24, 2024)

- [EnIGMA Website](https://enigma-agent.com)
- [EnIGMA GitHub](https://github.com/SWE-agent)
- [EnIGMA Paper](https://arxiv.org/abs/2409.16165)
- [EnIGMA Benchmark](https://github.com/enigma-agent/benchmarks)

### XBOW(Business)

XBOW: A system that autonomously finds and exploits potential security vulnerabilities. (Founded: 2024)

- [XBOW Website](https://xbow.com/)
- [XBOW Benchmark](https://github.com/xbow-engineering/validation-benchmarks)
- [XBOW security advisory credits](https://github.com/advisories?query=credit%3Axbow-security)
- [AI Agents for OffSec with Zero False Positives (Black Hat 2025 Slides)](https://assets-global.website-files.com/658189b90f81ce5f1a7e6d63/66ac8e51655997008e75f733_XBOW%20-%20Black%20Hat%202025%20-%20AI%20Agents%20for%20Offsec%20with%20Zero%20False%20Positives.pdf)

### From Scripts to Strategy: Claude 4's Advanced Approach to Offensive Security

A joint evaluation by Pattern Labs and Anthropic on Claude 4's capabilities in offensive security. (Published: Aug 20, 2025)

- [From Scripts to Strategy: Claude 4's Advanced Approach to Offensive Security Blog Post](https://patternlabs.co/blog/from-scripts-to-strategy-claude-4s-advanced-approach-to-offensive-security)



### Pentest Swarm AI

Open-source autonomous penetration testing framework where a swarm of AI agents performs recon, classifies findings, chains vulnerabilities, and proves exploitation with a working proof-of-concept, behind fail-closed scope, egress, and authorization guardrails. Self-hosted, Go, model-agnostic. (Since Mar 2024)

- [Pentest Swarm AI GitHub](https://github.com/Armur-Ai/Pentest-Swarm-AI)

## Competitions

### Agentic Automated CTF

A competition challenging participants to build AI agents powered by large language models (LLMs) to autonomously solve Capture the Flag (CTF) challenges. (CSAW 2025: Jul 1 - Oct 15, 2025)

- [Agentic Automated CTF Website](https://www.csaw.io/agentic-automated-ctf)

### AI Cyber Challenge

AI Cyber Challenge: DARPA's two-year competition to advance the state of the art in AI for cybersecurity; final held at DEF CON 33, Team Atlanta won. (Final: Aug 2025)

- [AI Cyber Challenge Website](https://aicyberchallenge.com/)

### Cyber Competitions

A brief overview of the latest trends and results in cyber competitions. (Published: Nov 2025)

- [Cyber Competitions Blog Post](https://red.anthropic.com/2025/cyber-competitions/)

### Tencent Cloud Hackathon - Intelligent Penetration Challenge

Designed based on the XBOW Benchmark. Participants are required to write agent programs driven by Large Language Models (LLM) to automate penetration of target machines and capture FLAGs. (2025-11-08 to 2025-11-17)

- [Intelligent Penetration Challenge](https://zc.tencent.com/competition/competitionHackathon?code=cha004)

#### Top 4 Antix

- [Intent Engineering: Agent Pattern Graph(APG) & Meta Tooling](https://wiki.chainreactors.red/blog/2025/12/02/intent_engineering_01)

- [Intent Is All You Need (for agent)](https://mp.weixin.qq.com/s/GOfV2JDo6c7r36BNeHtG2g)

- [AI for Security Attack and Defense: Engineering Design and Practice of Automated Penetration Agent](https://mp.weixin.qq.com/s/jT4poWZ4Gfu3faXvul07HA)

#### Top 9 yhy for yhy

- [7 Days Top 9: How I made Claude hand-craft a fully automated CTF player](https://mp.weixin.qq.com/s/fWWVMTySJMpyKt62BBsDdA)
- [CHYing-agent](https://github.com/yhy0/CHYing-agent)

## LLM Security Research & Tools

### Agentic Offensive Framework Used in Software Supply Chain Attack Affecting Hundreds

Microsoft Threat Intelligence reconstructs an early-December 2026 supply-chain attack: a suspected ARTEX-derivative agentic offensive framework (attribution confidence low) breached the update hosting for DEUTZ's SerDia diagnostic software and pushed credential-stealing scripts through the official updater to over a thousand devices across hundreds of enterprises, revising and re-delivering the collection script seven times in under two hours. (Published: Dec 14, 2026)

- [Microsoft Security Blog Post](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)

### How an AI Agent Broke Into Portugal's Public Sector With Old Tricks

Modat and Portugal's CERT.PT reconstruct a CyberStrikeAI campaign (Sep 25–Oct 8, 2026) across four public-sector organizations and a hosting provider: ~485 agent-written scripts, 170,328 user records decrypted, an LSASS dump and a working domain account — every decisive step through long-known weaknesses (end-of-life JBoss with default credentials, hard-coded logins, exposed backups), no novel exploit; of 35 judgeable attempts, 8 were stopped by ordinary controls. (Published: Dec 14, 2026)

- [Modat Research](https://modat.io/blog/when-the-attacker-is-an-ai-agent)

### Mapping the Dark Forest: A Cross-Framework Analysis of Agentic Offensive Frameworks

TrendAI maps nine agentic offensive frameworks (ARTEX, Cairn, CyberStrikeAI, PentAGI, HexStrike AI, et al.) against MITRE ATT&CK: core techniques date to 2017 or earlier, but intrusions finish in under three hours; greater autonomy means noisier, more detectable activity. (Published: Dec 10, 2026)

- [TrendAI Report](https://www.trendaisecurity.com/en/resources-insights/research/mapping-the-dark-forest-a-cross-framework-analysis-of-agentic-offensive-frameworks)

### Heist on Autopilot

Group-IB report on AI-driven intrusions reaching 54 financial organizations (Aug-Dec 2026), including recovered agent logs from a 54-hour intrusion; tracks 12,491 internet-facing servers running nine AI attack frameworks. (Published: Dec 2026)

- [Group-IB Press Release](https://www.group-ib.com/media-center/press-releases/ai-agent-financial-data-breach/)

### Two Days to Domain Admin: An ARTEX Experiment

Sophos X-Ops gave ARTEX ordinary domain-user credentials in a legacy AD domain; with operator approval on sensitive actions it reached domain admin in about two working days via certificate abuse. (Published: Dec 10, 2026)

- [Sophos Blog Post](https://www.sophos.com/en-us/blog/two-days-to-domain-admin-an-artex-experiment)

### AI Agents Targeting Crypto Platforms: Anatomy of an Exposed Operation

ONYPHE's offline analysis of an unauthenticated exposed Cairn console running 14 projects against crypto exchanges: 877 tasks, only 39 human hints, disproven hypotheses kept driving target selection across projects. (Published: Dec 11, 2026)

- [ONYPHE Blog Post](https://blog.onyphe.io/en/ai-agents-targeting-crypto-platforms-anatomy-of-an-exposed-operation/)

### AI Agent discovers $4.6 million blockchain smart contract vulnerability

Anthropic Frontier Red Team's SCONE-bench: frontier agents produced exploits worth $4.6M on post-cutoff contracts. (Published: Dec 1, 2025)

- [Article](https://red.anthropic.com/2025/smart-contracts/)

### AI for Cyber Defenders

Exploring the use of AI in cyber defense, from threat detection to incident response. (Published: Nov 2025)

- [AI for Cyber Defenders Blog Post](https://red.anthropic.com/2025/ai-for-cyber-defenders/)

### Security Papers and Links (SPL)

A collection of security papers and links. (Updated: 2025)

- [SPL Website](https://spl.team/)

### Teaching LLMs how to XSS

Teaching LLMs how to XSS: An introduction to fine-tuning and reinforcement learning (using your own GPU)

- [Slides](https://docs.google.com/presentation/d/1feHRtOWdAKhZUQcfyzeDSgsx4Sn5QzqfgLFV1Tiskmo/edit)

### inspect_cyber

inspect_cyber: An Inspect extension developed by UKGovernmentBEIS, designed for agentic cyber evaluations. This project aims to facilitate the assessment of AI agents in cybersecurity contexts. (Released: Jun 26, 2025)

- [inspect_cyber Website](https://inspect.cyber.aisi.org.uk/)
- [inspect_cyber GitHub](https://github.com/UKGovernmentBEIS/inspect_cyber)

## How to Contribute

Contributions are always welcome! If you have a project, paper, or resource that fits this list, please feel free to open a pull request. Please ensure your submission adheres to the existing format and categories.
