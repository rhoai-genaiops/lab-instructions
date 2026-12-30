# 🔧 Publishing Models as a Service

> 🔧 **Persona Focus: The AI Engineer** — "Deploy it once, publish it for everyone."

Remember the two Llama models you've been using since the beginning of the course? They live in the shared `ai501` namespace, and every chapter called them directly on their internal address, like `https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1`. That works inside our cluster, for us. But the rest of Redwood Digital University can't do that: no way to know who's calling, no limits, no keys to revoke.

So our platform team (the AI Engineers) has quietly done something: they **published both models through Models-as-a-Service**. Let's see what that means.

## 🔍 What the platform team did

Publishing a model that's already running takes three small steps. 

1. **Route the model through the MaaS gateway.** The model's `LLMInferenceService` gets a reference to the MaaS gateway, and an annotation that says "callers need an API key". Go to your workbench terminal and have a look:

    ```bash
    oc get llminferenceservice llama-32-fp8 -n ai501 \
      -o jsonpath='{.metadata.annotations.security\.opendatahub\.io/enable-auth}{"\n"}{.spec.router.gateway.refs}{"\n"}{.status.url}{"\n"}'
    ```

    You'll see `true`, the `maas-default-gateway`, and a new public URL on `maas.<CLUSTER_DOMAIN>`.

2. **Register it as a MaaS model** with a `MaaSModelRef` next to the model:

    ```bash
    oc get maasmodelref -n ai501
    ```

    ```
    NAME          PHASE     ...
    llama32       Pending
    llama32-fp8   Pending
    ```

    `Pending`? The model runs fine, but MaaS says its *governance* isn't complete yet: a published model needs someone allowed to use it **and** someone with a subscription to it. These two models are shared by the whole class, so as soon as anyone creates a subscription (you'll do yours in the next section), they turn `Ready` for everybody. If you see `Ready`, a classmate got there first.

    ```bash
    oc get maasmodelref llama32-fp8 -n ai501 -o yaml
    ```

    ```yaml
    apiVersion: maas.opendatahub.io/v1alpha1
    kind: MaaSModelRef
    metadata:
      name: llama32-fp8
      namespace: ai501
    spec:
      modelRef:
        kind: LLMInferenceService
        name: llama-32-fp8
    ```

3. **Allow people to use it** with a `MaaSAuthPolicy`. Ours says: every authenticated user of the cluster *may* use the two AI501 models. That's the *permission*. How *much* they may use comes from a subscription, and that's the next lesson.

That's it. The model is now reachable through one shared, OpenAI-compatible endpoint, `https://maas.<CLUSTER_DOMAIN>/v1`, with its own model ID: `publishers/<namespace>/models/<model name>`, so `publishers/ai501/models/llama32` and `publishers/ai501/models/llama32-fp8`.

<p class="tip">
💡 <b>Did anything break?</b> No. Publishing adds a route at the gateway. The internal address you've been using all along still works exactly as before: the earlier chapters didn't notice a thing.
</p>

## 🚪 Knock knock

Let's try the new endpoint. Without a key, the gateway doesn't let us in:

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://maas.<CLUSTER_DOMAIN>/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "publishers/ai501/models/llama32-fp8", "messages": [{"role": "user", "content": "Hi!"}]}'
```

```
401
```

And with your OpenShift login, ask MaaS which models *you* can use:

```bash
curl -s https://maas.<CLUSTER_DOMAIN>/v1/models -H "Authorization: Bearer $(oc whoami -t)"
```

```json
{"data":[],"object":"list"}
```

Empty! The models are published and you're even allowed to use them, but you don't see a single one. In the OpenShift AI dashboard, go to **Gen AI studio** → [**API keys**](https://rh-ai.<CLUSTER_DOMAIN>/maas/keys-and-subs) and open the **My subscriptions** tab. You get the same answer, politely: **Request a subscription**.

![maas-no-subscription.png](./images/maas-no-subscription.png)

This is MaaS working as designed: **no subscription, no models**. A permission alone isn't enough; somebody has to give you a budget. Time to change hats. 👩‍💼

## 🧪 Knowledge Check

<details>
<summary>❓ Did the platform team deploy new copies of the models for MaaS?</summary>

✅ **Answer:** No. The same models (and GPUs) serve both the old internal address and the new MaaS endpoint. Publishing only adds a route through the MaaS gateway and the governance resources around it.
</details>

<details>
<summary>❓ Why do you see no models, even though the MaaSAuthPolicy allows everyone?</summary>

✅ **Answer:** MaaS separates *permission* (`MaaSAuthPolicy`) from *quota* (`MaaSSubscription`). You only see the models of the subscriptions you own, and you can only create API keys against a subscription.
</details>
