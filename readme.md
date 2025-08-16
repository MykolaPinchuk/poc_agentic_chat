## Agentic Chat

### Context:

When ppl need answer to some complex question, they go to some kind of web UI and ask a model the question. E.g., if I want to come up with a new ML interpretability framework for XGB classifier, I may go to Google AI Studio an d ask Gemini 2.5 Pro to design it for me. This process is limited by performance of a single model and quality of my feedback. To get maximum of it, I should thoughtfully read suggestions and provide my feedback. Such back-and-forth takes a while, consumes human bandwidth, and is still limited by performance of a single model.

### Objective:

Compine multiple models as agents in some kind of council to provide better answers to complex questions.

### Implementation

Kilo Code in VSCode allows defining agents with different roles using different models. Hooking up $10 OpenRouter subscription to this can make it pretty cheap. 

E.g, for DS/ML questions, we can defines DSA1, DSA2 and DSA3. They may use R1-0528, Gem2.5Pro and GPT-5 Thinking. They should be instructed to be skeptical of each other and provide constructive criticism. Oerchestrator can oversee this whole discussion. After agents come up with some kinf of conclusion, this will be saved as .md output. Aside, I am wondering how close it is to what Gemini 2.5Pro DeepThink is.


