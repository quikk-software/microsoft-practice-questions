---
title: "Evaluate model selection for safety and production readiness"
url: "https://learn.microsoft.com/en-us/training/modules/design-responsible-ai-strategy-copilot-studio/4-evaluate-model-selection-safety-production-readiness"
uid: "learn.wwl.design-responsible-ai-strategy-copilot-studio.evaluate-model-selection-safety-production-readiness"
module: "design-responsible-ai-strategy-copilot-studio"
moduleTitle: "Design a responsible AI strategy for agents in Microsoft Copilot Studio"
learningPath: "learn.wwl.evaluate-publish-manage-agents-github-copilot-copilot-studio"
---
# Evaluate model selection for safety and production readiness

After you decide how strictly your agent's responses are filtered, the next responsible AI decision is the model your agent runs on. In this unit, you learn how to read a model's use tag, release type, and safety note to judge its production readiness, and how to identify the administrator controls that gate it.

## Model use tags

On both the standard harness and the GitHub Copilot harness, Copilot Studio shows each model's tags in the model list. One tag describes the model's intended use. Your agent can perform better when the model's strengths fit the agent's purpose.

Tag

Optimized for

Fits workloads such as

Latency and cost

Deep

Deliberate, multistep reasoning and tool-supported workflows

Complex analytics, policy and contract analysis, troubleshooting across several systems, and synthesis of long documents with citations

Highest

Auto

Coverage across mixed workloads, with each query routed dynamically

Helpdesk and employee agents with mixed intents, and agents that blend knowledge and actions

Variable

General

Speed and cost on everyday chat and light grounding

Drafting, summarizing, translation, FAQ-style grounded answers, and simple action automation

Lowest

Consider your HR policy agent, which answers employees' benefits and leave questions. Most benefits questions are FAQ-style grounded answers, which is a General workload. A leave question that depends on several policies at once calls for multistep reasoning, where a Deep model fits. If the agent later submits leave requests as well as answering questions, those mixed intents match the Auto profile.

A use tag describes what a model does well. The model's release type tells you whether it's ready for production.

## Release types for production readiness

Each model also has a tag that identifies its release type, which shows whether the model is intended for scaled production use:

*   **Experimental**: A model intended for experimentation, not production. It's subject to preview terms and can have limits on availability and quality.
*   **Preview**: A model that might eventually become generally available but isn't currently intended for production. It has the same terms and possible limits as an experimental model.
*   **Generally available**: Any model without a release tag. It's intended for scaled and production use, though some have limits such as regional availability.
*   **Default**: The default model for all agents, usually the best-performing generally available model. It changes periodically as more capable models become generally available.
*   **Retired**: A former default model. You can still use a retired model for up to one month after a new model becomes the default.

A **Cross-geo** tag describes where a model runs: the model might process and store data outside your organization's geographical boundaries.

Don't use experimental or preview models in production. They can vary in performance, response quality, latency, and message consumption, and they might time out or be unavailable. Before you choose any model, conduct your own evaluations.

Agents use the Default model as a fallback only when a selected model is turned off or unavailable.

Suppose a Deep-tagged preview model gives your HR agent the strongest answers to multistep leave questions in testing. It still isn't a production choice at launch. Launch on a generally available model that fits the workload, and keep testing the preview model in a nonproduction environment.

## Administrator controls over model availability

Administrator settings determine whether makers can add preview, experimental, and external models to an agent. Three controls gate model availability on both harnesses:

*   **Preview and experimental AI models**: This environment setting allows or blocks preview and experimental models. It must be turned on before makers can use them.
*   **Move data across regions**: Data processed in a preview or experimental model might be processed and stored outside your organization's geographical boundaries. Experimental models are available only when this setting is turned on for the environment. The tenant administrator manages it in the Power Platform admin center.
*   **External models**: An admin turns on external models for the environment or environment group in the Power Platform admin center. An admin also allows access to each external model provider in the Microsoft 365 admin center.

Preview models and external models are separate sets that can overlap, and their settings are independent. For example, an admin can block preview and experimental models in the environment where you build production agents and still allow generally available external models there. If a model you expect is missing from the list, ask your admin which setting applies.

## Safety notes for external models

External models are models from AI providers outside Microsoft. Some are hosted outside Microsoft and are subject to the provider's terms and data handling.

Microsoft runs its own safety and responsible AI evaluations. On the standard harness, some external models carry a safety note based on the results. One safety note, for example, reports that the model:

*   Is less aligned than other evaluated models.
*   Has higher risks of producing potentially harmful content and lower scores on safety and jailbreak benchmarks.
*   Might produce categories of harm that Microsoft's content safety systems don't cover.

Using that model also requires compliance with the Microsoft Enterprise AI Services Code of Conduct and the provider's enterprise terms of service, including its acceptable use policy. The same model is also experimental, so its release type already rules it out for your HR agent in production.

Treat a safety note as a signal to conduct your own evaluations before you choose the model. On the standard harness, also recall that a prompt tool can't set its own moderation level when it uses an external model. On either harness, evaluate an external model yourself before you choose it, whether or not it carries a safety note.

A model change is a design change, so rerun your evaluations against a baseline each time you switch your agent's model.
