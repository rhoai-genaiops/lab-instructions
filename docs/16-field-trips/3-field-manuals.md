# 📚 Field Trip: Field Manuals

> The shelf for Red Hat AI Field Manuals.

In this course the platform was ready when you arrived: MaaS was installed, the gateway configured, the models published. Somebody did that work. **Field Manuals** are the notes of the people who do it in the field: step by step, phase by phase, with the commands and the gotchas.

<div style="display:grid; grid-template-columns:repeat(auto-fit,minmax(170px,1fr)); gap:12px; margin:20px 0;">
  <div style="border:2px solid #0066cc; border-radius:10px; padding:12px;">🎟️ <b>MaaS</b><br/><span style="font-size:0.85em;">Models as a Service, from install to observability</span></div>
  <div style="border:1px solid #ddd; border-radius:10px; padding:12px;">🔄 <b>Migration 2.25 → 3.5</b><br/><span style="font-size:0.85em;">In-place OpenShift AI upgrade, one page per phase</span></div>
  <div style="border:1px dashed #bbb; border-radius:10px; padding:12px; color:#777;">⚡ <b>Inference</b><br/><span style="font-size:0.85em;">Work in progress</span></div>
  <div style="border:1px dashed #bbb; border-radius:10px; padding:12px; color:#777;">🤖 <b>Agentic</b><br/><span style="font-size:0.85em;">Coming soon</span></div>
  <div style="border:1px dashed #bbb; border-radius:10px; padding:12px; color:#777;">🔐 <b>Security</b><br/><span style="font-size:0.85em;">Coming soon</span></div>
</div>

## 🎟️ The MaaS manual, in one picture

```mermaid
flowchart LR
    A[Prerequisites] --> B[Install MaaS] --> C[Publish models<br/>& verify] --> D[Observability]
    D -.-> E[External models<br/>OpenAI, Anthropic...]
    D -.-> F[External OIDC<br/>login]
    D -.-> G[Guardrails<br/>at the gateway]
```

Plus a reference shelf: the architecture, a **pod-by-pod trace of one request**, multi-tenancy, API key security, OpenShift 5 notes and upgrades to 3.6.

<p class="tip">
💡 Every manual can also be fed to your AI agent: the pages come as plain markdown (and an <code>llms-full.txt</code>), so your assistant can read the whole manual with you.
</p>

<p class="warn">
⚠️ Field Manuals are field notes from Red Hat's Customer Adoption & Innovation team, not official product documentation. Check the commands against the <a href="https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/">OpenShift AI documentation</a> for your version.
</p>

## 🔗 Links

- Library: [red.ht/caifm](https://rh-aiservices-bu.github.io/CAI-Field-Manual-Library/) · [GitHub](https://github.com/rh-aiservices-bu/CAI-Field-Manual-Library)
- MaaS manual: [rh-aiservices-bu.github.io/CAI-Field-Manual-MaaS](https://rh-aiservices-bu.github.io/CAI-Field-Manual-MaaS/)
