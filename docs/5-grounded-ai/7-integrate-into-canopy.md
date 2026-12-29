# 🌐 Powering Canopy with RAG Capabilities

## Integrate RAG into Canopy

The Canopy backend already has a RAG setup behind a feature flag, we just need to have a good system prompt to tell the system what is this feature about and enable the feature flag.


1. Go to OpenShift AI Dashboard > Gen AI Studio > Prompts under **`<USER_NAME>-toolings`** project.

2. Create a new prompt called `information-search` and use below prompt:

    ```bash
    You are a helpful assistant specializing in document intelligence and academic content analysis.
    ```
    ![information-search-prompt-2.png](./images/information-search-prompt-2.png)

    We will be using the latest prompt for test, so we are always up-to-date, and then we will have an alias (tag) for the prompts which are in prod. We call this alias prod. Don't add it just yet: setting `prod` triggers the prompt promotion pipeline from the previous module, and it can only promote `information-search` once that block exists in the prod config (we add it in the next steps).

3. Then please go to your workbench and open both files `genaiops-gitops/canopy/test/backend/config.yaml` and `genaiops-gitops/canopy/prod/backend/config.yaml`

4. Edit the file to contain the `information-search` feature flag. Feel free to change the prompt, this is a system prompt just like before.

    The backend embeds each question with the shared embedding model and searches the Milvus database of its own environment (`milvus_uri`). Test follows the `latest` alias, so it always sees the newest documents. Prod is pinned to a specific collection — new documents only reach prod after they pass the evals 🛡️

TEST(`genaiops-gitops/canopy/test/backend/config.yaml`)

    ---
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    summarization:
      enabled: true
      model: llama32
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      mlflow_prompt: summarization
      mlflow_prompt_version: latest
    information-search:          # 👈 add this block 📚❗︎❗︎❗︎❗︎❗︎
      enabled: true
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      model: llama32
      milvus_uri: "http://milvus-test:19530"
      vector_db_id: latest
      mlflow_prompt: information-search
      mlflow_prompt_version: latest
    

PROD(`genaiops-gitops/canopy/prod/backend/config.yaml`)

    ---
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    summarization:
      enabled: true
      model: llama32
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      mlflow_prompt: summarization
      mlflow_prompt_version: prod
    information-search:          # 👈 add this block 📚❗︎❗︎❗︎❗︎❗︎
      enabled: true
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      model: llama32
      milvus_uri: "http://milvus-prod:19530"
      vector_db_id: docling_vector_db_genaiops
      mlflow_prompt: information-search
      mlflow_prompt_version: prod
    

5. Push the change to git:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🔨 RAG feature added 🔨"
    git push
    ```

6. Now go back to OpenShift AI Dashboard > Gen AI studio > Prompts > **`<USER_NAME>-toolings`** > `information-search` and add the `prod` alias to your prompt version. The prompt promotion pipeline kicks off and pins prod to this version, just like it did for `summarization` 🐈

7. Open the Canopy UI (https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN> if you have closed it since last time), select the *Information Search* feature in the left menu and ask something like `what is the total credits in Biotechnology program in Redwood Digital University?`

Replace "Biotechnology" in the prompt with the program syllabus you've uploaded to S4. For example, if you uploaded the "Computer Science" syllabus only, update the prompt to say "Computer Science" instead of "Biotechnology."

  ![ask-canopy.png](images/ask-canopy.png)

Congratulations! 🎉  
You now have a fully functioning RAG system where you can ingest complex documents as needed.

Now the question is, are we going to run the pipeline manually every time or do we have a better way to do this? And what about production? Are we going to push without any testing?!

But before that, some evals!

Let's advance to the next section!
