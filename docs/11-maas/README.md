# Module 11 - Supply & Demand 101

> Giving everyone a GPU is like giving everyone their own power plant. What if we just... shared the electricity instead? ⚡

# 🧑‍🍳 Module Intro

Remember how Canopy started? A simple chatbot experiment in Module 2. Fast forward through GitOps deployments, RAG-powered document intelligence, guardrails for academic integrity, and agentic capabilities... and now everyone at Redwood Digital University wants Canopy-like applications.

---

# 👥 Meet the Personas

This module is unique because different people care about different aspects of MaaS. We'll explore it through four lenses:

| Persona | Emoji | They Care About... | Primary Lessons |
|---------|-------|-------------------|-----------------|
| **The Owner** | 🎩 | Cost, efficiency, ROI, "Why are we spending so much on GPUs?" | 1 |
| **The AI Engineer** | 🔧 | Publishing models once for everyone, "How do we set this up right?" | 2 |
| **The Service Admin** | 👩‍💼 | Governance: who may use which model, and how much | 3 |
| **The Consumer** | 👤 | API access, building apps, "Just give me an endpoint!" | 4, 5 |

As you go through each lesson, you'll "wear different hats" to understand MaaS from multiple perspectives. By the end, you'll appreciate why each role matters — and maybe even realize which hat fits you best! 🎭

---

# 🖼️ Big Picture

![big-picture-complete.jpg](./images/big-picture-maas.jpg)

The goal is:

![Before and After MaaS comparison showing resource consolidation](images/before-after-maas.svg)

---

# 🔮 Learning Outcomes

By the end of this module, you will be able to:

* **Explain** why MaaS is essential for scaling AI adoption in organizations
* **Describe** how OpenShift AI publishes a model as a service and governs access to it
* **Govern** model access with a subscription and a token budget, the GitOps way
* **Consume** AI models through API keys and the OpenAI-compatible interface
* **Observe** what happens when a budget runs out
* **Integrate** an existing application (Canopy!) with Models-as-a-Service, and keep its API key safe in Git

---

# 🔨 Tools Used in This Module

* **Models-as-a-Service (MaaS) in OpenShift AI** — publishes models once and serves many teams through one gateway
  * **MaaS gateway** (Gateway API) — one OpenAI-compatible endpoint for every published model: `https://maas.<CLUSTER_DOMAIN>/v1`
  * **Red Hat Connectivity Link** — Authorino checks every API key, Limitador enforces the token budgets
  * **MaaS API** — creates and revokes API keys, lists your models and subscriptions
  * **Governance resources** — `MaaSModelRef` (publish a model), `MaaSAuthPolicy` (who may use it), `MaaSSubscription` (how many tokens)

* **OpenShift AI dashboard** — the API keys and subscriptions page for consumers

* **Argo CD** — you request your subscription through Git, like everything else in this course

* **Sealed Secrets** — keeps the API key encrypted in Git

* **Your favorite HTTP client** — curl, or the OpenAI Python SDK
