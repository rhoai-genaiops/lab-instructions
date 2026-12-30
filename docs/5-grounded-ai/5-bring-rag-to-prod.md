# Get prepared for prod

So far we experienced RAG pieces on our workbench or playground. We need to set things up with GitOps for the higher environments, bring more automation, and make sure every component of our RAG system speaks the same "embedding language" — more on that shortly!

## 📊 Deploy Milvus Test & Prod

1. Go back to your workbench 🧑‍🏭

2. Under `genaiops-gitops` folder, we'll create separate configurations for test and prod environments:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/test/milvus
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/prod/milvus
    touch /opt/app-root/src/genaiops-gitops/canopy/test/milvus/config.yaml
    touch /opt/app-root/src/genaiops-gitops/canopy/prod/milvus/config.yaml
    ```

3. Update both `canopy/test/milvus/config.yaml` and `canopy/prod/milvus/config.yaml` with the same configuration:

    **Both TEST and PROD:**

    ```yaml
    chart_path: charts/milvus
    ```

    For now, we're happy with the default Milvus values.

4. Now let's get these configurations deployed! Commit the files to Git:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "📊 ADD - Milvus test & prod vector databases 📊"
    git push
    ```

5. Wait till you see that both Milvus pods are operational, in other words you see `1/1` under `Ready` column:

  ```bash
  oc get po -n <USER_NAME>-test -w
  ```

    <div class="highlight" style="background: #f7f7f7">
    <pre><code class="language-python">
    $ oc get po -n user2-test -w
    NAME                                      READY   STATUS    RESTARTS   AGE
    canopy-backend-6785f999cf-946fx           1/1     Running   0          15m
    canopy-ui-568d7cd989-zsqbx                1/1     Running   0          4h9m
    milvus-test-attu-5dd559c7dd-xtgzc         1/1     Running   0          2m14s
    milvus-test-standalone-67585987cd-k72b7   1/1     Running   0          2m14s
    </code></pre>
    </div>

  _Do `Ctrl + C` to break the watch._

1. Each Milvus deployment includes Attu like we experienced before. If you'd like to take a look at the test one we just deployed 👇

    ```
    https://milvus-test-attu-<USER_NAME>-test.<CLUSTER_DOMAIN>
    ```
    Update the Milvus Address as below to connect:
    
    ```bash
    http://milvus-test.<USER_NAME>-test.svc.cluster.local:19530
    ```

    ![milvus-attu-connect.png](./images/milvus-attu-connect.png)

    As you can see, it's completely empty, but we'll fix that soon in an automated way 🔨  

# 🧮 One Embedding Model for Everyone

Until now, the embedding model ran inside your workbench: `SentenceTransformer("all-MiniLM-L6-v2")` downloaded the model and turned text into vectors right there in the notebook.

In production, there are several components that need embeddings:

- the **ingestion pipeline** embeds every chunk of every new document before storing it in Milvus
- the **Canopy backend** embeds every user question before searching Milvus for the closest chunks

They must use **exactly the same model** — vectors from different models live in different "spaces" and can't be compared. So rather than letting each component download and run its own copy, the platform **serves the embedding model once**, just like our LLMs. There is already `all-MiniLM-L6-v2` deployed from the [Red Hat AI model catalog](https://rh-ai.<CLUSTER_DOMAIN>/ai-hub/models/catalog/other_models/RedHatAI%252Fall-MiniLM-L6-v2/overview) as an `LLMInferenceService` in the `ai501` namespace. Every component calls it through the same OpenAI-compatible API:

```
https://all-minilm-l6-v2-kserve-workload-svc.ai501.svc.cluster.local:8000/v1/embeddings
```

Same model as in your notebooks, so nothing changes in the results but also nobody needs to bundle the model anymore like we did with the notebook.

# Try the production flow in a notebook

There is one more notebook we'd like to go through before we automate things: it uses the served embedding model, stores the chunk text alongside the vectors in Milvus, and introduces Milvus **aliases** — the trick that lets Canopy always search the `latest` documents without code changes.

Head over to your workbench and follow `experiments/5-rag/4-serving-embeddings.ipynb` notebook.

When you are done, let's enable some automation for RDU students 🌳📚
