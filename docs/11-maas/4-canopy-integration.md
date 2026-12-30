# 🌳 Canopy Integration

> 👤 **Persona Focus: The Consumer** — "Just give me an endpoint!" This time, the consumer is you, the Canopy developer.

Canopy has been talking straight to the model's internal address. That's fine for us, but now that the models are offered as a service, Canopy should be a good citizen: use the shared endpoint, with its own API key, inside its own budget.

### Before

```mermaid
flowchart LR
    UI[Canopy UI] --> BE[Canopy Backend] --> NEMO[NeMo Guardrails] --> VLLM[Llama 3.2 FP8<br/>internal address]
```

### After

```mermaid
flowchart LR
    UI[Canopy UI] --> BE[Canopy Backend] --> NEMO[NeMo Guardrails] -->|API key| GW[MaaS gateway<br/>key check + token budget] --> VLLM[Llama 3.2 FP8]
```

Remember: since chapter 7, Canopy's summaries go through NeMo Guardrails, and NeMo is the one calling the model. So NeMo becomes a MaaS consumer too, with Canopy's key. Even our guardrails service is just another app with an API key! 🛡️

## 🔐 Step 1: Create an API key for Canopy

Let's create a key just for Canopy's experimentation environment.

| Approach | Problem |
|----------|---------|
| Use your personal key everywhere | Can't tell Canopy's usage from your experiments |
| Share one key with the team | Who's using what? Revoke it and everyone breaks |
| **One key per app and environment** | ✅ Clean tracking, easy rotation, revoke one without touching the others |

1. In the OpenShift AI dashboard, go to **Gen AI studio** → [**API keys**](https://rh-ai.<CLUSTER_DOMAIN>/maas/keys-and-subs) and click **Create API key**.

2. Fill in the form:

    - **Name:** `canopy-experiments`
    - **Subscription:** `Canopy (<USER_NAME>)`. The dialog shows the models the key will work with.
    - **Expiration:** choose `Use max value of 90 days`. The default date is tomorrow, and you don't want Canopy to lose its key overnight 😅

    ![maas-create-key.png](./images/maas-create-key.png)

    Click **Create API key**.

3. Copy the key (it starts with `sk-oai-`) with the copy button. **You only see it once**, so keep it somewhere for the next steps. Then tick `I copied my API key...` and click **Close**.

    ![maas-key-created.png](./images/maas-key-created.png)

    Your key is now listed as `Active` on the **API keys** tab:

    ![maas-keys-list.png](./images/maas-keys-list.png)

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
    200 200 200 200 429 429
    ```

    After a few calls (the exact number depends on the length of the answers) the gateway answers `429 Too Many Requests`. The request never reached the GPU: the budget was checked at the door. Wait a minute and the budget is back.

    <p class="tip">
    💡 Creating more keys doesn't help: the budget belongs to the subscription, not to the key.
    </p>

3. Now remove the `models` block again (back to the chart defaults), push, and let Argo CD sync. Canopy is going to need those tokens. 😄

## 👀 See your own usage

Every call through the MaaS gateway leaves a usage record: which subscription, which key, which model, how many tokens, and whether it got through. You can see your own in the dashboard.

Go to **Observe & monitor** → **Metrics** → **My Usage**. You only see your own calls, across all your subscriptions. Set **View by** to `By API key` to see each key on its own line. That's one reason for a key per app: you can tell Canopy's usage from your experiments at a glance. The 429s you just caused show up under **Total rate limited**.

![maas-my-usage-keys.png](./images/maas-my-usage-keys.png)

<p class="tip">
💡 The <b>Usage</b> tab next to it is the platform team's view of everybody's usage.
</p>

## 🌳 Step 4: Connect Canopy

1. Store the key in a Secret in your experimentation environment. In the workbench terminal:

    ```bash
    oc create secret generic canopy-maas-key -n <USER_NAME>-canopy \
      --from-literal=api_key="${MAAS_API_KEY}"
    ```

2. First NeMo. In the **OpenShift Console**, go to **Ecosystem** → **Helm** in the `<USER_NAME>-canopy` project, click the kebab menu (⋮) next to `nemo-guardrails-orchestrator` and select **Upgrade**. In the YAML view, point the main model at MaaS and tell NeMo where the key is:

    ```yaml
    apiKeySecret:
      key: api_key
      name: canopy-maas-key                                 # 👈 update this ❗️❗️❗️
    llm:
      baseUrl: "https://maas.<CLUSTER_DOMAIN>/v1"           # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
    ```

    ![maas-nemo-upgrade.png](./images/maas-nemo-upgrade.png)

    Leave the `judge` as it is: the "self check" rail can keep calling the model on its internal address. Click **Upgrade**. NeMo restarts with the new configuration.

3. Then the backend. Click the kebab menu (⋮) next to `canopy-backend` in the same place and select **Upgrade**. In the YAML view, tell the backend where the key is, and use the MaaS model ID for both summarization and the guardrails (NeMo uses the model name the backend sends, so they must match). Keep everything else as it is:

    ```yaml
    modelApiKey:                  # 👈 add this block ❗️❗️❗️
      secretName: canopy-maas-key
      key: api_key
    summarization:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      ...
    guardrails:
      enabled: true
      endpoint: http://canopy-guardrails/v1
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      config: canopy-guardrails
    ```

    Click **Upgrade**.

4. Open the [Canopy UI](https://canopy-ui-<USER_NAME>-canopy.<CLUSTER_DOMAIN>) and summarize something, the Turkish tea text from earlier chapters still works great ☕️. The answer looks the same as before... but every token now goes through the MaaS gateway, against Canopy's own key and budget. 🎉 Try a prompt injection too: NeMo still stops it before anything reaches the model.

    If something doesn't answer, check the logs: `oc logs deploy/canopy-backend -n <USER_NAME>-canopy` and `oc logs deploy/canopy-guardrails -n <USER_NAME>-canopy`. A `401` means the key is wrong, a `404` usually means the model ID is missing its `publishers/ai501/models/` prefix.

Canopy now uses the platform the way the rest of the university will. Let's take it to the test environment, without leaking the key into Git.
