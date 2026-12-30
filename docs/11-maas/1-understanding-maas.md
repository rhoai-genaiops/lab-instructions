# 🧠 Understanding MaaS: The Origin Story

> 🎩 **Persona Focus: The Owner** — In this lesson, you'll think like the person who pays the bills and asks "why are our GPUs always at 0% utilization while people complain they can't get any?"

---

## 🏫 The RDU Problem

Canopy was a hit! It has become the talk of the campus quite quickly! Now:

* 🖥️ **CS Department**: "We need a Canopy-like service for our intro programming courses!"
* 📊 **Business School**: "We also need a AI for our analytics curriculum!"
* 📚 **Library**: "We need an assistant to help students navigate research databases!"

Being good citizens, each department follows the same pattern you learned: they either get an access to a cloud model (💸💸💸) or deploy your own model using KServe/vLLM, connect their application, done!

**The result?**

```mermaid
flowchart LR
    subgraph RDU AI Infrastructure
        CS[CS Canopy] --> G1[Llama Model] --> GPU1["GPU #1 💤 3%"]
        BIZ[Biz Canopy] --> G2[Llama Model] --> GPU2["GPU #2 💤 2%"]
        LIB[Lib Canopy] --> G3[Llama Model] --> GPU3["GPU #3 💤 1%"]
    end
    STUDENT["Student 😭"] -. NO GPUS AVAILABLE .-> GPU1
```

Three identical models. Three GPUs. Combined utilization: 6%.

And yet when a student tries to spin up a GPU for their machine learning project? **"No resources available."**

![The "This is Fine" meme dog sitting in a burning room, but the flames are labeled "Wasted GPUs", "Budget Overruns", "User Complaints", and "IT Tickets"](images/this-is-fine.jpg)

---

## 🏢 Scale This to the Enterprise

If this sounds bad at a university level, imagine what happens at enterprise scale.

Let's say a large company (totally not Red Hat 😉) decides to democratize AI by giving all 19,000 employees access to OpenShift AI. "Everyone can deploy their own models! Innovation for all!"

**What actually happens:**

| Day | Event | GPU Count |
|-----|-------|-----------|
| Monday | 7 developers discover they can deploy Llama 3B | 7 GPUs allocated |
| Tuesday | All 7 GPUs sit at 0% utilization (devs are in meetings) | 7 GPUs... waiting |
| Wednesday | Marketing asks for access | "No GPUs available" |
| Thursday | Finance submits urgent AI project request | "No GPUs available" |
| Friday | Someone opens a ticket: "Why can't we get any GPUs?" | 7 devs: "Mine!" 🐿️ |

When everyone can deploy their own model instance, they will — and they won't give it up, even when they're not using it.

---

## 🚫 Ideas That Don't Work

The Owner might think: "Surely there's an easy fix?" Let's explore the options:

### ❌ Option 1: "Just Buy More GPUs!"

| Approach | Problem |
|----------|---------|
| Increase auto-scaling max | GPUs cost $10K-$40K each. 19K employees × even 0.1 GPUs = 💸💸💸 |
| Add more nodes | Still doesn't solve duplication — now you have 14 Llama instances |

**Result:** You've made the cloud bill team very unhappy.

### ❌ Option 2: "Set Quotas!"

| Approach | Problem |
|----------|---------|
| OpenShift quotas per user | Doesn't prevent duplication — 7 users with small quotas still = 7 models |
| Time-based limits | Users just re-deploy when their limit expires |

**Result:** You've added bureaucracy but not efficiency.

### ❌ Option 3: "Use MIG to Slice GPUs!"

| Approach | Problem |
|----------|---------|
| NVIDIA MIG partitioning | Slices are too small for modern LLMs |
| Smaller models | Defeats the purpose — users want the good models |

**Result:** You've made everyone unhappy AND the models don't fit.

---

## 💡 The MaaS Solution: The Lightbulb Moment

What if... instead of giving everyone access to *GPUs*, we gave them access to *models*?

![Image: A lightbulb moment illustration showing: LEFT: Cloud labeled "Everyone deploys their own model" with chaos icons, MIDDLE: A lightbulb labeled "MaaS!", RIGHT: Cloud labeled "Everyone uses shared models via API" with order icons](images/lightbulb-moment.png)

The MaaS approach:

| Before (Self-Service GPUs) | After (Models as a Service) |
|---------------------------|----------------------------|
| 7 users deploy 7 Llama instances | 1 expert team deploys 1 Llama instance |
| 7 GPUs at 3% utilization each | 1 GPU at 70%+ utilization |
| "No GPUs available" errors | Everyone gets instant API access |
| No visibility into usage | Full usage tracking per user/team |
| No cost attribution | Chargeback by department |

**The Architecture:**

```mermaid
flowchart LR
    subgraph Apps
        CS[CS Canopy]
        BIZ[Biz Canopy]
        LIB[Lib Canopy]
    end
    subgraph MaaS["MaaS Gateway"]
        GW[API Gateway]
        TRACK[Usage Tracking]
        KEYS[API Keys]
        BUDGETS[Budgets]
    end
    CS --> GW
    BIZ --> GW
    LIB --> GW
    GW --> LLAMA[Llama Model]
    LLAMA --> GPU["GPU #1 🎉 70%"]
```

---

## 🎯 The MaaS Principles

### 1️⃣ Become the Provider of Private AI

Instead of everyone fending for themselves, a dedicated team provides AI as an internal service. They become the "private AI provider" for the organization.

### 2️⃣ Don't Just Throw GPUs at the Problem

More GPUs without a strategy = more waste. MaaS focuses on *utilization*, not just *capacity*.

### 3️⃣ Deploy Each Model Once, Serve Many

A team of experts deploys and optimizes each model. Users consume via API. Everyone wins.

### 4️⃣ Replicate the Public AI Provider Model

AWS Bedrock, Azure OpenAI, Google Vertex — they all work this way. MaaS brings the same pattern to your private infrastructure.

### 5️⃣ With Great GPU Costs Comes Great Cost Tracking

If you can't measure it, you can't manage it. MaaS provides full visibility into who's using what.

---

## 🏗️ Models-as-a-Service in OpenShift AI

Good news: you don't need to build any of this yourself. OpenShift AI comes with **Models-as-a-Service (MaaS)**. The platform team turns it on once, and from then on a model can be *published* as a service: deployed once, shared by everyone, behind one gateway.

```mermaid
flowchart LR
    subgraph Consumers
        C1[Canopy]
        C2[Your notebook]
        C3[Another team's app]
    end
    subgraph MaaS["MaaS gateway: https://maas.&lt;CLUSTER_DOMAIN&gt;/v1"]
        A[Authorino<br/>is this API key valid?]
        L[Limitador<br/>is there budget left?]
    end
    subgraph Models["ai501 (deployed once)"]
        M1[Llama 3.2 3B]
        M2[Llama 3.2 3B FP8]
    end
    C1 & C2 & C3 -->|sk-oai-... key| A --> L --> M1 & M2
    K[MaaS API<br/>API keys] -.-> A
```

Everything is described with a few Kubernetes resources, and each one belongs to a persona:

| Resource | What it says | Who owns it |
|---|---|---|
| `LLMInferenceService` + `MaaSModelRef` | "This model is published through the MaaS gateway" | 🔧 AI Engineer |
| `MaaSAuthPolicy` | "These users or groups *may* use these models" | 👩‍💼 Service Admin |
| `MaaSSubscription` | "This user gets *this many tokens per minute* on these models" | 👩‍💼 Service Admin |
| API key (`sk-oai-...`) | "This app calls the models on behalf of this user and subscription" | 👤 Consumer |

A few things make it a good fit for us:

* ✅ **One OpenAI-compatible endpoint** for every model: existing tools and SDKs just work
* ✅ **Governance as Kubernetes resources**: so you can manage it with GitOps, like the rest of Canopy
* ✅ **Token budgets per subscription**: enforced at the gateway, before a request ever reaches a GPU
* ✅ **No subscription, no models**: users only see what they've been given
* ✅ **Part of the platform**: nothing extra to install or keep alive

---

## 🧪 Knowledge Check

Before moving on, let's make sure the key concepts are clear:

<details>
<summary>❓ Why is "giving everyone access to GPUs" problematic at scale?</summary>

✅ **Answer:** When everyone can deploy their own model instances, they do — leading to duplicate deployments, low utilization, and resource exhaustion. Seven people with seven identical Llama instances = seven GPUs at 3% utilization, while others can't get any GPU access at all.
</details>

<details>
<summary>❓ What's the core difference between GPU access and model access?</summary>

✅ **Answer:** GPU access lets users deploy whatever they want (leading to duplication). Model access lets users *consume* pre-deployed models via API (leading to sharing and efficiency). Users don't need GPUs — they need model capabilities.
</details>

<details>
<summary>❓ Who are the key personas in a MaaS implementation?</summary>

✅ **Answer:**
- 🎩 **Owner** — Cares about cost and efficiency
- 🔧 **AI Engineer** — Deploys and manages infrastructure
- 👩‍💼 **Service Admin** — Manages users, access, budgets
- 👤 **Consumer** — Uses the API to build applications
</details>

Now that you understand *why* MaaS exists, let's see what our platform team has already prepared.

In the next lesson, you'll put on your 🔧 **AI Engineer** hat and look at how a model gets published as a service.
