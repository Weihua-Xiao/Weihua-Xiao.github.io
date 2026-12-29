---
layout: archive
title: "EvoEDA: Evolving EDA Algorithms and Automating Chip Design Flows"
title_link: "https://github.com/EvoEDA"
permalink: /evoeda/
author_profile: true
---

<a href="https://github.com/EvoEDA"><img src="{{ '/images/evoeda-logo.png' | relative_url }}" alt="EvoEDA logo: a circuit double helix inside a microchip" width="160" height="160"></a>

> **Evolving EDA algorithms. Automating chip design flows.**

EvoEDA explores how large language model (LLM) agents can improve electronic design automation (EDA), from individual algorithms to complete chip design flows. Our goal is to make EDA tools and flows adapt to target applications, using feedback from implemented designs to improve power, performance, and area (PPA).

[Explore EvoEDA on GitHub](https://github.com/EvoEDA)

Funding & Support
======

EvoEDA and its projects have received support through two research grant programs in 2026:

- **Google Cloud Research Credits Program — $5,000:** awarded to **CoEvoP&R**, EvoEDA's placement project.
- **Lambda Research Grant Program — $500:** awarded to **EvoEDA**.

We thank Google Cloud and Lambda for supporting our research.

Two Complementary Research Directions
======

- **EDA-tool level:** evolve the proxies and objective functions that guide candidate selection and optimization within EDA tools, using downstream implementation results as feedback.
- **EDA-flow level:** coordinate specialized tool agents to configure, connect, and debug the stages of a chip design flow.

Our Work Across the EDA Flow
======

| EDA stage | Our work | Focus |
| --- | --- | --- |
| High-level synthesis | [**CoEvoA²SBM**](https://github.com/EvoEDA/CoEvoA2SBM) | Application-specific high-level synthesis for simulated bifurcation machines. |
| Logic synthesis / Technology mapping | [**EvoPhyLog-Map**](https://github.com/EvoEDA/EvoPhyLog-Map) | Logic synthesis and technology mapping. Further details coming soon. |
| Placement | [**CoEvoP&R**](https://github.com/EvoEDA/CoEvoP-R) | Evolve placement objective functions with routing feedback to guide placement optimization. |
| Routing | Coming soon | Agent-driven routing optimization. |
| Verification | Coming soon | Agent-assisted hardware verification. |

### CoEvoA²SBM

[**CoEvoA²SBM**](https://github.com/EvoEDA/CoEvoA2SBM) explores agent-driven algorithm–hardware co-evolution for simulated bifurcation machines. Implementation feedback guides the evolution of program code and RTL designs for the target platform.

### CoEvoP&R

[**CoEvoP&R**](https://github.com/EvoEDA/CoEvoP-R) evolves differentiable placement objectives, integrates them into DREAMPlace, and evaluates selected placements with ChiPBench and OpenROAD. Post-route results feed back into subsequent evolution, connecting placement decisions to downstream design quality.

### EvoPhyLog-Map

[**EvoPhyLog-Map**](https://github.com/EvoEDA/EvoPhyLog-Map) is our project in logic synthesis and technology mapping. Further details are coming soon.

Toward Automated EDA Flows
======

Beyond individual tools, we are working toward an EDA flow with one specialized agent per tool and a global orchestrator. The orchestrator summarizes downstream results, guides configuration choices, and traces failures back to the responsible stage so that tool agents can repair them.

The aim is to connect local optimization decisions with final implementation quality across the RTL-to-layout flow.

Core Team and Contact
======

Our current core team members are:

- **Weihua Xiao** — [weihuax6@gmail.com](mailto:weihuax6@gmail.com)
- **Ruogu Chen** — [ruogu@ualberta.ca](mailto:ruogu@ualberta.ca)

If you have questions about EvoEDA or are interested in research collaboration, we welcome you to contact either of us by email. Questions, issues, and contributions are also welcome in the corresponding project repositories.
