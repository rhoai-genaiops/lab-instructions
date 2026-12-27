# Take it to the Prod _securely!_

## Sealed Secrets

When we say GitOps, we say _"if it's not in Git, it's NOT REAL"_. But how are we going to store our sensitive data like API Keys in Git repositories, where many people can access?! Sure, Kubernetes provides a way to manage secrets, but the problem is that it stores the sensitive information as a base64 string - anyone can decode a base64 string! Therefore, we cannot store `Secret` manifest files openly. We use an open-source tool called Sealed Secrets to address this problem.

Sealed Secrets allows us to _seal_ Kubernetes secrets by using a utility called `kubeseal`. The `SealedSecrets` are Kubernetes resources that contain encrypted `Secret` object that only the controller can decrypt. Therefore, a `SealedSecret` is safe to store even in a public repository.

### Sealed Secrets in action

We are going to create a sealed secret that contains our API key, and let Sealed Secrets application to turn it into a regular OpenShift secret in our namespace. Then, Llama Stack can read the API Key from that secret and use it. 

In order to do that, we need to give what is the secret that it needs to seal:

1. Go back to your workbench and first expose your API Key to a variable:
   
    ```bash
    api_token="paste-your-key-from-MaaS-here"
    ```

    Then run the below command:

    ```bash
    cat << EOF > /tmp/test-api-token.yaml
    apiVersion: v1
    data:
      api_token: "$(echo -n ${api_token} | base64 -w0)"
    kind: Secret
    metadata:
      name: llama-fp8-maas-token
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
      name: llama-fp8-maas-token
      namespace: <USER_NAME>-test
    spec:
      encryptedData:
        api_token: AgAj3JQj+EP23pnzu...
    ...
    </code></pre></div>

4. We want to grab the results of this sealing activity, in particular the `encryptedData` so we can add it to git. We have already written a <span style="color:blue;">[helper helm chart](https://github.com/redhat-cop/helm-charts/tree/master/charts/helper-sealed-secrets)</span> that can be used to add sealed secrets to our cluster in a repeatable way. We'll provide the `encryptedData` values to this chart in the next step.

    ```bash
    cat /tmp/sealed-test-api-token.yaml| grep api_token
    ```

    <div class="highlight" style="background: #f7f7f7">
    <pre><code class="language-yaml">
        api_token: AgAj3JQj+EP23pnzu...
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
    ```

    Then, extend the `config.yaml` file with the encrypted password you got previously:

    ```yaml
    secrets:
      # Additional secrets can be added to this list when necessary
      - name: llama-fp8-maas-token
        type: Opaque
        data:
          api_token: AgAj3JQj+EP23pnzu...
    ```

6. Let's push these changes and make sure the API key is in the test environment before we ask Llama Stack to consume it from there.

  ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🤫 ADD - sealed secret for API token 🤫"
    git push
    ```

### 👩‍🏫 Update Canopy 

Well, test first. 

1. Open `genaiops-gitops/canopy/test/ogx/config.yaml` and let Llama Stack know where to get the API token. Also, we need to provide the model name and the endpoint URL we get from LiteMaaS. Update it by adding the model to the list:

    ```yaml
    ---
    chart_path: charts/llama-stack-operator-instance
    models:
      - name: "llama32"
        url: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      - name: "llama32-fp8"   
        url: "http://llama-32-fp8-predictor.ai501.svc.cluster.local:8080/v1" 
      - name: "Llama-3.2-3B-Instruct-FP8"     # 👈 ADD THIS ❗︎❗︎
        url: "https://litemaas-litellm-<USER_NAME>-maas.<CLUSTER_DOMAIN>/v1" # 👈 ADD THIS ❗︎❗︎❗︎❗︎
    rag:                  
      enabled: true
    mcp:                
      enabled: true 
    sealed_secrets:  # 👈 ADD THIS ❗︎❗︎❗︎❗︎
      enabled: true    # 👈 ADD THIS ❗︎❗︎❗︎❗︎
      secretName: llama-fp8-maas-token  # 👈 ADD THIS ❗︎❗︎❗︎❗︎
    ```

  Yes, you are very right to think _why we are pushing an API key to Git? I don't think this is right!_, and we totally agree with you. We'll come to secret management conversation, promise!


3. Now let's update the `backend`. Open up `genaiops-gitops/canopy/test/backend/config.yaml` and change every `llama32-fp8` to `Llama-3.2-3B-Instruct-FP8` from MaaS (same model, just exposed through the MaaS gateway).

    ```yaml
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    summarization:
      enabled: true
      model: vllm-Llama-3.2-3B-Instruct-FP8/Llama-3.2-3B-Instruct-FP8 # 👈 Update this  ❗︎❗︎
      endpoint: "http://llama-stack-service:8321/v1"
      mlflow_prompt: summarization
      mlflow_prompt_version: latest
    information-search:
      enabled: true
      endpoint: "http://llama-stack-service:8321/v1"
      model: vllm-Llama-3.2-3B-Instruct-FP8/Llama-3.2-3B-Instruct-FP8 # 👈 Update this  ❗︎❗︎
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
      model: llama32
      config: canopy-guardrails
    student-assistant: 
      enabled: true
      model: vllm-Llama-3.2-3B-Instruct-FP8/Llama-3.2-3B-Instruct-FP8 # 👈 Update this  ❗︎❗︎
      temperature: 0.1
      vector_db_id: latest
      mcp_calendar_url: "http://canopy-mcp-calendar-mcp-server:8080/sse"
      mlflow_prompt: student-assistant
      mlflow_prompt_version: latest        
    ```

4. Now let's push the changes:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🎄 Add FP8 from MaaS 🎄"
    git push
    ```

    Do you remember what happens when we make a change in the backend? Yes! Evaluation pipeline kicks off! Navigate to OpenShift console > Pipelines > Pipeline Runs under `<USER_NAME>-toolings` namespace and observe the evaluations. 

5. If you wish, you can follow the same steps for **prod** files to move production Canopy to MaaS as well!

---

**What we just did:** We practiced secure GitOps by using Sealed Secrets to safely store our API token in Git — encrypted so only the cluster can decrypt it. Then, by updating the backend configuration to point to the MaaS-served model (`Llama-3.2-3B-Instruct-FP8`), we seamlessly switched our application to consume the model through the LiteLLM gateway — without changing any application code. The push to Git automatically triggered the evaluation pipeline, ensuring our model swap is validated before deployment. This is GitOps done right: everything in Git, secrets included, but protected.
