# Eval automation with pipelines

Now that we know how the evaluation works, let's automate it by using pipelines! 🎢  

## The Kubeflow pipeline

We will be using Kubeflow Pipelines as our pipeline framework of choice for running the evaluation.  
Kubeflow pipelines are handy for data science/AI engineering tasks as it is Python based and works nicely with OpenShift AI by displaying the pipeline run inside the OpenShift AI dashboard.


### Set up the environment for Kubeflow Pipelines

As always we'll start in the experimentation environment and develop this automation there. But before we can use Kubeflow Pipelines, we need to install a Data Science Pipeline Server and S4 as lightweight storage option to store pipeline artifacts in our Canopy environment. Yet again, we will use Helm charts for them.

1. Select the project `<USER_NAME>-canopy`.

2. Go to the OpenShift Console > `Ecosystem` > `Helm`, make sure you are on the `<USER_NAME>-canopy` project and select `Create` > `Helm release`.

    ![dspa-helm-1.png](./images/dspa-helm-1.png)

3. Tick `GenAIOps Helm Charts` under `Chart Repositories` and select `S4`. Typing `S4` in the filter box helps you find it quickly.

    ![s4-helm.png](./images/s4-helm.png)

4. After you click `Create`, keep the values the same and click `Create` again.

    ![s4-helm-2.png](./images/s4-helm-2.png)

5. Now do the same for the Helm chart `Dspa`

    ![dspa-helm-2.png](./images/dspa-helm-2.png)

6. Just hit `Create` and wait for the pipeline server to be ready!

    ![dspa-helm-3.png](./images/dspa-helm-3.png)

7. Everything is blue, you are good to continue!
    ![dspa-s4.png](./images/dspa-s4.png)

    > Note: Please restart the workbench by stopping and starting it, closing the browser tab and reopening it is not enough. This is needed because after the DataSciencePipelineApplication (```dspa```) is created, it injects some variables inside of the Workbench configuration that do not get picked up during runtime, so a complete restart is needed.

### Set up evaluation pipeline

Now that we have everything set up to be able to run our pipeline in our experimentation namespace, let's take a look at the code and run it!  
The evaluation pipeline is inside of a repository called `evals`, where both the evaluation tests and pipeline definition are stored together. 

1. To explore it, go back to your workbench and clone the repository :

   ```bash
   cd /opt/app-root/src/
   git clone https://<USER_NAME>:<PASSWORD>@gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/evals.git
   ```

2. Inside, you will find a few folders, one called `evals-pipeline` and one for each usecase that we are going to want to run evaluations on - `summarization` is the only one relevant for us for now, the rest are slight spoilers for the upcoming modules 🤫  

    Open up `evals/summarization/summary_tests.yaml` to see what tests we will run. Make sure to add some of your own examples as well ✍️

    ![summary_test.png](images/summary_tests.png)

    For example:

    ```yaml
      - inputs:
          messages:
              - role: "user"
                content: "The Forest Canopy Structure course at Redwood Digital University covers the vertical layering of forest ecosystems, including the emergent, canopy, understory, and forest floor layers. Each layer supports distinct plant and animal communities adapted to the varying light, temperature, and humidity conditions found at different heights."
          session_id: "test-session-004"
        expectations:
          expected_result: "The course covers forest ecosystem layers - emergent, canopy, understory, and forest floor - each with distinct communities adapted to their light, temperature, and humidity conditions."

    ```

    _**A word of warning from someone who has been burned before:** YAML is a religion that worships the space bar. If you are adding your own evals, please mind the gap. 🥲_

3. The code for the Kubeflow pipeline that is running these evaluations is inside of `evals-pipeline/mlflow_pipeline.py`. Go ahead and open it up and take a look. Near the top of the file (around line 19), edit the variables needed for the `repo_url` argument, as follows:
    ```python
    # 🚨 replace with your own user details and repo URL
    USER_NAME="Your user name"
    PASSWORD="Your password"
    GIT_SERVER="Your Gitea host"  # Without the https://
    ```
    ⚠️ These variables are used at the bottom of the file to build the `repo_url` argument, which is required for your pipeline to clone the `evals` repository and run the tests that you just saw. Make sure to replace those values with your own!


4. Let's push the change:

    ```bash
    cd /opt/app-root/src/evals
    git add .
    git commit -m  "🧑‍⚖️ Update evals pipeline 🧑‍⚖️"
    git push origin main
    ```

5. Now we can run the pipeline! 🙌  

    Just execute this in your terminal:

    ```bash
    cd /opt/app-root/src/evals
    python evals-pipeline/mlflow_pipeline.py
    ```
    You should see an output like this:

    ![trigger-kfp.png](./images/trigger-kfp.png)

    And now navigate to the OpenShift AI dashboard > `Develop & train` > `Pipelines` > `Runs`

    ![running-kfp-pipeline](images/running-kfp-pipeline.png)

6.  After it has finished running, you can see the results in OpenShift AI > `Observe & monitor` > `Agent traces`, in the `<USER_NAME>-canopy` project, experiment `summarization`, under `Evaluation runs` in the left menu.

![summary_eval](./images/summary_eval.png)

In the next section, we will see how to automatically trigger this pipeline on changes like system prompts. 

Also, let's not forget GuideLLM test!
