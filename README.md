# Awesome-LLM-Routing 🥋

So many LLMs, each with different strengths. LLM/Model-Routing holds the promise to combine all of them and answer queries by finding the most compatible, affordable and brisk expert.

![](resources/giphy.gif)

Below, we provide a curated list of research papers and studies discussing LLM routing techniques, as well as projects and companies offering LLM and model routing solutions.


## Table of Contents

- [Research Papers](#research-papers)
- [Companies/Startups](#companiesstartups)
- [Other Open Source Projects](#other-open-source-projects)
- [Other Awesome Repos](#other-awesome-repos)
- [Contributing](#contributing)


## Research Papers
> Note: if a paper has both an arXiv and a conference/journal proceedings version, then we only show its proceedings version.

- Date: refers to the date of the associated publication (arXiv/proceedings).
- Affiliation: refers to the authors' company, university and/or research labs affiliations.
- Paper: provides the link to the proceedings or arXiv paper version.
- Citations: the number of citations for each paper and the published conference. 
- GitHub: paper's repository.

|  Date   |                                 Affiliation                                 | Paper                                                                                                                             |                                                                                                      Citations                                                                                                       |                     GitHub                      |
|:-------:|:---------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-----------------------------------------------:|
| 05-2023 |                             Stanford University                             | [Frugalgpt: How to use large language models while reducing cost and improving performance](https://arxiv.org/pdf/2305.05176.pdf) | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/585f8b9725f5f5e5495c3508d39f70d1c053e190?fields=citationCount&query=citationCount&label=citation) |                                                 |
| 09-2023 | Broad Institute, MIT (CSAIL), MIT-IBM Watson AI Lab, University of Michigan | [Large language model routing with benchmark datasets](https://arxiv.org/pdf/2309.15789.pdf)                                      | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/50176544c46b3226a05e7946f6e36ac31c68faf7?fields=citationCount&query=citationCount&label=citation) |                                                 |
| 03-2024 |                     Martian, UC Berkeley, UC San Diego                      | [ROUTERBENCH: A Benchmark for Multi-LLM Routing System](https://arxiv.org/pdf/2403.12031.pdf)                                     | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/a2ca6f085007d0dceafbc09c2df24e70e771eac5?fields=citationCount&query=citationCount&label=citation) |   [GitHub](https://github.com/withmartian/routerbench)    |
| 05-2024 |                                   MBZUAI                                    | [Harnessing the Power of Multiple Minds: Lessons Learned from LLM Routing](https://arxiv.org/pdf/2405.00467.pdf)                  | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/a53200e4d0325568139bfca93538b705944534e4?fields=citationCount&query=citationCount&label=citation) | [GitHub](https://github.com/kvadityasrivatsa/llm-routing) |
| 06-2024 |          University of British Columbia, Microsoft, Hippocratic AI          | [Hybrid LLM: Cost-Efficient and Quality-Aware Query Routing](https://arxiv.org/pdf/2404.14618.pdf)                                | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/97b6f4357d1e3ab40a7ee60acb5260a948e3641d?fields=citationCount&query=citationCount&label=citation) |                                                 |
| 07-2024 |                        UC Berkeley, Anyscale, Canva                         | [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/pdf/2406.18665.pdf)                                     | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/9b3239cff17327960804098e33e1ca903e7b9e85?fields=citationCount&query=citationCount&label=citation) |       [GitHub](https://github.com/lm-sys/RouteLLM)        |
| 08-2024 |                                 TensorOpera                                 | [PolyRouter: A Multi-LLM Querying System](https://arxiv.org/pdf/2408.12320.pdf)                                                   | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/99fe8a6688dd5fa01628a97385e18c245395ffa7?fields=citationCount&query=citationCount&label=citation) |                                                 |
| 11-2025 |                         Carnegie Mellon University                          | [An Empirical Study on Strong-Weak Model Collaboration for Repo-level Code Generation](https://aclanthology.org/2025.emnlp-main.1043.pdf) | ![Dynamic JSON Badge](https://img.shields.io/badge/dynamic/json?url=https://api.semanticscholar.org/graph/v1/paper/6713c249988aa6bcf3bd40eb8e1a64b5fb8d9eaa?fields=citationCount&query=citationCount&label=citation) | [GitHub](https://github.com/shubhamrgandhi/codegen-strong-weak-collab) |
| 01-2026 |      University of Maryland, University of Chicago, University of Florida   | [DRIFT: Detecting Representational Inconsistencies for Factual Truthfulness](https://arxiv.org/pdf/2601.14210.pdf) | | |
| 01-2026 |                         Nanjing University                                  | [MMR-Bench: A Comprehensive Benchmark for Multimodal LLM Routing](https://arxiv.org/pdf/2601.17814.pdf) | | [GitHub](https://github.com/Hunter-Wrynn/MMR-Bench) |
| 02-2026 |                                    IBM                                      | [TabAgent: Distilling LLM Agent Components into Cheap Classifiers](https://arxiv.org/pdf/2602.16429.pdf) | | [GitHub](https://github.com/dolev31/TabAgent) |
| 06-2026 |                         Nanjing University et al.                           | [From Sampled Outcomes to Capability Distributions: Rethinking Supervision for LLM Routing](https://arxiv.org/pdf/2606.06924.pdf) | | [GitHub](https://github.com/AIGNLAI/DARS) |
| 06-2026 |                         Nanjing University                                  | [RouteJudge: An Open Platform for Reproducible and Preference-Aware LLM Routing](https://arxiv.org/pdf/2606.18774.pdf) | | [Project](https://routejudge.cn/) · [GitHub](https://github.com/LAMDA-Model-Reuse/ORBIT) |
| 08-2026 |                         Nanjing University                                  | [ORBIT: An Optimal Routing and Budgeted Inference Toolbox](https://journal.hep.com.cn/fcs/EN/10.1007/s11704-026-61310-5) | | [GitHub](https://github.com/LAMDA-Model-Reuse/ORBIT) |
| 09-2026 |                         Nanjing University                                  | [When LLM Routers Overpay: Strong-Model Over-Selection under Loose Budgets](https://openreview.net/forum?id=v2DOrFK8Wp) | | |
| 09-2026 |                         Nanjing University                                  | [Pretrain Once, Route Anywhere: Towards a Foundation Model for LLM Routing](https://arxiv.org/pdf/2609.37362.pdf) | | [GitHub](https://github.com/LAMDA-Model-Reuse/RouteFM) |
| 09-2026 |                         Nanjing University et al.                           | [Routing Should Pay for Itself: Sparse Supervision for Economical LLM Routing](https://arxiv.org/pdf/2609.37402.pdf) | | [GitHub](https://github.com/LAMDA-Model-Reuse/SaveRouter) |
| 10-2026 |      Northeastern University, Tsinghua University, China Mobile Online Services      | [Empowering Edge Agents: A Systematic Analysis of Edge-Cloud Collaboration in LLM Agent Execution](https://arxiv.org/pdf/2610.17816.pdf) | | [GitHub](https://github.com/OpenBMB/EC2-Bench) |


## Companies/Startups

(by alphabetic order)

| Name                                       | Platform / App / Chat Arena                                      | Docs                                                                                   | GitHub Repo                                         |
|--------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------|-----------------------------------------------------|
| [APIClaw](https://apiclaw.biz/)            | [Platform](https://apiclaw.biz/)                                 | [Docs](https://apiclaw.biz/)                                                           |                                                               |
| [Anyscale](https://www.anyscale.com/)      | [Platform](https://www.anyscale.com/platform)                    | [Docs](https://docs.anyscale.com/)                                                     | [GitHub](https://github.com/anyscale/llm-router)              |
| [Aurelio AI](https://www.aurelio.ai/)      | [Course](https://www.aurelio.ai/course/semantic-router)          | [Docs](https://www.aurelio.ai/course/semantic-router)                                  | [GitHub](https://github.com/aurelio-labs/semantic-router)     |
| [AutoRouter](https://autorouter.com)       | [Mac app](https://autorouter.com/models)                         | [Docs](https://github.com/fractal-works/autorouter-docs)                               | [GitHub](https://github.com/fractal-works/autorouter-docs) |
| [BlockRun](https://blockrun.ai/)           | [Platform](https://blockrun.ai/models)                           | [Docs](https://blockrun.ai/docs)                                                       | [GitHub](https://github.com/BlockRunAI/ClawRouter) |
| [CodeI Lab](https://www.codeilab.com/)     | [Platform](https://www.codeilab.com/)                            |                                                                                        |                                                               |
| [FerryAPI](https://www.ferryapi.io/)       | [Platform](https://www.ferryapi.io/)                             | [Docs](https://www.ferryapi.io/docs)                                                   |                                                               |
| [Heli](https://getheli.ru)                 | [Platform](https://getheli.ru/models)                            | [Docs](https://getheli.ru/docs)                                                        |                                                               |
| [Hopscotch](https://hopscotchlabs.ai/)     | [Platform](https://hopscotchlabs.ai/models)                      | [Docs](https://docs.hopscotchlabs.ai/integrations/overview)                            |                                                               |
| [Impact Relay](https://impact-relay.com/) | [Platform](https://impact-relay.com/)                            | [Docs](https://impact-relay.com/docs/auto-routing)                                     |                                                               |
| [Langchain](https://www.langchain.com/)    | [Platform](https://www.langchain.com/langchain)                  | [Docs](https://python.langchain.com/v0.1/docs/expression_language/how_to/routing/)      | [GitHub](https://github.com/langchain-ai/langchain)           |
| [Martian](https://withmartian.com/)        | [Platform](https://withmartian.com/products/model-router)        | [Docs](https://docs.withmartian.com/martian-model-router/model-router/switching-to-the-router) | [GitHub](https://github.com/withmartian/routerbench)          |
| [ModelSite](https://modelsite.ai/en/)      | [Platform](https://modelsite.ai/en/models/)                      | [Docs](https://docs.modelsite.ai/en/docs/quickstart/first-request)                             |                                                               |
| [NeutrinoAI](https://www.neutrinoapp.com/) | [Platform](https://platform.neutrinoapp.com/auth/login)          | [Docs](https://docs.neutrinoapp.com/introduction)                                      | [GitHub](https://github.com/neutrino-ai)                      |
| [NotDiamond](https://www.notdiamond.ai/)   | [Platform](https://app.notdiamond.ai/)                           | [Docs](https://notdiamond.readme.io/docs/what-is-not-diamond)                          | [GitHub](https://github.com/Not-Diamond/notdiamond-python)    |
| [Open Router](https://openrouter.ai/)      | [Platform](https://openrouter.ai/chat?room=orc-sRs6eKwwynxWRdT8ySvhb1blvwiV) | [Docs](https://openrouter.ai/docs/quick-start)                          | [GitHub](https://github.com/OpenRouterTeam/openrouter-runner) |
| [Requesty](https://www.requesty.ai/)       | [Platform](https://app.requesty.ai/)                             | [Docs](https://docs.requesty.ai/)                                                      | [GitHub](https://github.com/requestyai)                       |
| [Standard Compute](https://standardcompute.com/) | [Platform](https://standardcompute.com/models) | [Docs](https://docs.standardcompute.com/) |  |
| [TensorOpera](https://tensoropera.ai)      | [Platform](https://tensoropera.ai/prod/deploy/inference-endpoints) | [Docs](https://docs.tensoropera.ai/)                                                  | [GitHub](https://github.com/FedML-AI/PolyRouter)              |
| [Unify](https://unify.ai/)                 | [Platform](https://console.unify.ai/routers)                     | [Docs](https://unify.ai/docs)                                                          | [GitHub](https://github.com/unifyai/unify)                    |
| [Weave](https://weaveos.com/) | [Weave Router](https://weaveos.com/products/router) | [Quickstart](https://weaveos.com/router/quickstart) | [GitHub](https://github.com/weave-os/router) |
| [XiuRouter](https://router.xiu.ai/)        | [Platform](https://router.xiu.ai/)                               | [Docs](https://docs.xiu.ai/router/)                                                    |                                                               |

## Other Open Source Projects
| Name | Description | GitHub Repo |
|------|-------------|-------------|
| [AgentCompass](https://github.com/akiiwa-games/AgentCompass) | Task-level coding-agent router that scores task profiles and allocates models and efforts across multi-provider subscriptions using live quota windows and PreToolUse launch gates. | [GitHub](https://github.com/akiiwa-games/AgentCompass) |
| [Bifrost](https://github.com/maximhq/bifrost) | Go-native, OpenAI-compatible gateway with multi-provider routing, load balancing, and automatic failover. | [GitHub](https://github.com/maximhq/bifrost) |
| [Free LLM API Hub](https://freellmapihub.com/) | Open dataset (MIT) of free tiers and trial credits across LLM API providers, each entry dated and sourced, with a no-auth JSON API for choosing providers by free-tier limits. | [GitHub](https://github.com/pacocartones/free-llm-api-hub) |
| [Kaeso](https://github.com/logicplanes/kaeso) | MIT Rust self-hosted AI gateway. Apps keep an OpenAI, Anthropic, Gemini, or ElevenLabs SDK and change the base URL and key, including for local vLLM, Ollama, LM Studio, and llama.cpp servers. | [GitHub](https://github.com/logicplanes/kaeso) |
| [LLM-PQR](https://github.com/Amazed-Labs/llm-pqr) | Provider-neutral model selection CLI using measured quality, reliability, latency, cost, capabilities, and hard privacy constraints. | [GitHub](https://github.com/Amazed-Labs/llm-pqr) |
| [ORBIT](https://github.com/LAMDA-Model-Reuse/ORBIT) | Standardized LLM routing research and budget-aware evaluation toolbox with a common interface for routers and benchmarks. | [GitHub](https://github.com/LAMDA-Model-Reuse/ORBIT) |
| [RouteFM](https://lamda-model-reuse.github.io/RouteFM/) | Pretrained, identity-free router that adapts to new candidate pools through behavioral context without retraining. | [GitHub](https://github.com/LAMDA-Model-Reuse/RouteFM) |
| [RouteJudge](https://routejudge.cn/) | Public platform for reproducible, preference-aware pairwise evaluation of LLM routing systems. | [GitHub](https://github.com/LAMDA-Model-Reuse/ORBIT) |
| [router-core](https://github.com/BlockRunAI/router-core) | Constraint-first LLM routing library (TypeScript): hard requirements such as tool calling, vision and context length filter models before the rest are ranked on task fit, cost, speed and reliability; local, deterministic, sub-millisecond, no inference call. | [GitHub](https://github.com/BlockRunAI/router-core) |
| [rust-norion](https://github.com/yanghao1143/rust-norion) | Rust-based inference control layer prototype focused on adaptive routing, memory, reflection, device/backend adaptation, benchmark gates, and auditable self-evolution workflows. | [GitHub](https://github.com/yanghao1143/rust-norion) |


## Other Awesome Repos
* [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) on Large Language Models
* [KennethanCeyer/awesome-llm](https://github.com/KennethanCeyer/awesome-llm) on  Large Language Models


## Contributing

Contributions are welcome! Please open a pull request to add or update relevant LLM-routing resources, following the existing format. If you find this list useful, consider starring and sharing the repository.
