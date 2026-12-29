# 🔄 Update Canopy to Use Compressed Llama 3.2 FP8 Model

Let's take our experiment environment from Tiny Llama and point it to the FP8 one. We'll go through the same steps.

## 🌳 Point Canopy to the FP8 Model

The FP8 model is served in the shared `ai501` namespace, at:

```
https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1
```

1. In the **OpenShift Console**, go to **Ecosystem** → **Helm** (make sure you are in the `<USER_NAME>-canopy` project). On the **Helm releases** tab, click the kebab menu (⋮) next to `canopy-backend` and select **Upgrade**.

    ![fp8-backend-upgrade.png](./images/fp8-backend-upgrade.png)

2. Switch to the **YAML view** and point `summarization` to the FP8 model. We can bump `max_tokens` again too:

    ```yaml
    summarization:
      enabled: true
      mlflow_prompt_version: latest
      mlflow_prompt: summarization
      endpoint: 'https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1' # 👈 update this ❗️❗️❗️
      model: llama32-fp8 # 👈 update this ❗️❗️❗️
      max_tokens: 2048 # 👈 update this ❗️❗️❗️
    ```

    ..and the model name in the `guardrails` block:

    ```yaml
    guardrails:
      enabled: true
      endpoint: http://canopy-guardrails/v1
      model: llama32-fp8 # 👈 update this ❗️❗️❗️
      config: canopy-guardrails
    ```

3. Click **Upgrade** to apply the changes.

    ![fp8-backend-upgrade2.png](./images/fp8-backend-upgrade2.png)

4. Just like with TinyLlama, point the guardrails to the new model as well. Upgrade the `nemo-guardrails-orchestrator` release (**Ecosystem** → **Helm** → ⋮ → **Upgrade**) and set:

    ```yaml
    llm:
      model: llama32-fp8 # 👈 update this ❗️❗️❗️
      baseUrl: https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1 # 👈 update this ❗️❗️❗️
    ```

### 🌳 Test Canopy with the New Model

Once the backend and the guardrails are running, let's verify Canopy can communicate with the quantized model.

1. Go to [Canopy UI](https://canopy-ui-<USER_NAME>-canopy.<CLUSTER_DOMAIN>) and test summarization. You can copy the text about Turkish tea from the previous chapters if you wish ☕️

2. You should receive a response from the quantized model, and still feel like you are using the unquantized one 😌 So why are we waiting to take it to the test and production environment?

### Move Test and Prod to On Prem 🦙

1. Let's start with the `backend`. Open up `genaiops-gitops/canopy/test/backend/config.yaml` and point every feature to the FP8 model:

    ```yaml
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    summarization:
      enabled: true
      endpoint: "https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1" # 👈 Update this  ❗︎❗︎
      model: llama32-fp8 # 👈 Update this  ❗︎❗︎
      mlflow_prompt: summarization
      mlflow_prompt_version: latest
    information-search:
      enabled: true
      endpoint: "https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1" # 👈 Update this  ❗︎❗︎
      model: llama32-fp8 # 👈 Update this  ❗︎❗︎
      milvus_uri: "http://milvus-test:19530"
      vector_db_id: genaiops_2026_09_30_10_24
      mlflow_prompt: information-search
      mlflow_prompt_version: latest
    feedback:
      enabled: false
    ab_testing:
      enabled: false
    guardrails:
      enabled: true
      endpoint: http://canopy-guardrails/v1
      model: llama32-fp8 # 👈 Update this  ❗︎❗︎
      config: canopy-guardrails
    student-assistant:
      enabled: true
      endpoint: "https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1" # 👈 Update this  ❗︎❗︎
      model: llama32-fp8 # 👈 Update this  ❗︎❗︎
      temperature: 0.1
      vector_db_id: latest
      mcp_url: "http://mcp-gateway-data-science-gateway-class:8080/mcp"
      mlflow_prompt: student-assistant
      mlflow_prompt_version: latest
    ```

    Keep your own `vector_db_id` values, they were set by your ingestion pipeline.

2. And the guardrails of the test environment. Open up `genaiops-gitops/canopy/test/nemo-guardrails-orchestrator/config.yaml` and add the model NeMo calls:

    ```yaml
    ---
    chart_path: charts/nemo-guardrails-orchestrator
    llm:     # 👈 Add this ❗︎❗︎
      model: llama32-fp8
      baseUrl: https://llama-32-fp8-kserve-workload-svc.ai501.svc.cluster.local:8000/v1
    ```

3. Push the changes:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🏦 Switch to FP8 🏦"
    git push
    ```

    Do you remember what happens when we make a change in the backend? Yes! Evaluation pipeline kicks off! Navigate to OpenShift Console > `Pipelines` > `Pipelines` > **PipelineRuns** tab in the `<USER_NAME>-toolings` project and observe the evaluations. 

4. You can follow the same steps for **prod** files to move production Canopy to on prem as well!

---

## What You've Achieved

Congratulations! You've transformed how RDU serves its students. Here's what you accomplished:

- **Mastered quantization fundamentals** — You now understand the trade-offs between precision formats (FP16, INT8, INT4) and can make informed decisions about compression strategies
- **Compressed a model hands-on** — Using llm-compressor, you applied GPTQ quantization and saw firsthand how a model shrinks without losing its capabilities
- **Validated quality with benchmarks** — You learned to use lm-evaluation-harness to prove that compressed models still meet production standards
- **Deployed through GitOps** — You updated Canopy to use the FP8-quantized Llama 3.2 3B model and pushed changes through your CI/CD pipeline

### What RDU Gained

By moving to an on-premises quantized model, Redwood Digital University achieved several critical wins:

| Benefit | Impact |
|---------|--------|
| **Data Sovereignty** | Student queries and academic data never leave RDU's infrastructure — no external API calls, no third-party data exposure |
| **Cost Reduction** | The FP8 model uses roughly half the GPU memory of FP16, allowing RDU to serve more students with the same hardware or reduce infrastructure costs |
| **Lower Latency** | On-prem inference eliminates network round-trips to external APIs, resulting in snappier responses for students |
| **Operational Control** | RDU owns the entire stack — no vendor lock-in, no surprise API deprecations, no usage-based pricing surprises |
| **Sustainability** | Smaller models consume less energy per inference, reducing RDU's carbon footprint while maintaining quality 🌳🌳🌳🌳|

The bottom line: RDU now runs a production-grade AI assistant that's faster, cheaper, and keeps student data exactly where it belongs — on campus.

