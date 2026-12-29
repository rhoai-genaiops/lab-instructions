# 🏠 Deploy LLMs On-Prem

Due to data confidentiality requirements, we need to host the model ourselves. Running LLMs in-house keeps sensitive student data within your infrastructure, giving you full control over data governance and compliance.

We know that high-performance inference typically requires dedicated GPU resources. But IT just informed us they can't spare a GPU at the moment. So how do we continue development without compromising on our privacy requirements?

The answer: start with smaller, CPU-friendly models while building the infrastructure. Let's explore your options.

## 🔍 What Models Can Run On-Prem?

Not all models require massive GPU clusters. The LLM landscape includes models designed for various hardware configurations—from powerful data center GPUs to modest CPU-only deployments.

### 📄 How to Read a Model Card

Every well-documented LLM on platforms like [Hugging Face](https://huggingface.co/models) comes with a **model card**, essentially a fact sheet for the model. When evaluating models for Canopy, here's what to look for:

| Section                   | What to Look For                                                          |
| ------------------------- | ------------------------------------------------------------------------- |
| **Model Architecture**    | Is it based on LLaMA, Mistral, GPT, etc.?                                 |
| **Size (parameters)**     | More parameters often = more capability, but also more resource-intensive |
| **Intended Use**          | Is it optimized for instruction-following, general chat, code, etc.?      |
| **Training Data**         | Does it align with educational use? Was any filtering done?               |
| **Limitations**           | Any known biases or weaknesses?                                           |
| **License**               | Is it open for commercial/educational use?                                |
| **Hardware Requirements** | CPU-only, GPU-required, or specific memory constraints?                   |

We've been using Llama 3.2 3B for Canopy so far. Take a look at its model card: [meta-llama/Llama-3.2-3B-Instruct](https://huggingface.co/meta-llama/Llama-3.2-3B-Instruct)

Notice how the model card specifies the intended use cases, training methodology, and hardware recommendations. This information is crucial when deciding if a model fits your deployment constraints.

## 💻 What Are the Infrastructure Requirements?

Not every model needs a high-end GPU, but some certainly do. Here's a general sizing guide:

| Model Size | GPU Memory Required | Example Models |
| ---------- | ------------------- | -------------- |
| **< 3B parameters** | ~8–12GB VRAM (or CPU-only) | TinyLlama 1.1B, Granite 2B |
| **3B–7B parameters** | ~16–24GB VRAM | Llama 3.2 3B, Mistral 7B |
| **7B–13B parameters** | ≥24GB GPU memory | Llama 3.1 8B, CodeLlama 13B |
| **> 30B parameters** | Multi-GPU setups | Llama 3.1 70B, Mixtral 8x7B |

**Don't have a GPU?** You have options:

* **CPU-only runtimes**: Slower inference, but perfectly acceptable for development, demos, or low-traffic deployments
* **Quantized models**: Reduced precision models (4-bit, 8-bit) that require less memory (no more spoilers! 🤫🤫🤫)
* **Cloud-based endpoints**: What we've been using, but not viable for confidential data

Since GPU allocation isn't available right now and cloud endpoints are off the table for compliance reasons, let's look at what we can deploy on CPU. And since you love llamas 🦙🦙🦙, you discover [TinyLlama](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)—a compact 1.1B parameter model specifically designed for CPU inference.

Perfect for getting started while you wait for GPU allocation!


## 🚀 How Do I Serve a Model?

Serving a model means making it accessible via an API endpoint that applications—like Canopy or the Gen AI Playground—can call. Instead of embedding the model directly in your application, you deploy it as a standalone service that responds to inference requests.

In OpenShift AI, we use **KServe** with **vLLM** as the serving runtime to deploy models as containerized workloads. vLLM provides efficient inference with features like continuous batching and PagedAttention for optimized memory usage.

### Deploy Your First On-Prem Model

1. Navigate to **OpenShift AI** → **AI hub** → **Models**. On the **Catalog** tab, filter by `Other Models` and find `TinyLlama-1.1B-Chat-v1.0`.

    ![model-catalog.png](./images/model-catalog.png)

2. Click `TinyLlama-1.1B-Chat-v1.0` and read its model card. Pretty much the same thing we read in Hugging Face. On the upper right corner, click **Deploy model**.

    ![model-catalog-2.png](./images/model-catalog-2.png)

3. The **Deploy a model** wizard has 5 steps. In **Preconfigure deployment**, select `<USER_NAME>-canopy` as **Project** and click `Next`.

    ![tiny-project.png](./images/tiny-project.png)

4. **Model details** are already imported from the model catalog (the model is pulled from `oci://quay.io/rh-aiservices-bu/tinyllama:1.0` as a `Generative AI model`). Nothing to change here, click `Next`.

5. In **Model deployment**, fill in the form with the following settings:

    **Model deployment name:** `tinyllama`

    Here, click `Edit resource name`

    ![tinyllama-name.png](images/tinyllama-name.png)

    ..and replace `tinyllamatinyllama-11b-chat-v1` with just `tinyllama`.

    ![tinyllama-name2.png](images/tinyllama-name2.png)

6. Leave **Deployment method** as `Inference service`. In **Hardware profile**, expand `Customize resource requests and limits` to give a bit more CPU to TinyLlama:

    **CPU requests:** 3

    **CPU limits:** 4

    **Memory requests:** 6 GiB

    **Memory limits:** 8 GiB

    ![tiny-resources.png](./images/tiny-resources.png)

7. Under **Serving runtime template**, choose `Manual selection` and select `vLLM CPU (x86) ServingRuntime for KServe`. This is the CPU build of vLLM that comes with OpenShift AI. Keep **Replica count** as `1` and click `Next`.

    ![tiny-deploy.png](./images/tiny-deploy.png)

8. In **Advanced settings**, leave **Model access** and **Token authentication** unchecked (they are unchecked by default):

    - `Make model deployment available through an external route` stays **unchecked**, because we don't want our model to be accessible outside of the cluster.
    - `Require token authentication` stays **unchecked**, because we'll get back to this a bit later :)

    Under **Configuration parameters**, add the following to **Additional runtime arguments**:

    ```
    --max-model-len=2048
    --gpu-memory-utilization=0.5
    ```

    - `--max-model-len=2048`: TinyLlama's context window is 2048 tokens.
    - `--gpu-memory-utilization=0.5`: despite its name, on CPU this is the share of the pod's memory vLLM reserves for the model and its KV cache. The default (0.92) wants almost all of the 8 GiB, more than is free when the pod starts, and vLLM refuses to start. Half of it (4 GiB) is plenty for a 1.1B model.

    ![tiny-args.png](./images/tiny-args.png)

    Don't change anything else on this page and click `Next` to review the deployment.

9. The review should look like this:

    ![tiny-review.png](./images/tiny-review.png)

    Then click `Deploy model`!

10. You'll land on **AI hub** → **Models** → **Deployments**. Watch the deployment progress and wait until the status becomes `Ready`, indicating the model is ready to serve requests.

    ![tiny-deployed.png](./images/tiny-deployed.png)

## 🌐 How Do I Access the Model?

Once deployed, your model gets an internal REST endpoint following the OpenAI-compatible API format. The endpoint URL follows this pattern:

```
http://<model-name>-predictor.<namespace>.svc.cluster.local:8080/v1
```

Since you deployed TinyLlama in your `<USER_NAME>-canopy` namespace, it'll be like below:

```
http://tinyllama-predictor.<USER_NAME>-canopy.svc.cluster.local:8080/v1
```

Alternatively, you can see it by clicking `Internal endpoint` in the deployments list.

![tiny-endpoint.png](./images/tiny-endpoint.png)

### Test the Model Endpoint

Go back to your workbench and run this command in the terminal to verify the model is responding:

```bash
curl -s http://tinyllama-predictor.<USER_NAME>-canopy.svc.cluster.local:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "tinyllama",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello! Can you introduce yourself?"}
    ],
    "max_tokens": 100
  }' | jq .
```

You should see a JSON response with the model's reply. The response time might be slower than what you experienced with the cloud endpoint. That's expected for CPU-only inference.

> **Note**: The model is only accessible from within the cluster (no external route). This is intentional for security - keeping the model endpoint internal reduces your attack surface.

---

Maybe it's not super fast for your taste, but it works! And most importantly, your data never leaves your infrastructure.

Now let's update Canopy to use this new on-prem endpoint.

