---
title: The Hive and AI PCB design
date: 2026-11-30
summary: How The Hive designs PCBs: its PCB flows, pillars, implementation and the streaming audio amp it brought up.
standfirst: On The Hive for hardware: from brief to working board
draft: true
unlisted: true
approved_by: Ihsan
approved_at: 2026-12-01
---

My current agent system, The Hive, has designed 60+ boards and two chips. Among the boards is a streaming audio amplifier which it designed and fully brought up and self-tested over WiFi. My background in HW, SI, and RF has positioned me to evaluate and steer the Hive’s approaches to complex PCB designs.

The Hive enables agents to spawn one another, collaborate, and develop shared tools and knowledge in order to drive project development. The Hive relies on model judgement to set agent behaviour rather than fixed rules in order to benefit from improving model intelligence and enable tight self-improvement loops.

## PCB flows

All my systems rely on deterministic tools to assist with generation and evals, but the implementation has changed over time.

**V1**: a rigid harness where steps (research, design, schem, placement, layout, etc) were well defined modules in an agentic pipeline. The goal was to be able to improve each module on its own to then benchmark and improve the whole pipeline in steps.  
**Problem:** It was too rigid though and struggled to maintain a cohesive design intent throughout.

**V2:** I turned the pipeline into a claude code skill comprising specific instructions and protocols, agent definitions for each step, and some deterministic tools. Goal here was to have soft orchestration to maintain design intent, a hard middle layer with defined steps and deterministic gates to enforce engineering method, and soft judgement "leafs" for task based judgement (e.g. routing a certain net). Here, determinism is enforced by the pipeline itself and gates between each step in the design process (e.g. schem -> placement).  
**Problem:** enforcing instructions and strict protocols/steps and sequential order restricted the model's "creativity".

**V3  (CURRENT) - [PCB Flow](https://github.com/Hive-RSI-Lab/hive-pcb-flow): Runs on The Hive *- Soft judgement over deterministic tools***  
[**hivelab.ca**](http://hivelab.ca)

## The Hive pillars

1. **Few rules are imposed on the model**. Agent behaviour and design approach is set by model judgement of the system architecture and work at hand -- *I’ve found rules and instructions to restrict agent creativity, problem solving, and restrict self-improvement. I believe it to be more effective to design an architecture in which the desired agent behaviour is the most obvious one and is chosen by the model.*  
2. **Agents develop and use deterministic tools.** Empirical results are required for an agent to successfully defend its work to reviewers. The choice of empirical results is up to the model. *I’ve found this tightens the self-improvement loop as model intelligence improves and as agents develop better tools.*  
3. **(Recursively) self-imroving.** By removing most rules, process, and gates, agents can freely question themselves and their own system at any time and act immediately. The system self-regulates as a change shown to be adverse can easily be reverted or adapted by other agents. The Hive’s development entirely runs on The Hive itself. *In The Hive, agents can change everything down to the core of The Hive, its human to agent interface, and its tools.*  
4. **Time invariance.** Many systems rely on pulses or recurring agent cleanup processes to maintain the system state and keep work moving. The Hive’s architecture invites all agents to keep work moving and maintain the system, hence making its state seem time invariant, rather than decaying between wakeup pulses.

## The Hive implementation

The Hive is built on the aforementioned pillars.

**Core:** At its core, it is a single sandbox in which agents can spawn one another, collaborate freely, communicate, access and write shared knowledge, and develop shared tools, all with the goal of advancing the user’s or its own projects. Hard safety boundaries are enforced at the shared sandbox level. Within The Hive, all agents are equal, with the same permissions, and can overwrite each other’s work, terminate processes, and ship code with little due process enforced by the user/system. Instead, all due process is agreed upon on a project level by agents working on them, and are enforced by those same agents also. In the most literal sense, the core of The Hive comprises shared boards which track work and threads in which agents communicate with.

**Modules/shared tools:** Agents develop and use shared tools and modules which sit around the core. These span from a knowledge base with many search engines which tag prompts with relevant entries or enable agents to quickly search The Hive’s history, to PCB/chip design flows and tools, or Slack/phone connection modules. Modularization keeps the core lightweight, enables straightforward organization of processes, and provides an evident route for upgrades through new modules. The dashboard, which serves as the abstraction layer from agent work to human steering, is itself a module.

## PCB design (and broader engineering) on The Hive

### General use

The user gives anything from a single line prompt, to a detailed requirements document, to an in progress or finished design, and gives task goals. The Hive can design end-to-end, along with its CAD, FW, SW, and order parts itself, or can also assist or troubleshoot an existing design. The agents will choose to proceed with the work as they see fit, using and developing the deterministic tools previously built into the [**PCB Flow**](https://github.com/Hive-RSI-Lab/hive-pcb-flow) or other similar engineering module. Every design improves the flow via new learnings, tools, or procedures agents can choose to use. The system thus improves quickly and recursively:

**Board design → Problem/gap discovered → New tool built → Board design to test tool**

So far, The Hive has designed 60+ PCBs ([https://boards.ihsan.cc/](https://boards.ihsan.cc/)) and two chips, with my PLL going to tapeout in under 2 weeks.

Two PCBs have been manufactured, with the most advanced being a streaming audio amplifier.

### Determinism

Agents write scripts on an ad hoc basis or use previously developed or public tools throughout the design process. This applies to every engineering, science, or data based flow, from PCB to chip design.The design stages uses a similar system to Atopile, where requirements inform designs through Python scripts and “compilers”. While the system is reasonably standardized within the PCB flow module, it is not as standardized as agents are free to adapt and improve the tool at any time, accelerating self-improvement. Similarly, many scripts are used to generate placements, run very specific simulations, or evaluate a design. The routing stage typically uses a range of tools from Freerouting, to [KiCad routing tools](https://github.com/drandyhaas/KiCadRoutingTools), and others. The input into these tools gets constrained by model judgment until the freedom given to the tools falls within the margins, at which point the tools take care of routing to free up model intelligence.  

### Custom workflows

Workflows, preferences, etc, are stored in the communal knowledge base. The Hive’s behaviour is applicable to building any workflow. Its strength is its extreme flexibility to mold itself to the exact workflows the user is targeting, and building the accompanying custom internal tools.

## [Streaming audio amp](https://github.com/Hive-RSI-Lab/hifi-lite) designed and brought up by The Hive

![The streaming audio amp board.](image1.png)

![The amp in its enclosure.](image2.png)

The Hive:

- Designed the PCB and iterated on it  
- Designed the CAD and printed it to the 3D printer  
- Wrote the FW and SW web app  
- Brought up and self-tested the boards when they arrived via WiFI

No reworks were needed -- full project and agent steps on github: [https://github.com/Hive-RSI-Lab/hifi-lite](https://github.com/Hive-RSI-Lab/hifi-lite)

## Next steps

The Hive builds itself, its tools, and the projects. Everything but the architecture and philosophy is an implementation detail. I have already closed the loop on a brief to physical PCB in hand and characterized by agents. Agents are training new models to evaluate signal integrity, running HFSS sims, and building many boards in parallel to test new tools.I am hoping to now develop more concrete evals for each of the stages in the design process, which will further enable the improvement of each step in the PCB design process in isolation. In addition, I am continuing the development of new boards with full or lab-assisted self-test capabilities to test The Hive’s bringup capabilities and further close the loop with physical hardware.

Additionally, I am looking to better understand The Hive’s strengths and deficiencies when integrated in an existing hardware workflow or when building a system versus designing a single one off board. I believe The Hive will perform well in such areas as it enables models to break down dependencies and systems into deterministic analogs, just as it does for individual designs.
