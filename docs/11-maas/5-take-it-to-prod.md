# Take it to the Prod _securely!_

## Sealed Secrets

When we say GitOps, we say _"if it's not in Git, it's NOT REAL"_. But how are we going to store our sensitive data like API Keys in Git repositories, where many people can access?! Sure, Kubernetes provides a way to manage secrets, but the problem is that it stores the sensitive information as a base64 string - anyone can decode a base64 string! Therefore, we cannot store `Secret` manifest files openly. We use an open-source tool called Sealed Secrets to address this problem.

Sealed Secrets allows us to _seal_ Kubernetes secrets by using a utility called `kubeseal`. The `SealedSecrets` are Kubernetes resources that contain encrypted `Secret` object that only the controller can decrypt. Therefore, a `SealedSecret` is safe to store even in a public repository.

### Sealed Secrets in action

We are going to create a sealed secret that contains Canopy's API key for the test environment, and let the Sealed Secrets controller turn it into a regular OpenShift Secret in our test namespace. Then the Canopy backend reads the key from that Secret, just like it did in the experimentation environment.

In order to do that, we need to give what is the secret that it needs to seal:

1. Test is a different environment, so it gets its own subscription **and** its own key. Why its own subscription? Remember the evaluation pipeline: every backend change in test kicks off GuideLLM, which load-tests Canopy on purpose. Through MaaS, that load test spends real tokens. With one shared subscription, a load test in test would eat the budget of your experiments in canopy. One budget per environment keeps them apart. 👩‍💼

    Put your Service Admin hat on and request a second subscription for test, with a bigger budget:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/toolings/maas-subscription-test
    cat << 'EOF' > /opt/app-root/src/genaiops-gitops/toolings/maas-subscription-test/config.yaml
    chart_path: charts/maas-subscription
    USER_NAME: <USER_NAME>
    subscription:
      name: canopy-test
      displayName: "Canopy test"
      description: "Canopy in the test environment, including the load tests of the evaluation pipeline"
      priority: 10
    models:
      - name: llama32
        namespace: ai501
        tokensPerMinute: 200000
      - name: llama32-fp8
        namespace: ai501
        tokensPerMinute: 200000
    EOF
    cd /opt/app-root/src/genaiops-gitops
    git add . && git commit -m "🎟️ MaaS subscription for Canopy test" && git push
    ```

    Once Argo CD has synced the new `maas-subscription-test` app, create a key called `canopy-test` in **Gen AI studio** → [**API keys**](https://rh-ai.<CLUSTER_DOMAIN>/maas/keys-and-subs), pick your **`Canopy test (<USER_NAME>)`** subscription and `Use max value of 90 days` as expiration, just like before. Then go back to your workbench and expose it to a variable:

    ```bash
    api_token="paste-your-canopy-test-key-here"
    ```

    Then run the below command:

    ```bash
    cat << EOF > /tmp/test-api-token.yaml
    apiVersion: v1
    data:
      api_key: "$(echo -n ${api_token} | base64 -w0)"
    kind: Secret
    metadata:
      name: canopy-maas-key
    EOF
    ```

2. Use `kubeseal` command line to seal the secret definition. This will encrypt it using a certificate stored in the controller running inside the cluster. This has already been deployed for you as only one instance can exist per cluster.

    <p class="warn">
        ⛷️ <b>NOTE</b> ⛷️ - If you get an error "Error: cannot get sealed secret service: Unauthorized" from running the Kubeseal command, just re-login to OpenShift and run the command again. 
    </p>

    ```bash
    export CLUSTER_DOMAIN=<CLUSTER_DOMAIN>
    oc login --server=https://api.${CLUSTER_DOMAIN##apps.}:6443 -u <USER_NAME> -p <PASSWORD>
    ```

    ```bash
    kubeseal < /tmp/test-api-token.yaml > /tmp/sealed-test-api-token.yaml \
    -n <USER_NAME>-test \
    --controller-namespace ai501 \
    --controller-name sealed-secrets \
    -o yaml
    ```

3. Verify that the secret is sealed:

    ```bash
    cat /tmp/sealed-test-api-token.yaml
    ```

    We should now see the secret is sealed, so it is safe for us to store in our repository. It should look something a bit like this, but with a longer output.

    <div class="highlight" style="background: #f7f7f7">
    <pre><code class="language-yaml">
    apiVersion: bitnami.com/v1alpha1
    kind: SealedSecret
    metadata:
      creationTimestamp: null
      name: canopy-maas-key
      namespace: <USER_NAME>-test
    spec:
      encryptedData:
        api_key: AgAj3JQj+EP23pnzu...
    ...
    </code></pre></div>

4. We want to grab the results of this sealing activity, in particular the `encryptedData` so we can add it to git. We have already written a <span style="color:blue;">[helper helm chart](https://github.com/redhat-cop/helm-charts/tree/master/charts/helper-sealed-secrets)</span> that can be used to add sealed secrets to our cluster in a repeatable way. We'll provide the `encryptedData` values to this chart in the next step.

    ```bash
    cat /tmp/sealed-test-api-token.yaml | grep api_key
    ```

    <div class="highlight" style="background: #f7f7f7">
    <pre><code class="language-yaml">
        api_key: AgAj3JQj+EP23pnzu...
    </code></pre></div>

5. Open up `genaiops-gitops/canopy/test` and create a folder called `sealed-secrets`, and a `config.yaml` file under it.

    ```bash
    mkdir /opt/app-root/src/genaiops-gitops/canopy/test/sealed-secrets
    touch /opt/app-root/src/genaiops-gitops/canopy/test/sealed-secrets/config.yaml
    ```

6. Open up the `sealed-secrets/config.yaml` file and paste the below yaml to `config.yaml`.

    First, copy below:

    ```yaml
    ---
    repo_url: https://github.com/redhat-cop/helm-charts.git
    chart_path: charts/helper-sealed-secrets
    target_revision: main
    ```

    Then, extend the `config.yaml` file with the encrypted password you got previously:

    ```yaml
    secrets:
      # Additional secrets can be added to this list when necessary
      - name: canopy-maas-key
        type: Opaque
        data:
          api_key: AgAj3JQj+EP23pnzu...
    ```

7. Let's push these changes and make sure the API key is in the test environment before we ask the backend to use it.

  ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🤫 ADD - sealed secret for API token 🤫"
    git push
    ```

8. Check that the Secret arrived in your test namespace (the controller decrypted it for you):

    ```bash
    oc get secret canopy-maas-key -n <USER_NAME>-test
    ```

### 👩‍🏫 Update Canopy

Well, test first.

1. NeMo first. Open `genaiops-gitops/canopy/test/nemo-guardrails-orchestrator/config.yaml` and point its main model at MaaS with the key, like you did in canopy:

    ```yaml
    ---
    chart_path: charts/nemo-guardrails-orchestrator
    apiKeySecret:                 # 👈 add this block ❗️❗️❗️
      name: canopy-maas-key
      key: api_key
    llm:
      baseUrl: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
    ```

    You added the `llm` block in chapter 10 for the FP8 model: just update its two values.

2. Then open `genaiops-gitops/canopy/test/backend/config.yaml`. Add the `modelApiKey` block and point the features at MaaS, with the MaaS model IDs. Keep your own `vector_db_id` values and the rest of your file as it is:

    ```yaml
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    modelApiKey:                  # 👈 add this block ❗️❗️❗️
      secretName: canopy-maas-key
      key: api_key
    summarization:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      mlflow_prompt: summarization
      mlflow_prompt_version: latest
    information-search:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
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
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      config: canopy-guardrails
    student-assistant:
      enabled: true
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"          # 👈 update this ❗️❗️❗️
      model: publishers/ai501/models/llama32-fp8            # 👈 update this ❗️❗️❗️
      temperature: 0.1
      vector_db_id: latest
      mcp_url: "http://mcp-gateway-data-science-gateway-class:8080/mcp"
      mlflow_prompt: student-assistant
      mlflow_prompt_version: latest
    ```

3. Now let's push the changes:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🎄 Canopy test goes through MaaS 🎄"
    git push
    ```

    Do you remember what happens when we make a change in the backend? Yes! Evaluation pipeline kicks off! Navigate to OpenShift Console > `Pipelines` > `Pipelines` > **PipelineRuns** tab in the `<USER_NAME>-toolings` project and observe the evaluations.

4. Open the [Canopy UI in test](https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>) and give the Student Assistant a spin.

5. If you wish, you can follow the same steps for **prod**: its own subscription and `canopy-prod` key, a sealed secret sealed for `<USER_NAME>-prod`, and the same NeMo and backend changes in `canopy/prod`.

---

**What we just did:** We practiced secure GitOps by using Sealed Secrets to safely store Canopy's API key in Git, encrypted so only the cluster can decrypt it. Then, by pointing the backend at the MaaS endpoint and model IDs, we switched Canopy to consume the shared models through the MaaS gateway, with its own key and inside its own token budget, without changing any application code. The push to Git triggered the evaluation pipeline, so the switch is validated before it goes any further. This is GitOps done right: everything in Git, secrets included, but protected.
