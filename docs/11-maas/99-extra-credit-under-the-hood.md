# 🤓 Extra Credit: MaaS Under the Hood

> 🔧 **Persona Focus: The Platform Engineer** — "When it says no, I want to know *who* said no."

As a consumer, MaaS is one URL and one key. Behind that URL, every request passes a few checkpoints before it reaches a GPU, and leaves a trace on the way out. Let's follow one request, then break it on purpose and see which checkpoint answers.

## 🛤️ Follow one request

<!-- TODO(diagram): replace the mermaid chart with the request-path diagram -->

```mermaid
flowchart LR
    C[Canopy / curl<br/>with API key] --> GW[1. MaaS gateway]
    GW --> AUTH[2. Key check<br/>Authorino]
    AUTH --> RL[3. Token budget<br/>Limitador]
    RL --> RT[4. Route]
    RT --> M[5. Model<br/>vLLM]
    M -. answer + token count .-> LOG[6. Usage log<br/>→ Loki → dashboards]
```

| # | Checkpoint | What happens | On the cluster |
|---|-----------|--------------|----------------|
| 1 | **MaaS gateway** | One entry point for every published model: `https://maas.<CLUSTER_DOMAIN>/v1` | Gateway `maas-default-gateway` in `openshift-ingress` |
| 2 | **Key check** | Is the key valid? Which subscription does it belong to? The gateway then tags the request with who you are: `X-MaaS-Username`, `X-MaaS-Subscription`, `X-MaaS-KeyName` | AuthPolicy `maas-gateway-auth` (Authorino), backed by your `MaaSAuthPolicy` and `MaaSSubscription` |
| 3 | **Token budget** | Does this subscription still have tokens left in this window? | `TokenRateLimitPolicy` (Limitador), generated from your subscription's `tokenRateLimits` |
| 4 | **Route** | `publishers/ai501/models/llama32-fp8` is translated to the model's own route | HTTPRoute `llama-32-fp8-kserve-route` in `ai501` |
| 5 | **Model** | The same model the earlier chapters called directly | LLMInferenceService `llama-32-fp8` in `ai501` |
| 6 | **Usage log** | On the way back, the gateway reads `usage.total_tokens` from the answer, charges it to your budget, and writes one usage record | Usage logs collector → LokiStack in `redhat-ods-monitoring` → **Observe & monitor** → **Metrics** → **Usage** |

Checkpoints 1–3 belong to the platform team, so you can't read them. That's on purpose. The model side lives in `ai501` and is open for you to look at:

```bash
oc get httproute,llminferenceservice,maasmodelref -n ai501
oc get tokenratelimitpolicy -n ai501
```

```
NAME                    AGE
maas-trlp-llama32       25m
maas-trlp-llama32-fp8   25m
```

MaaS generated one `TokenRateLimitPolicy` per published model. Have a look inside one of them:

```bash
oc get tokenratelimitpolicy maas-trlp-llama32-fp8 -n ai501 -o yaml
```

Under `spec.limits` there is one entry per subscription that includes this model (yours and your classmates'), like `tokens-20000-per-1m` for your `canopy` subscription and `tokens-200000-per-1m` for `canopy-test`. Each entry counts tokens per subscription and only applies when the request was made with a key of that subscription. Change a number in a `MaaSSubscription` and MaaS rewrites this policy for you.

<p class="tip">
💡 Notice that checkpoints 2 and 3 happen <b>before</b> the model. A request without a valid key, or over its budget, never costs a single GPU cycle.
</p>

## 🚫 Who said no?

Time to break it. Use the `MAAS_API_KEY` from the Canopy Integration page (`canopy-experiments`) and send one request per row. Before you look at the last column, guess which checkpoint will answer.

```bash
ask() {  # ask <model id> [curl options...]
  model="$1"; shift
  curl -s -o /dev/null -w "%{http_code}\n" https://maas.<CLUSTER_DOMAIN>/v1/chat/completions \
    -H "Content-Type: application/json" "$@" \
    -d "{\"model\": \"${model}\", \"messages\": [{\"role\": \"user\", \"content\": \"Hi!\"}], \"max_tokens\": 20}"
}
```

| Try this | Command | Answer | Who said no? |
|----------|---------|--------|--------------|
| No key at all | `ask publishers/ai501/models/llama32-fp8` | `401` | **2. Key check**: no credentials |
| A made-up key | `ask publishers/ai501/models/llama32-fp8 -H "Authorization: Bearer sk-oai-madeup"` | `403` | **2. Key check**: the key doesn't exist |
| The model name without its publisher | `ask llama32-fp8 -H "Authorization: Bearer ${MAAS_API_KEY}"` | `404` | **4. Route**: no published model by that ID |
| Over budget | Shrink the budget like on the Canopy Integration page, then loop the request | `429` | **3. Token budget**: tokens are counted per subscription, not per key |
| Everything right | `ask publishers/ai501/models/llama32-fp8 -H "Authorization: Bearer ${MAAS_API_KEY}"` | `200` | Nobody 🎉 The model answers and a usage record is written |

<details>
<summary>❓ Why do "no key" and "a made-up key" get different answers?</summary>

✅ **Answer:** `401` means "I don't know who you are, please authenticate". `403` means "you showed me something, and it's not good enough". Both are answered by the key check, before anything reaches the model.
</details>

<details>
<summary>❓ A student creates five keys on the same subscription to get five times the budget. Does it work?</summary>

✅ **Answer:** No. The budget belongs to the subscription. Every key on it draws from the same pool of tokens.
</details>

<details>
<summary>❓ The Biology department needs twice the tokens for Llama 3.2 FP8. What does the platform team change?</summary>

✅ **Answer:** One number in Biology's `MaaSSubscription` (`tokenRateLimits.limit` for `llama32-fp8`). The model, the route and the keys stay the same. And if the subscription lives in Git, like yours, it's a reviewed one-line change.
</details>

## 🧩 The objects behind it

Everything you just poked at is defined in a handful of Kubernetes resources:

| Resource | Who creates it | What it says |
|----------|----------------|--------------|
| `LLMInferenceService` | AI Engineer | The model itself, served behind the MaaS gateway |
| `MaaSModelRef` | AI Engineer | "This model is published, under this ID" |
| `MaaSAuthPolicy` | Service Admin | **Who may** use which models |
| `MaaSSubscription` | Service Admin | **How much** of which models, for whom; API keys are created against it |
| `AuthPolicy`, `TokenRateLimitPolicy` | Generated by MaaS | The gateway rules that enforce the two rows above |
| `HTTPRoute` | Generated by KServe | The route from the gateway to the model |

The platform team writes the first four. MaaS and KServe turn them into the gateway configuration (the last two rows), so nobody has to hand-write Authorino or Limitador rules.

## 🛠️ Want to set it up yourself?

In this course MaaS was ready when you arrived. The [Field Manual for MaaS](https://rh-aiservices-bu.github.io/CAI-Field-Manual-MaaS/) walks through doing it yourself: installation, publishing and verifying models, observability, external models and OIDC. Its reference shelf has a pod-by-pod trace of one request, if this page left you wanting more. Field Manuals are field notes, not official product documentation, so check the commands against the docs for your OpenShift AI version.
