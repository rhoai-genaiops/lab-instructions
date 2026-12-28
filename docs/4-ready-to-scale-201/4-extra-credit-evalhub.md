# 🤓 Extra Credit: Benchmarks with EvalHub

In this chapter you evaluated **Canopy**: you built an evaluation dataset from real traces, wrote what a good answer looks like, and let MLflow score new answers against it. You found the results under **Observe & monitor**, next to the traces.

But the OpenShift AI dashboard has another menu entry that sounds like it should hold the same thing: **Develop & train → Evaluations**. So which one is it? Both. They answer different questions.

## Two kinds of evaluation

|  | MLflow evaluations (what you just did) | EvalHub (Develop & train → Evaluations) |
|---|---|---|
| **The question** | "Does **Canopy** do its job on **our** cases?" | "How capable is **this model** at science, math, following instructions, staying grounded in a context, staying safe and fair?" |
| **The data** | Your own evaluation dataset, built from your use case | Standard public benchmarks and datasets that come with it |
| **What gets tested** | Your application: the prompt, the model, the RAG and everything around them | A model endpoint |
| **Where the results live** | Observe & monitor: every evaluation is a set of traces with scores attached | Develop & train → Evaluations: benchmark scores per run (EvalHub also keeps a copy as an MLflow run with metrics, no traces) |

**EvalHub** is the evaluation service of OpenShift AI. It's an interface for running *standardized* benchmarks against a model endpoint, using well-known evaluation frameworks out of the box:

- **LM Evaluation Harness**: knowledge and reasoning (science, math, logic...), instruction following (IFEval), multilingual, and many more
- **RAGAS**: how well answers stay grounded in a given context
- **Garak**: safety, vulnerability scanning and red teaming

So you'd reach for EvalHub when **choosing** a model, or **checking** one after a change (is the quantized model as smart as the original?). And you keep your MLflow evaluations to **guard Canopy itself**, with your own data. Both have their place in a GenAIOps workflow. 🤝

## 🧪 Try it: a quick science quiz for Llama 3.2

Let's run a small benchmark against the model Canopy uses: 10 grade-school science questions from the AI2 Reasoning Challenge (ARC).

1. In the OpenShift AI dashboard, go to **Develop & train → Evaluations** and select your `<USER_NAME>-canopy` project.

2. Go to **Benchmark collections** and click **Browse all benchmarks**: that's where you find the individual benchmarks of all evaluation frameworks, to run a one-off evaluation.

3. Find **Basic science Q&A** (its ID is `arc_easy`). Have a look at the description, then click **Select benchmark**.

4. In the **Start evaluation run** dialog:

    - **Evaluation name:** `llama32-science-quiz`
    - **Model:** open **Choose model** and pick **Other (External endpoint)**, then:
        - **Model name:** `llama32`
        - **Endpoint URL:** `https://llama32-ai501.<CLUSTER_DOMAIN>/v1`
    - Tick **Benchmark parameters** and paste:

        ```json
        {"tokenizer": "unsloth/Llama-3.2-3B-Instruct", "num_examples": 10}
        ```

    - **MLflow Experiment:** choose **Create new experiment** and call it `evalhub-benchmarks`, so the benchmark results stay apart from Canopy's experiments.

    Two things are worth explaining here:

    - `num_examples` runs just 10 of the 2,376 questions: plenty to see how it works, and done in under a minute. A real benchmark run uses all of them.
    - LM Evaluation Harness needs the model's tokenizer from Hugging Face. Meta's official Llama repositories are gated (you'd need an access token), so we point it at a public copy of the same Llama 3.2 tokenizer.

    Click **Start evaluation run**.

5. Watch the run go from *Pending* to *Running* to *Completed*.

6. Open the run. You'll see `acc` and `acc_norm` scores: the share of questions the model got right. Something around 0.7-0.8 out of 10 questions is a decent result for a 3B model, and well above the 0.25 you'd get by guessing one of four answers.

    With only 10 questions the score moves a lot from run to run (look at the `stderr` next to it). That's exactly why real benchmark runs use the whole dataset.

    EvalHub also recorded the scores as a run in your new `evalhub-benchmarks` MLflow experiment: handy for comparing benchmark runs over time. But it's a run with metrics, not a set of traces: the place to work with benchmark results is this Evaluations page.

## 🧪 Knowledge Check

<details>
<summary>❓ You changed Canopy's summarization prompt. Where do you check that summaries are still good?</summary>

✅ **Answer:** In your MLflow evaluations: they run your own cases against your application. EvalHub tests a model on public benchmarks, it doesn't know anything about your prompt or your use case.
</details>

<details>
<summary>❓ You're choosing between two models for a new application. Where do you start?</summary>

✅ **Answer:** EvalHub is a good first filter: standard benchmarks tell you how capable each model is at the skills you need. Once you've picked one and built the application, your own MLflow evaluations take over.
</details>
