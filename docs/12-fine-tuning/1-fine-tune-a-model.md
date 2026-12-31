# 🎯 Fine-tuning

You've got three tools in your AI customization toolkit: **prompt engineering**, **context engineering** (like RAG), and **fine-tuning**.  
We have seen how we can use prompt engineering and context to enhance the model responses, grounding them amongst other things.

So where does fine-tuning come in?  
There are a few things that fine-tuning does better than just improved prompts or added context:  

- Model needs consistent *behavior*
- Model needs domain terminology
- Prompts are getting too long

## 📚 The Socratic Tutor Use Case

To improve Canopy, we want a feature where Canopy acts as a Socratic tutor, leading the students towards the right answers with clever follow-up questions rather than straight up giving the answers. This requires quite a long prompt and becomes fragile, so we instead decide to fine-tune this behaviour into our model.

The prompt would be something like this?

```
You are a Socratic math tutor for Redwood Digital University...
CORE BEHAVIORS: Never give the final answer immediately...
FORBIDDEN BEHAVIORS: Do not solve the problem for them...
EXAMPLE INTERACTIONS: [Student]: How do I solve 2x + 5 = 13?...
```

**How fine-tuning can help?:**


| Challenge | How Fine-Tuning Helps |
|-----------|----------------------|
| 800-token system prompt | Reduce to ~10 tokens |
| Jailbreak vulnerability | Behavior is in weights, not suggestions |
| Inconsistent responses | Learn from hundreds of examples |
| Per-request token cost | 72% reduction in input tokens |
| Latency | Fewer tokens = faster time-to-first-token |

So after fine tuning, all you need to say: 

```
You are Canopy, RDU's math tutor.
```

In another word, the Socratic behavior would be *in the weights*.


## Preliminary setup

Before we can start, we need to give our workbenches some more memory.

1. Go to OpenShift AI Dashboard -> **Projects** -> `<USER_NAME>-canopy` -> **Workbenches** tab
![userx-project](images/userx-project.png)

2. Edit your workbench by clicking on the ⋮ and then `Edit workbench`
![edit-workbench](images/edit-workbench.png)

3. Finally, scroll down to `Deployment size`. Under `Customize resource requests and limits` (already expanded when you edit a workbench), change `Memory requests` and `Memory limits` to 8 GiB each, then click `Update workbench`
![set-memory](images/set-memory.png)

Now you are ready to start running the notebooks!

## Tuning eats data 🐟

Before we can start tuning our model, we need data (at least 500-1000+ examples for our Socratic tutor).  
Unfortunately, good data is quite difficult to come by and is often a very manual job.  
Luckily, there are now techniques for generating synthetic data that we can use to compliment our existing data.

These approaches are called **Synthetic Data Generation**.

To try it out, go to your workbench, open up **`experiments/12-fine-tuning/1-synthetic-data-generation.ipynb`** and follow the instructions.

## Let's Fine-Tune!

You've seen how synthetic data generation works. Now let's actually train the model to be a Socratic tutor.

We will use LoRA (Low Rank Adaptation) to fine-tune our model. It cleverly updates only a small part of the model, making it much faster and cost efficient than a full training, while still giving good results.

Go back to your workbench and run **`experiments/12-fine-tuning/2-lora-training.ipynb`** to fine-tune our small model!

## Evaluate and Save

We will have our standard online evaluations that we will use when updating Canopy, but here we also do some offline evaluations before the model gets deployed just to have a sanity check that it's better than our existing one.  

Before you save the model though, you will need to make sure you are logged into the cluster in your workbench.  
Please run this in the workbench terminal before going through notebook `4-save-model.ipynb`:

  ```bash
    export CLUSTER_DOMAIN=<CLUSTER_DOMAIN>
    oc login --server=https://api.${CLUSTER_DOMAIN##apps.}:6443 -u <USER_NAME> -p <PASSWORD>
  ```

To evaluate the new model, go through the notebook **`experiments/12-fine-tuning/3-evaluation.ipynb`** and then go to **`experiments/12-fine-tuning/4-save-model.ipynb`** to save and push the model to the model registry.