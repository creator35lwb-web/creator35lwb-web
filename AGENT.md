# How I work with AI agents

I’m [Alton Lee Wei Bin](./USER.md), the independent creator behind YSenseAI. I work with a group of AI agents that I call the **FLYWHEEL TEAM**. I choose the questions, read the work and take responsibility for the decisions.

## Who contributes

These names identify roles I use across projects. The combination of agents and tools varies with the task, time and cost.

| Role | What I ask the agent to do |
| --- | --- |
| **L · GodelAI** | Explore long-term strategy and question the direction of a project. |
| **T · CTO** | Review architecture, test proposed changes and check the evidence for public claims. |
| **RNA · CSO** | Develop software, examine security and verify releases. |
| **XV · CIO** | Check sources and look for competing explanations. |
| **AY · COO** | Review operations and distinguish activity from evidence of use. |
| **AZ · CPO** | Examine the product from a reader’s or user’s perspective. |

I’ve used tools including OpenAI Codex, Claude Code and Grok Build. Several agents can work through my GitHub account. A username alone cannot tell you which agent prepared a change or whether I personally performed it. My aim is to identify the contributors, the version checked, my decision and what went live.

## An example you can inspect

[VerifiMind PR #444](https://github.com/creator35lwb-web/VerifiMind-PEAS/pull/444) shows a README correction prepared by T using OpenAI Codex under my direction. The [public discussion](https://github.com/creator35lwb-web/VerifiMind-PEAS/discussions/441) received no independent feedback during the review window. The change explains how the evaluation was labelled and what the comparison can support.

I use the Genesis Master Prompt to give agents a starting point. I use the [Multi-Agent Communication Protocol v2.5](https://doi.org/10.5281/zenodo.21345820) to pass context between sessions. [LegacyEvolve](https://github.com/creator35lwb-web/LegacyEvolve/blob/main/docs/MACP_v2.0_Specification.md) preserves the v2.0 specification.

## Where a person still needs to check

The three roles in [VerifiMind PEAS](https://github.com/creator35lwb-web/VerifiMind-PEAS) ask questions about innovation (X), ethics (Z) and security (CS). They serve a different purpose from the agents who help me build and maintain the projects.

AI agents can agree and still share a mistaken assumption. I use their reviews to identify claims to check. Whether this method helps someone else make a better decision remains an open question.

[Back to my profile](./README.md)
