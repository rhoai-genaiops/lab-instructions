# 🤓 Extra Credit: Benchmarks with EvalHub

In this chapter you built an evaluation dataset for Canopy from real traces and let MLflow score new answers against it: an evaluation made for our own use case.

OpenShift AI also comes with **EvalHub**, an evaluation service with its own place in the dashboard (**Develop & train → Evaluations**). You point it at a model endpoint, pick what to evaluate, and it runs the evaluation as a job in your project and keeps the results.

What makes it handy is how much comes ready to use. EvalHub brings well-known evaluation frameworks, each with a catalog of benchmarks and their datasets:

- **LM Evaluation Harness**: knowledge and reasoning (science, math, logic...), instruction following, multilingual skills and many more
- **RAGAS**: how well answers stay grounded in a given context
- **Garak**: safety, vulnerability scanning and red teaming

Benchmarks are also grouped into ready-made **collections** (knowledge and reasoning, safety and fairness, trustworthiness...) so you can run a whole set at once. And you're not limited to what ships with it: you can bring your own datasets and build your own collections for your use case.

Standard benchmarks give everyone the same yardstick, which is great when you're **choosing** a model or **checking** one after a change. Is the quantized model you'll build in chapter 10 still as smart as the original? A benchmark tells you in minutes.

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

    EvalHub also recorded the scores in your new `evalhub-benchmarks` MLflow experiment, which is handy for comparing benchmark runs over time.

## 🧪 Knowledge Check

<details>
<summary>❓ You already have your own evaluation dataset for Canopy. Why would standard benchmarks still be useful?</summary>

✅ **Answer:** They measure a model's general skills with the same yardstick everyone uses, so you can compare models (or a model before and after a change, like quantization) without building a dataset first. Your own evaluations then check that the model does the job for your use case.
</details>

<details>
<summary>❓ Why did we run only 10 questions, and what does that mean for the score?</summary>

✅ **Answer:** To keep the run short for the exercise. With so few questions the score is noisy (see the `stderr`); a real benchmark run uses the whole dataset.
</details>
