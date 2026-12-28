# 🌳 Canopy Integration

> 👤 **Persona Focus: The Consumer** — "Just give me an endpoint!" This time, the consumer is you, the Canopy developer.

Canopy has been talking straight to the model's internal address. That's fine for us, but now that the models are offered as a service, Canopy should be a good citizen: use the shared endpoint, with its own API key, inside its own budget.

### Before

```mermaid
flowchart LR
    UI[Canopy UI] --> BE[Canopy Backend] --> VLLM[Llama 3.2 FP8<br/>internal address]
```

### After

```mermaid
flowchart LR
    UI[Canopy UI] --> BE[Canopy Backend] -->|API key| GW[MaaS gateway<br/>key check + token budget] --> VLLM[Llama 3.2 FP8]
```

## 🔐 Step 1: Create an API key for Canopy

Let's create a key just for Canopy's experimentation environment.

| Approach | Problem |
|----------|---------|
| Use your personal key everywhere | Can't tell Canopy's usage from your experiments |
| Share one key with the team | Who's using what? Revoke it and everyone breaks |
| **One key per app and environment** | ✅ Clean tracking, easy rotation, revoke one without touching the others |

1. Open the [API keys and subscriptions page](https://rh-ai.<CLUSTER_DOMAIN>/maas/keys-and-subs) in the OpenShift AI dashboard and click **Create API key**.

2. Name it `canopy-experiments`, pick your `<USER_NAME>-canopy` subscription and create it.

3. Copy the key (it starts with `sk-oai-`). **You only see it once**, so keep it somewhere for the next steps.

    <p class="tip">
    💡 You can also create keys with the MaaS API, which is handy in scripts:
    <code>curl -s -X POST https://maas.&lt;CLUSTER_DOMAIN&gt;/maas-api/v1/api-keys -H "Authorization: Bearer $(oc whoami -t)" -H "Content-Type: application/json" -d '{"name": "canopy-experiments", "subscription": "&lt;USER_NAME&gt;-canopy"}'</code>
    </p>

## 👋 Step 2: Say hello through MaaS

In your workbench terminal, keep the key in a variable and call the model through the gateway. Note the model ID: MaaS names models `publishers/<namespace>/models/<model>`.

```bash
export MAAS_API_KEY="sk-oai-..."   # 👈 paste your key

curl -s https://maas.<CLUSTER_DOMAIN>/v1/chat/completions \
  -H "Authorization: Bearer ${MAAS_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
        "model": "publishers/ai501/models/llama32-fp8",
        "messages": [{"role": "user", "content": "Explain the forest canopy in one sentence."}],
        "max_tokens": 60
      }' | python3 -m json.tool
```

It's the same OpenAI-compatible API as before, so the OpenAI SDK works too: only `base_url`, `api_key` and the model ID change.

```python
from openai import OpenAI

client = OpenAI(base_url="https://maas.<CLUSTER_DOMAIN>/v1", api_key="sk-oai-...")
response = client.chat.completions.create(
    model="publishers/ai501/models/llama32-fp8",
    messages=[{"role": "user", "content": "Explain the forest canopy in one sentence."}],
)
print(response.choices[0].message.content)
```

## 🚦 Step 3: Hit the budget (on purpose)

What happens when an app uses more than its budget? Put your 👩‍💼 Service Admin hat back on for a minute and give yourself a *tiny* budget.

1. Update `genaiops-gitops/toolings/maas-subscription/config.yaml`:

    ```yaml
    chart_path: charts/maas-subscription
    USER_NAME: <USER_NAME>
    models:                       # 👈 add this block ❗️❗️❗️
      - name: llama32
        namespace: ai501
        tokensPerMinute: 20000
      - name: llama32-fp8
        namespace: ai501
        tokensPerMinute: 300      # 👈 a very small budget for the FP8 model
    ```

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git add . && git commit -m "🚦 Tiny budget for FP8" && git push
    ```

    Wait until Argo CD has synced the `maas-subscription` app.

2. Back to 👤 Consumer: call the model a few times in a row:

    ```bash
    for i in $(seq 1 6); do
      curl -s -o /dev/null -w "%{http_code} " https://maas.<CLUSTER_DOMAIN>/v1/chat/completions \
        -H "Authorization: Bearer ${MAAS_API_KEY}" -H "Content-Type: application/json" \
        -d '{"model": "publishers/ai501/models/llama32-fp8", "messages": [{"role": "user", "content": "Write two sentences about forests."}], "max_tokens": 60}'
    done; echo
    ```

    ```
    200 200 200 429 429 429
    ```

    After a few calls the gateway answers `429 Too Many Requests`. The request never reached the GPU: the budget was checked at the door. Wait a minute and the budget is back.

    <p class="tip">
    💡 Creating more keys doesn't help: the budget belongs to the subscription, not to the key.
    </p>

3. Now remove the `models` block again (back to the chart defaults), push, and let Argo CD sync. Canopy is going to need those tokens. 😄

## 🌳 Step 4: Connect Canopy

Canopy's backend needs two things: the key, and the MaaS endpoint with the new model IDs.

1. Store the key in a Secret in your experimentation environment. In the workbench terminal:

    ```bash
    oc create secret generic canopy-maas-key -n <USER_NAME>-canopy \
      --from-literal=api_key="${MAAS_API_KEY}"
    ```

2. Find `canopy-backend` under **OpenShift Console** → **Helm** → **Releases** in the `<USER_NAME>-canopy` project and select **Upgrade**.

3. In the YAML view, tell the backend where the key is, and point the features at MaaS. Keep everything else as it is:

    ```yaml
    modelApiKey:                  # 👈 add this block ❗️❗️❗️
      secretName: canopy-maas-key
      key: api_key
    summarization:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      ...
    information-search:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      ...
    student-assistant:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      ...
    ```

    Click **Upgrade**.

    <p class="tip">
    💡 <b>What about the guardrails?</b> Summaries with guardrails go through NeMo, and NeMo calls the model on its own internal address, so that path doesn't change here. Only the backend's own calls go through MaaS.
    </p>

4. Open the [Canopy UI](https://canopy-ui-<USER_NAME>-canopy.<CLUSTER_DOMAIN>) and ask the Student Assistant something, or search the knowledge base. The answers look the same as before... but every token now goes through the MaaS gateway, against Canopy's own key and budget. 🎉

    If something doesn't answer, check the backend logs: `oc logs deploy/canopy-backend -n <USER_NAME>-canopy`. A `401` means the key is wrong, a `404` usually means the model ID is missing its `publishers/ai501/models/` prefix.

Canopy now uses the platform the way the rest of the university will. Let's take it to the test environment, without leaking the key into Git.
