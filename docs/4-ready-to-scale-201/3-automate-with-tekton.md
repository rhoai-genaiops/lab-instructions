# Automatically trigger on git changes

Now that we have successfully ran our evaluation pipeline (🎉), we would like it to run automatically everytime we make a change to our evaluation tests, prompts, or backend.  
To do this, we can create a Tekton pipeline with a git hook to the relevant endpoints. This Tekton pipeline will then trigger our evaluation kubeflow pipeline (that we just ran manually).

## Install Pipeline Server

We also need to set up our pipeline server for our `toolings` namespace, but this time we will do it with ArgoCD.

1. Like before, open your workbench in the `<USER_NAME>-canopy` namespace.

2. Let's add a DSPA (which stands for **D**ata **S**cience **P**ipeline **A**pplication, and is our pipeline server) folder and `config.yaml` under `genaiops-gitops/toolings`, you can do that by running these commands:

    ```bash
    mkdir /opt/app-root/src/genaiops-gitops/toolings/dspa
    touch /opt/app-root/src/genaiops-gitops/toolings/dspa/config.yaml
    ```
    We don't have any specific settings inside for our DSPA, let's add it to the `config.yaml` in the next step

3. Inside of `genaiops-gitops/toolings/dspa/config.yaml` add this:

    ```yaml
    ---
    chart_path: charts/dspa
    ```

4. Let's push the changes for Argo CD to pick it up.

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git add .
    git commit -m  "🪈 Set up our pipeline server 🪈"
    git push 
    ```
5. As soon as it's ready, you can go to `OpenShift AI` -> `Projects` -> `<USER_NAME>-toolings` -> `Pipelines` and see that the pipeline server is up. OpenShift AI already adds a few ready-made AutoML and AutoRAG pipelines here, and you can import your own:  

    ![dspa-ready](images/dspa-ready.png)

Great, now you are all set up!  

## Trigger our Kubeflow pipeline through a Tekton pipeline

Now we are ready to set up automatic runs of our Kubeflow pipeline!  
We will be triggering it from a Tekton Pipeline, where we both will have a step for our MLflow evals and for GuideLLM.  

1. Let's deploy the Tekton pipeline through ArgoCD. Start by running: 

    ```bash
    mkdir /opt/app-root/src/genaiops-gitops/toolings/evaluation-pipeline
    touch /opt/app-root/src/genaiops-gitops/toolings/evaluation-pipeline/config.yaml
    ```
    This will create a config file inside `genaiops-gitops/toolings/evaluation-pipeline`.

2. Open up the `evaluation-pipeline/config.yaml` file and paste the below yaml to config.yaml.

    ```yaml
    ---
    chart_path: charts/canopy-evals-pipeline
    USER_NAME: <USER_NAME>
    CLUSTER_DOMAIN: <CLUSTER_DOMAIN>
    kfp:
      backendUrl: http://canopy-backend.<USER_NAME>-test.svc.cluster.local:8000
      llmEndpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000"
    ```

3. And finally commit and push it to git, as it only counts if it's in git 😉

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git add .
    git commit -m "🚄 Evaluation Pipelines 🚄"
    git push
    ```

4. Now let's look at it by going to the OpenShift Console -> `Pipelines` -> `Pipelines`, select the `<USER_NAME>-toolings` project and click `canopy-evals-pipeline`.

    You can see that it starts with a simple `git clone`, followed by starting the Kubeflow pipeline and running a GuideLLM performance test against the `test` backend, side by side.

    It also clones your `genaiops-gitops` repo and has a `raise-pr-to-prod` task at the end. That one only does something when new documents were ingested (you'll set that up in the Grounded AI chapter): it then raises a pull request to bring them to prod. For prompt changes, new eval tests or config changes it just skips, so you won't get a PR for every run.

    ![tekton-pipeline](images/tekton-pipeline.png)

> _If you see 404 when opening Pipelines, wait a few seconds or refresh; the page loads once the Pipelines plugin is ready._

5. Great, we have our pipeline! However, so far we would still need to trigger it manually, the only difference from before is that we now trigger a Tekton pipeline that then triggers our Kubeflow pipeline and nothing more...

    ![super-important-meme](images/super-important-meme.jpg)

    To get some use of our Tekton pipeline, let's make it trigger automatically from git changes in our repos.  
    Start by going to Gitea.

6. Inside of Gitea, navigate to your `evals` repository. Go to Settings.

    ![gitea-evals-settings.png](./images/gitea-evals-settings.png)

7. Click `Webhooks` > `Add` and choose Gitea.

    ![gitea-evals-webhook.png](./images/gitea-evals-webhook.png)

8. Enter the URL below for the Pipeline Event Listener and click `Add Webhook`

    ```bash
    http://el-canopy-evals-event-listener.<USER_NAME>-toolings.svc.cluster.local:8080
    ```

    ![githook](images/githook.png)

9. We also need to trigger our evals whenever there is a change in the system. Let's say we change something in the settings, add a new feature, etc, we need to asses the system again. So let's add the webhook for `genaiops-gitops` repo too. That is where we keep the externalized backend config.

    But don't worry, we won't be triggering the pipeline for _every push_ to GitOps repo. We have an [interceptor config](https://github.com/rhoai-genaiops/genaiops-helmcharts/blob/main/charts/canopy-evals-pipeline/templates/triggers/triggers.yaml#L83) that triggers the pipeline **only** when there is change in `canopy/test/backend/config.yaml` file.

    ![webhook-gitops.png](./images/webhook-gitops.png)

10. And lastly we need to do the same for **prompts** 💥💥💥 

    Go to your code-server workbench, and open up the `experiments/4-ready-to-scale-201/3-mlflow-webhook.ipynb` and run the first 3 code cells. It will create a webhook on MLflow side, when you add a new prompt, it will trigger the Tekton pipeline.

    ![mlflow-webhook-notebook.png](./images/mlflow-webhook-notebook.png)

11. After you are done running the cells, let's test it by going to OpenShift AI Dashboard > Gen AI studio > Prompts and select `<USER_NAME>-toolings`. Go to `summarization` and Create a new prompt version. 

    ![new-prompt-toolings.png](./images/new-prompt-toolings.png)

12. Observe that the Tekton pipeline has kicked off (OpenShift Console -> `Pipelines` -> `Pipelines` -> `canopy-evals-pipeline` -> `PipelineRuns`). Now, as the human in the loop, you can not just test the Canopy in the test environment, but also see the eval results and decide whether this prompt is good to go to production.

    ![new-prompt-eval-pipeline.png](./images/new-prompt-eval-pipeline.png)

13. While the pipeline runs, let's set up a **Community Plugin** on the OpenShift AI dashboard to access the GuideLLM results. The evaluation results will show up in Agent traces, and the GuideLLM results are stored in the `test-results` bucket. **Brewet** lets us browse that bucket without leaving the dashboard.

    <p class="warn">
    💡 Community plugins add new features to the OpenShift AI dashboard at the pace of AI. They are maintained by the community, and you can read more about them at the Field Trips section.
    </p>

    Go to **Community plugins** > **Brewet** > **Settings**, select **`<USER_NAME>-toolings`** as the project and click **Set Up Brewet**.

    ![brewet-settings.png](./images/brewet-settings.png)

    Select **`test-results`** as the Data Connection and click **Next**.

    ![brewet-setup-1.png](./images/brewet-setup-1.png)

    Keep the defaults on **PVC Selection** and **Configuration** by clicking **Next**, and click **Create** on the **Review** page.

    ![brewet-setup-review.png](./images/brewet-setup-review.png)

14. When the pipeline finishes, in OpenShift AI Dashboard, go to `Observe & monitor` > `Agent traces` > select **<USER_NAME>-toolings** as the project > `summarization` > `Evaluation runs` and check the latest evaluation result based on your latest prompt. 

    ![eval-results.png](./images/eval-results.png)

    And you can also check the GuideLLM results stored in the S3 bucket as an artifact under the `test-results` bucket. 

    Go to **Community plugins** > **Brewet** > **Storage** > **Storage Browser**, select **`<USER_NAME>-toolings`** as the project and **`test-results`** as the **Location**. The GuideLLM reports are in the `latest` folder: click the 👁️ icon to preview one, or download it.

    ![brewet-guidellm-results.png](./images/brewet-guidellm-results.png)

Congratulations! 🎉  

You have now added evals pipelines to your mlflow and eval repo, so whenever you update your evaluations or prompts, you will run through the tests.

_In practice we would also run the tests whenever we build a new backend, but since we are using pre-built backend images, we are skipping that for now._

Are we happy with the results? Yes? Awesome! The next question then; how are we going to production now?

## How to take the prompt changes to production?

You ran your evals, you look at the GuideLLM results, everything looks good enough for production as well. So how to we can update the system prompt in production in a way that we have visibility of what changed and easy to rollback in case of a problem.

1. You decided take your latest prompt version for `summarization`. We'll do this by moving `prod` alias to that version. Adding an alias to the prompt will trigger a pipeline to update our GitOps repository with the ID of that prompt. So we know what is on production and when. By knowing its ID, we can easily rollback to the previous ID cause it'll be stored in Git commit history.

    In order to do this, let's add another pipeline to our toolings by creating a folder called `prompt-promotion-pipeline`. 

    Let's deploy the Tekton pipeline through Argo CD. Start by running: 

    ```bash
    mkdir /opt/app-root/src/genaiops-gitops/toolings/prompt-promotion-pipeline
    touch /opt/app-root/src/genaiops-gitops/toolings/prompt-promotion-pipeline/config.yaml
    ```

    This will create a config file inside `genaiops-gitops/toolings/prompt-promotion-pipeline`.

2. Open up the `prompt-promotion-pipeline/config.yaml` file and paste the below yaml to config.yaml.

    ```yaml
    ---
    chart_path: charts/prompt-promotion-pipeline
    USER_NAME: <USER_NAME>
    CLUSTER_DOMAIN: <CLUSTER_DOMAIN>

3. And again commit and push it to git:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git add .
    git commit -m "🌊 Prompt Promotion Pipelines 🌊"
    git push
    ```

    Check OpenShift Console -> `Pipelines` -> `Pipelines` -> `<USER_NAME>-toolings` -> `prompt-promotion-pipeline` that was synced by Argo CD.

    ![prompt-promotion-pipeline.png](./images/prompt-promotion-pipeline.png)

4. Go back to the notebook you were (`experiments/4-ready-to-scale-201/3-mlflow-webhook.ipynb`), just to run the last cell to add the webhook definition to MLFlow strictly to trigger when a new alias is added to the prompt versions.

    ![mlflow-webhook-notebook2.png](./images/mlflow-webhook-notebook2.png)


5. Then let's test this out! OpenShift AI Dashboard > Gen AI studio > Prompts and select `<USER_NAME>-toolings` as project. Go to `summarization`, select the latest version, click `Add` next to `Aliases:`, type `prod` and hit `Save aliases`. It moves the `prod` alias from the older version to this one.

    ![add-alias.png](./images/add-alias.png)

    ![add-alia-2.png](./images/add-alias-2.png)

6. Watch that the pipeline is running in OpenShift Console > `Pipelines` > `Pipelines` > under `<USER_NAME>-toolings` project. Open the run and check the `Logs` of `update-prod-prompt`.

    ![prompt-promotion-pipeline-run.png](./images/prompt-promotion-pipeline-run.png)

7. When the pipeline is finished, observe the GitOps repo being updated. Go to [Gitea](https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/genaiops-gitops/) > `genaiops-gitops` and see there is a new commit made by Tekton the Peaceful Cat 🐈

    ![prompt-promotion-git-update.png](./images/prompt-promotion-git-update.png)

8. Lastly, verify the change by accessing to prod Canopy at [https://canopy-ui-<USER_NAME>-prod.<CLUSTER_DOMAIN>/](https://canopy-ui-<USER_NAME>-prod.<CLUSTER_DOMAIN>/) and sending some prompts.

> Alternatively, we could push this change to a branch and raise a PR for another human to approve. In this flow, though, the human review already happens when we assess the evaluation result.


## Adding more eval data

You can grow your evaluation dataset from MLflow traces, just like you did in the [Evaluating with MLflow](1-evaluate-genai-applications.md#evaluating-with-mlflow) section. Each environment stores traces in its own workspace.

For example, to add traces from your production environment to the eval dataset:

1. Go to **OpenShift AI Dashboard** > **Observe & monitor** > **Agent traces** and select `<USER_NAME>-prod`.
2. Open **summarization** > **Traces** and pick a trace.
3. Click **Assess** > **Add expectation** (e.g., `length` = `200`).
4. Click **Add to dataset**. Each project keeps its own datasets, so the first time you do this in `<USER_NAME>-prod`, click **Create dataset** and name it `eval` (the evaluation pipeline looks for a dataset with exactly this name in your `test` and `prod` projects). Then tick `eval` and click **Export**.


### Where are my prompts? Where are my traces?

Follow the numbered steps to see how a prompt change triggers an eval run, where the traces are collected, and where results land for human review.

![where-are-my-prompts.jpg](./images/where-are-my-prompts.jpg)

1. A prompt change in the prompt registry kicks off an eval pipeline run in `toolings` namespace.
2. The pipeline collects eval datasets from three sources: Git, and the trace collections from both `test` and `prod` environments.
3. The eval prompts are sent to the `test` backend, which calls the LLM — new traces are generated in the `test` environment as a result.
4. Eval results are stored in the `toolings` namespace.
5. A human reviews the results before any promotion happens.

----

And with that, we have an end-to-end automated process for changes that is traceable, observable, and ready to grow into more complex use cases. Let’s gooooo! 🚀
