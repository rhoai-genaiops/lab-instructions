# 🤓 Extra Credit: Benchmarks with EvalHub

In this chapter you evaluated **Canopy**: you built an evaluation dataset from real traces, wrote what a good answer looks like, and let MLflow score new answers against it. You found the results under **Observe & monitor**, next to the traces.

But the OpenShift AI dashboard has another menu entry that sounds like it should hold the same thing: **Develop & train → Evaluations**. So which one is it? Both. They answer different questions.

## Two kinds of evaluation

|  | MLflow evaluations (what you just did) | EvalHub (Develop & train → Evaluations) |
|---|---|---|
| **The question** | "Does **Canopy** do its job on **our** cases?" | "How capable is **this model** at science, math, following instructions, staying grounded in a context, staying safe and fair?" |
| **The data** | Your own evaluation dataset, built from your use case | Standard public benchmarks and datasets that come with it |
| **What gets tested** | Your application: the prompt, the model, the RAG and everything around them | A model endpoint |
| **Where the results live** | Observe & monitor: every evaluation is a set of traces with scores attached | Develop & train → Evaluations: benchmark scores per run |

**EvalHub** is the evaluation service of OpenShift AI. It's an interface for running *standardized* benchmarks against a model endpoint, using well-known evaluation frameworks out of the box:

- **LM Evaluation Harness**: knowledge and reasoning (science, math, logic...), instruction following (IFEval), multilingual, and many more
- **RAGAS**: how well answers stay grounded in a given context
- **Garak**: safety, vulnerability scanning and red teaming

So you'd reach for EvalHub when **choosing** a model, or **checking** one after a change (is the quantized model as smart as the original?). And you keep your MLflow evaluations to **guard Canopy itself**, with your own data. Both have their place in a GenAIOps workflow. 🤝

## 🧪 Try it: a quick science quiz for Llama 3.2

Let's run a small benchmark against the model Canopy uses: 10 grade-school science questions from the AI2 Reasoning Challenge (ARC).

1. In the OpenShift AI dashboard, go to **Develop & train → Evaluations**, select your `<USER_NAME>-canopy` project and click **Start evaluation run**.

2. Choose to evaluate with a **benchmark**, search for `arc_easy` (**Basic science Q&A**) and select it.

3. Fill in the form:

    - **Evaluation name:** `llama32-science-quiz`
    - **Model name:** `llama32`
    - **Endpoint URL:** `https://llama32-ai501.<CLUSTER_DOMAIN>/v1`
    - **Benchmark parameters:**

        ```json
        {"tokenizer": "unsloth/Llama-3.2-3B-Instruct", "num_examples": 10}
        ```

    - Leave the **experiment** empty: we keep these benchmark results apart from Canopy's MLflow experiments.

    Two things are worth explaining here:

    - `num_examples` runs just 10 of the 2,376 questions: plenty to see how it works, and done in under a minute. A real benchmark run uses all of them.
    - LM Evaluation Harness needs the model's tokenizer from Hugging Face. Meta's official Llama repositories are gated (you'd need an access token), so we point it at a public copy of the same Llama 3.2 tokenizer.

4. Click **Run** and watch the run go from *Pending* to *Running* to *Completed*.

5. Open the run. You'll see `acc` and `acc_norm` scores: the share of questions the model got right. Something around 0.7-0.8 out of 10 questions is a decent result for a 3B model, and well above the 0.25 you'd get by guessing one of four answers.

    With only 10 questions the score moves a lot from run to run (look at the `stderr` next to it). That's exactly why real benchmark runs use the whole dataset.

## Want more?

- Run the same benchmark against the **FP8 model** (`llama32-fp8`, `https://llama32-fp8-ai501.<CLUSTER_DOMAIN>/v1`) and compare. You'll meet that model in chapter 10.
- Browse the **benchmark collections**: ready-made sets for knowledge and reasoning, instruction following, safety and fairness, trustworthiness...

## 🧪 Knowledge Check

<details>
<summary>❓ You changed Canopy's summarization prompt. Where do you check that summaries are still good?</summary>

✅ **Answer:** In your MLflow evaluations: they run your own cases against your application. EvalHub tests a model on public benchmarks, it doesn't know anything about your prompt or your use case.
</details>

<details>
<summary>❓ You're choosing between two models for a new application. Where do you start?</summary>

✅ **Answer:** EvalHub is a good first filter: standard benchmarks tell you how capable each model is at the skills you need. Once you've picked one and built the application, your own MLflow evaluations take over.
</details>
