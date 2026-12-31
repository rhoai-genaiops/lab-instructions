## Automate the Flow with Tekton

1. Let's automate this whole flow when there is a new document uploaded to S4! For that we need to deploy a Tekton pipeline to handle triggering the KFP (Kubeflow Pipelines) as well as some surrounding ops tasks (very similar to what we did in Ready to Scale 201).
    In the end, the whole flow will look like this:

    ![doc-ingestion-tekton-flow.png](./images/doc-ingestion-tekton-flow.png)


Let's deploy the Tekton pipeline by creating a folder under `genaiops-gitops/toolings` as below:

  ```bash
  mkdir -p /opt/app-root/src/genaiops-gitops/toolings/doc-ingestion-pipeline
  touch /opt/app-root/src/genaiops-gitops/toolings/doc-ingestion-pipeline/config.yaml
  ```

2. Update the `config.yaml` file:

    ```yaml
    ---
    chart_path: charts/canopy-doc-ingestion-pipeline
    username: <USER_NAME>
    cluster_domain: <CLUSTER_DOMAIN>
    ```

3. Commit and push changes as always.

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🦁 RAG doc ingestion pipeline added 🦁"
    git push
    ```

4. This pipeline will give you a webhook to add to S4 so that when we upload a file, S4 can trigger the Tekton pipeline.  
Go to S4 ([https://s4-<USER_NAME>-toolings.<CLUSTER_DOMAIN>](https://s4-<USER_NAME>-toolings.<CLUSTER_DOMAIN>)), log in with your `<USER_NAME>` and `<PASSWORD>`, go to `Storage Management` and click the bell icon 🔔 next to the `documents` bucket to open `Bucket Notifications`.

    ![s4-webhook-1.png](./images/s4-webhook-1.png)

5. Click `Add Notification` and fill out the form:

    **Endpoint URL:** `http://el-canopy-doc-ingestion-event-listener.<USER_NAME>-toolings.svc.cluster.local:8080`

    **Events:** keep `All object creations` ticked and **untick** `All object removals`: we only care about new files.

    You can click `Test Endpoint` to check that S4 can reach the event listener (heads up: this sends a test event, so it may start a pipeline run too). Then hit `Add Notification`.

    ![s4-webhook-2.png](./images/s4-webhook-2.png)

6. That's it, no restart needed 🙌 From now on, every file created in the `documents` bucket sends an event to the Tekton event listener. The rule is kept by the storage engine itself, so uploads from any S3 tool count, including Brewet.

7. New documents land in `test` automatically, and the eval pipeline checks them. But how do they get to `prod`? Not without a human looking at the results first. Let's ask the eval pipeline to raise a pull request for prod whenever new documents pass the evals in `test`. Open `genaiops-gitops/toolings/evaluation-pipeline/config.yaml` and add:

    ```yaml
    collectionPromotion:   # 👈 Add this
      enabled: true        # 👈 Add this
    ```

    Then push it:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🚀 Promote new collections to prod with a PR 🚀"
    git push
    ```

    The `canopy-evals-pipeline` gets two new tasks: `fetch-gitops-repository` and `promote-collection-to-prod`. They only run when the evals were started by new documents. For prompt changes, new eval tests or config changes they show up as skipped (prompts have their own way to prod: the `prod` alias and the prompt promotion pipeline).

8. Now, you can download yet another syllabus of your choice from [RDU website](https://rdu-website-ai501.<CLUSTER_DOMAIN>) and upload it to the `documents` bucket with Brewet, like before: **Community plugins** > **Brewet** > **Storage** > **Storage Browser**, project **`<USER_NAME>-toolings`**, Location **`documents`**, **Upload**.

    ![brewet-upload](./images/brewet-upload.png)

9. After you upload the PDF, go to OpenShift Console > `Pipelines` > `Pipelines` > `canopy-doc-ingestion-pipeline` > `PipelineRuns` (in your `<USER_NAME>-toolings` project) and observe that a pipeline is triggered.

    ![rag-tekton-pipeline.png](./images/rag-tekton-pipeline.png)

10. And if you go back to the OpenShift AI dashboard > `Develop & train` > `Pipelines` > `Runs` (in `<USER_NAME>-toolings`), you'll see that the `document-intelligence-rag` Kubeflow Pipeline is running:

    ![rag-kfp-pipelinerun.png](./images/rag-kfp-pipelinerun.png)

11. After the pipeline finishes, you'll see an automated push in the `genaiops-gitops` repository. It sets `vector_db_id` in `canopy/test/backend/config.yaml` to the new collection (for example `genaiops_2026_05_25_21_39`) instead of the `latest` alias: a change in Git is what starts our eval pipeline, and prod stays on its pinned collection until you promote it. 

    ![gitea-auto-commit.png](./images/gitea-auto-commit.png)

12. When the eval pipeline is done, the `promote-collection-to-prod` task raises a pull request in your `genaiops-gitops` repo: `🚀 AUTOMATED PR - Promote collection ... to prod 🚀`. It changes only `vector_db_id` in `canopy/prod/backend/config.yaml`. You are the human in the loop: open the evaluation results linked in the PR (`Agent traces` > **<USER_NAME>-toolings** > `information-search` > `Evaluation runs`), and if you're happy with them, click **Merge** in [Gitea](https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/genaiops-gitops/pulls). Argo CD rolls it out and prod Canopy answers from the new documents. 🎉

13. Now we need to think about the evals! What if your evals doesn't cover anything related to the last PDF you uploaded? Feel free to update your evals by for example adding more prompt & expected result pairs (Prompt Engineering Yay!). When you update the dataset, the evals pipeline will be triggered automagically! 

<!-- 
    And what happens when we see an update in `backend`?
    You guessed it, we trigger the evals pipeline! 

    ![trigger-evals.png](./images/trigger-evals.png)

    After the eval pipeline finishes, you can find a PR in `backend` repository to update vector DB ID in production. 

    In the description, you'll see a link to evaluation results. You need to check the results and decide whether to accept this change or go back and do some more test, more data ingestions etc. 
      
    You are the human in the loop here :)

    ![canopy-be-rag-pr.png](./images/canopy-be-rag-pr.png)

    And what if your evals doesn't cover anything related to the last PDF you uploaded?  
    Feel free to update your evals by for example adding more prompt & expected result pairs (Prompt Engineering Yay!). 

    ![prompt-tracker-eval-results.png](./images/prompt-tracker-eval-results.png) -->
