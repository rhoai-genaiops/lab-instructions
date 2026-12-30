# 🚀 Deploy to Canopy

Time to put this new model to work in Canopy!

You did the experimenting in your canopy notebooks, and the model is saved in your Model Registry. For the higher environments, we won't click it into a namespace by hand: you'll publish it **through Models-as-a-Service** with GitOps, exactly like the platform team did with the Llama models in the previous chapter. Then Canopy's test environment calls it with the key it already has. 🎟️

## 📚 Your model in the Model Registry

In the previous notebook you pushed your model to the Model Registry, let's go and take a look at how it looks like!

1. Go to OpenShift AI Dashboard -> **AI hub** -> **Models** -> **Registry** tab. Your `<USER_NAME>-registry` is already selected.

  ![model-registry](images/model-registry.png)

2. In here you can see the model you just created a modelcar🚗 for: your newly fine tuned model!

  Click the latest version (`0.0.1`) and have a look at the **Model location** URI on the **Details** tab: `oci://image-registry.openshift-image-registry.svc:5000/<USER_NAME>-canopy/socratic-model:0.0.1`. That's where the model lives, as a container image in the cluster's own registry. You can also see the metadata and details you attached to the model 🤩

  ![uri-copy](images/uri-copy.png)

## 🔧 Publish it as a service

> 🔧 **Persona Focus: The AI Engineer**

To publish a model through MaaS you need three things, the same three you saw in chapter 11: the model served behind the MaaS gateway (an `LLMInferenceService`), a `MaaSModelRef` that registers it, and a `MaaSAuthPolicy` that says who may call it. Our `maas-model` Helm chart bundles them, with vLLM on CPU (the same arguments idea as TinyLlama in chapter 9). Your model is small enough to run without a GPU.

We'll publish it from your **toolings** namespace: the model is a shared service now, not part of one environment, and with MaaS nobody needs to know where it runs anyway.

1. In your workbench, create a folder for it:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/toolings/socratic-model
    touch /opt/app-root/src/genaiops-gitops/toolings/socratic-model/config.yaml
    ```

2. Add this to `toolings/socratic-model/config.yaml`:

    ```yaml
    chart_path: charts/maas-model
    USER_NAME: <USER_NAME>
    ```

    The chart's defaults point at the modelcar you just pushed (`socratic-model`, version `0.0.1`) and give the pod 2-4 CPUs and 6-8 GiB of memory. Have a look at the [chart's values](https://github.com/rhoai-genaiops/genaiops-helmcharts/tree/main/charts/maas-model) if you're curious.

3. Push it:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🧑‍🏫 Publish the Socratic tutor through MaaS"
    git push
    ```

4. In [Argo CD](https://argocd-server-<USER_NAME>-toolings.<CLUSTER_DOMAIN>), a new `socratic-model` application appears. Loading the model on CPU takes a few minutes. Then check it:

    ```bash
    oc get llminferenceservice,maasmodelref -n <USER_NAME>-toolings
    ```

    The model should be `READY` and the `MaaSModelRef` will show `Pending`. Sounds familiar? Nobody has a subscription to it yet. 😉

## 👩‍💼 Give it a budget

> 👩‍💼 **Persona Focus: The Service Admin**

Canopy's test environment uses its own subscription, `<USER_NAME>-canopy-test`. Add your model to it.

1. Open `genaiops-gitops/toolings/maas-subscription-test/config.yaml` and add the `socratic-model` to the list of models. Keep the two Llama models: the list replaces the chart's defaults as a whole.

    ```yaml
    models:
      - name: llama32
        namespace: ai501
        tokensPerMinute: 200000
      - name: llama32-fp8
        namespace: ai501
        tokensPerMinute: 200000
      - name: socratic-model                  # 👈 add this ❗️❗️❗️
        namespace: <USER_NAME>-toolings       # 👈 add this ❗️❗️❗️
        tokensPerMinute: 50000                # 👈 add this ❗️❗️❗️
    ```

2. Push it:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git add . && git commit -m "🎟️ Socratic tutor in the test subscription" && git push
    ```

3. Once Argo CD has synced, the `MaaSModelRef` turns `Ready`, and your model shows up with the others:

    ```bash
    curl -s https://maas.<CLUSTER_DOMAIN>/v1/models -H "Authorization: Bearer $(oc whoami -t)" | python3 -m json.tool | grep '"id"'
    ```

    ```
    "id": "publishers/ai501/models/llama32",
    "id": "publishers/ai501/models/llama32-fp8",
    "id": "publishers/<USER_NAME>-toolings/models/socratic-model",
    ```

    The Canopy test key you created in chapter 11 belongs to this subscription, so Canopy can call the new model right away: no new key needed.

## Socratic Canopy

![meme.jpg](images/meme.jpg)

Let's get this Socratic tutor fully set up in Canopy!

1. Firstly, let's create the system prompt for our Socratic Tutor. Go to OpenShift AI Dashboard > **Gen AI studio** > **Prompts** and select the **`<USER_NAME>-toolings`** project.

2. Click **Create prompt**, name it `socratic-tutor`, keep the **Text** prompt type and use below prompt, then click **Create**:

    ```bash
    You are a Socratic tutor. Your role is to guide students to discover answers themselves through thoughtful questions rather than providing direct answers. Ask clarifying questions, prompt critical thinking, and help students explore different angles of their question.
    ```
  ![socratic-tutor-prompt.png](./images/socratic-tutor-prompt.png)

3. Then go to `genaiops-gitops/canopy/test/backend/config.yaml` and add the new feature flag at the end. Keep the rest of the file as it is: the `modelApiKey` from chapter 11 already gives the backend Canopy's test key.

    ```yaml
    socratic-tutor:    # 👈 Add this ❗︎❗︎
      enabled: true    # 👈 Add this ❗︎❗︎
      endpoint: "https://maas.<CLUSTER_DOMAIN>/v1"   # 👈 Add this ❗︎❗︎
      model: publishers/<USER_NAME>-toolings/models/socratic-model   # 👈 Add this ❗︎❗︎
      mlflow_prompt: socratic-tutor   # 👈 Add this ❗︎❗︎
      mlflow_prompt_version: latest   # 👈 Add this ❗︎❗︎
      temperature: 0.9    # 👈 Add this ❗︎❗︎
      max_tokens: 1500    # 👈 Add this ❗︎❗︎
    ```

4. Commit to git:

  ```bash
  cd /opt/app-root/src/genaiops-gitops
  git pull
  git add .
  git commit -m "🤔 Add the Socratic Tutor feature 🤔"
  git push
  ```

5. Open up [Canopy in test](https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>), select Socratic Tutor in the left menu and try asking some questions, for example `What is 12 times 7?`.  

_(Note that the tutor might be a bit slow, this is because it's running on CPU 🙈)_

  ![tutor-in-action](images/tutor-in-action.png)

Congratulations! 🎉  

You have now gone through the full flow of tuning a model and offering it as a service, not a small feat: published by you as the AI Engineer, governed by you as the Service Admin, and consumed by Canopy through the same MaaS gateway as the shared models. 

Next step is to automate all of this so that your model gets updated with the click of a button (or merge of a PR).  
That would be something we call a Continous Training (CT) pipeline and is covered extensively in [**AI500 MLOps Enablement with Red Hat AI Enterprise**](https://www.redhat.com/en/services/training/ai500-mlops-practices-with-red-hat-openshift-ai) if you are interested.
