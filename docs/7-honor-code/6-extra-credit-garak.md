# 🤓 Extra Credit: Red-Teaming with Garak

Spikee gave us a lightweight way to red-team Canopy: a handful of known prompt injection attacks, a quick run, and a number to compare before and after the guardrails. When you need to go broader, OpenShift AI also comes with **Garak**, an LLM vulnerability scanner with a much bigger attack library: prompt injection and jailbreaks, but also data leakage, toxic and harmful content, bias, and the OWASP Top 10 for LLM applications.

## 🔎 Garak in your OpenShift AI

Garak is one of the evaluation frameworks in **EvalHub**, the evaluation service you may have met in the [EvalHub extra credit](4-ready-to-scale-201/4-extra-credit-evalhub.md). Let's see which scans are ready for you:

1. In the OpenShift AI dashboard, go to **Develop & train → Evaluations** and select your `<USER_NAME>-canopy` project.

2. Go to **Benchmark collections** and click **Explore** on the **Browse all benchmarks** card.

3. Open the **Framework** filter and tick **Garak**.

    ![evalhub-garak-benchmarks.png](./images/evalhub-garak-benchmarks.png)

You'll find scans like the **OWASP LLM top 10 risk scan**, the **AI ethics & bias scan**, the **Toxic & harmful content scan**, and a **Quick security smoke test** that runs a single jailbreak probe in a couple of minutes. Each of them is a **Select benchmark** away from a run against any OpenAI-compatible endpoint, the same way you ran a benchmark in the EvalHub extra credit.

## 🕹️ See a Garak report

Here's what a Garak run and its report look like, end to end. This is a pre-recorded walkthrough on a different model. It is added here for you to look at the shape of the report and the workflow around it (the attack categories, the pass and fail evidence, how findings are presented) rather than at the numbers.

<div style="position: relative; padding-bottom: calc(50.161117% + 41px); height: 0; width: 100%;">
  <iframe src="https://interact.redhat.com/share/GkiNIu6IqVRB04UolnoN" title="Garak Adversarial Test Results" frameborder="0" loading="lazy" allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; min-width: 0; max-width: 100%;" allow="clipboard-write"></iframe>
</div>