# Developer Portfolio

I build practical AI assistants, workflow automations, and tools that make small systems easier to operate. I initiated and carried out the work shown here independently. Several of the projects I initiated are now in active production use inside my company. I did not use any company-provided AI tokens or model API credits for the work in this portfolio.

The case studies below describe my contributions and the workflows they supported. Project details are summarized for public sharing. The [internal production projects](#internal-production-projects) section highlights tools used in day-to-day company operations.

| Project | My contribution | Scope |
| --- | --- | --- |
| [MiniMax integration for a news-monitoring workflow](#minimax-integration-for-a-news-monitoring-workflow) | Maintained a customized TrendRadar setup and tuned its MiniMax integration | Structured analysis of collected news |
| [AI assistant for Bilibili live streams](#ai-assistant-for-bilibili-live-streams) | Extended Ayabot and maintained live-stream assistant deployments | Replies to live chat and streamer-side operations |
| [Local AI assistant and memory workflows](#local-ai-assistant-and-memory-workflows) | Configured Hermes with local inference and tested a memory-write prototype | One working local inference setup and a separate two-machine prototype validation |
| [Compact status display](#compact-status-display) | Built a 480 × 480 browser prototype for an embedded display | At-a-glance monitoring and a reference for a future firmware port |
| [Opportunity Manager](#opportunity-manager) | Built an internal tool for tracking and routing sales opportunities | In production use by internal teams |
| [WeChat mini-program operations](#wechat-mini-program-operations) | Documented HTTPS maintenance and operational handoff for 致善武学 | Day-to-day maintenance for one mini-program deployment |

## MiniMax integration for a news-monitoring workflow

TrendRadar collects news and uses a model to generate structured analysis. I maintained a customized deployment and updated its MiniMax settings after upstream changes. I adjusted the response budget and request timeout so the model had enough room and time to produce the full JSON response. I also reviewed which reasoning settings the integration could pass through.

**Scope.** The changes targeted the analysis stage, where a truncated response can prevent the next step from consuming the result. My contribution was the integration and configuration work on top of TrendRadar.

## AI assistant for Bilibili live streams

I extended an existing Ayabot deployment to support Ollama as a model provider and configured live-chat replies to use the model's final response. I also fixed session restoration across service restarts and updated the bot's template import and export behavior to preserve scheduled messages and custom interactive content. I later documented the deployment and upgrade path for a separate Bilibili live-stream assistant.

**Scope.** The work covered viewer-facing replies and the operator's workflow for preserving settings, restarting the service, and upgrading it.

## Local AI assistant and memory workflows

I configured Hermes to run inference locally through Ollama and documented model selection, resource limits, and tool-use settings. In a separate personal memory project, I worked on a dashboard and validated an automated write prototype on two machines. I kept automatic writes disabled in the live environment while validating the prototype.

**Scope.** Local inference served an existing assistant setup. The memory-write work reached prototype validation on two machines.

## Compact status display

I built a 480 × 480 browser prototype that combines model quota status, service availability, and desk information. I implemented swipe navigation, automatic page rotation, and separate alert behavior for warnings and full-screen outages. I documented the data format and interaction behavior for a future embedded implementation.

**Scope.** The browser prototype demonstrates the interface and alert states for an embedded display.

## Internal production projects

Several tools I proposed and built independently are now used by colleagues in live business workflows. Opportunity Manager is one example.

### Opportunity Manager

I built an internal application that takes a sales opportunity from discovery and staff confirmation through quotation and assignment for follow-up. The handoff starts when a potential opportunity is surfaced. A team member confirms it before the workflow proceeds to quotation, and the opportunity is then routed to the responsible team for follow-up.

**Production scope.** Colleagues use it in the company's live sales workflow. It supports the handoff from opportunity review to quotation and assignment.

## WeChat mini-program operations

For the WeChat mini-program **致善武学**, I prepared a maintenance handoff covering HTTPS certificate renewal, routine checks, and recovery from certificate alerts. The guide captures the steps an operator needs to verify the service and handle common maintenance events.

**Scope.** The documentation supports handoff and upkeep for a mini-program deployment.
