# 🔄 Update Canopy to Use On-Prem Models

Now that we have a model running locally, it's time to connect Canopy to it. Canopy's backend talks to models through the OpenAI-compatible API, so switching to TinyLlama is just a matter of changing the endpoint and the model name in its configuration. And since our guardrails sit between the backend and the model, we'll point them to TinyLlama as well.

## 🌳 Point Canopy to TinyLlama

1. In the **OpenShift Console**, go to **Ecosystem** → **Helm** (make sure you are in the `<USER_NAME>-canopy` project). On the **Helm releases** tab, click the kebab menu (⋮) next to `canopy-backend` and select **Upgrade**.

    ![tiny-backend-upgrade.png](./images/tiny-backend-upgrade.png)

2. Let's evaluate the summarization use case with the new model. Switch to the **YAML view** and update the `summarization` block (and lower `max_tokens` because TinyLlama can't handle as much as before 😅). The model lives in the same namespace as the backend, so its short service name is enough:

    ```yaml
    summarization:
      enabled: true
      mlflow_prompt_version: latest
      mlflow_prompt: summarization
      endpoint: 'http://tinyllama-predictor:8080/v1' # 👈 UPDATE this ❗️❗️❗️
      model: tinyllama # 👈 UPDATE this ❗️❗️❗️
      max_tokens: 512 # 👈 ADD this ❗️❗️❗️
    ```

    And since the chat goes through the guardrails, update the model name in the `guardrails` block too:

    ```yaml
    guardrails:
      enabled: true
      endpoint: http://canopy-guardrails/v1
      model: tinyllama # 👈 UPDATE this ❗️❗️❗️
      config: canopy-guardrails
    ```

3. Click **Upgrade** to apply the changes.

4. Remember the flow from the Honor Code chapter: with guardrails on, the backend sends each chat message to NeMo Guardrails, and NeMo calls the model once the input rails pass. So NeMo needs to know about TinyLlama too. Back in **Ecosystem** → **Helm**, click the kebab menu (⋮) next to the `nemo-guardrails-orchestrator` release (the one you installed in the Honor Code chapter), select **Upgrade**, and in the YAML view set the model NeMo calls:

    ```yaml
    llm:
      model: tinyllama # 👈 UPDATE this ❗️❗️❗️
      baseUrl: http://tinyllama-predictor:8080/v1 # 👈 UPDATE this ❗️❗️❗️
    ```

    Leave the `judge` block as it is: the LLM judge behind the "self check input" rail keeps using Llama 3.2, which is much better at judging than TinyLlama.

5. Click **Upgrade**. NeMo restarts with the new configuration in a few seconds.

### 🌳 Test Canopy with the New Model

Once the backend and the guardrails are back up, let's verify Canopy can communicate with the on-prem model.

1. Go to [Canopy UI](https://canopy-ui-<USER_NAME>-canopy.<CLUSTER_DOMAIN>) and test summarization. You can copy the text about Turkish tea from the previous chapters if you wish ☕️

   And please be patient. TinyLlama is doing its best for you 🦙🏋️‍♀️♥️

2. You should receive a response from TinyLlama. Notice how the response style and capabilities might differ from Llama 3.2 3B. That's expected given the smaller model size.

> **Observation**: TinyLlama responses may be less sophisticated (and slower) than larger models running on GPUs, but is often a whole lot cheaper as it runs on CPU. This is the trade-off you make for CPU-only deployment.

3. Compare the responses to what you experienced with the cloud-hosted model. Consider:
   - **Response quality**: Are answers still helpful and accurate?
   - **Response time**: How does latency compare?

    You can compare the Canopy in your experimentation area with the Canopy in your test environment. Since we haven't touched our GitOps configuration, `test` and `prod` are still using the cloud model. You can access the test Canopy by clicking [here](https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>) or copying the below URL to your favourite browser:

    ```bash
    https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>
    ```

## 📊 Performance Considerations

Running models on CPU introduces different performance characteristics:

| Metric | Cloud Endpoint | On-Prem CPU |
| ------ | -------------- | ----------- |
| Time to First Token | ~100-500ms | ~1-3 seconds |
| Tokens per Second | 50-100+ | 5-15 |
| Concurrency | High | Limited |
| Data Privacy | External | Full control |

For development and testing, CPU inference is perfectly acceptable. For production workloads with higher traffic, you'll want to revisit GPU allocation or consider model optimization techniques 😉

You found a way to keep the student data completely within your infrastructure. But are your fellow students and professors going be happy with this?

Let's look into model optimization and compression before we settle with TinyLlama actually 🦙🌿
