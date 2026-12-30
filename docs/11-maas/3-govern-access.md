# 👩‍💼 Governing Model Access

> 👩‍💼 **Persona Focus: The Service Admin** — "Who gets which model, and how much of it?"

At Redwood Digital University, every team that wants to use the shared models gets a **subscription**: which models, and how many tokens per minute. That's how the platform stays fair (nobody can eat all the GPU time) and how the owner 🎩 knows who uses what.

A subscription is just another Kubernetes resource, a `MaaSSubscription`:

```yaml
apiVersion: maas.opendatahub.io/v1alpha1
kind: MaaSSubscription
metadata:
  name: <USER_NAME>-canopy
  namespace: models-as-a-service     # the MaaS tenant keeps all subscriptions together
spec:
  owner:
    users:
      - <USER_NAME>                  # only the owner can create API keys against it
  modelRefs:
    - name: llama32
      namespace: ai501
      tokenRateLimits:
        - limit: 20000               # tokens...
          window: 1m                 # ...per minute
    - name: llama32-fp8
      namespace: ai501
      tokenRateLimits:
        - limit: 20000
          window: 1m
  priority: 10                       # if you have several subscriptions, the highest priority wins
```

In a lot of organizations you'd open a ticket and wait for someone to create this for you. We're a bit spoiled: we have GitOps. So let's request it the same way we've deployed everything else, with a pull... well, a push to Git. 😉

## 📝 Request your subscription the GitOps way

We've prepared a small Helm chart that renders the subscription above with your user name. You only need to tell it who you are.

1. In your workbench, create a folder for it under `toolings`, next to the other tools of your team:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/toolings/maas-subscription
    touch /opt/app-root/src/genaiops-gitops/toolings/maas-subscription/config.yaml
    ```

2. Add this to `toolings/maas-subscription/config.yaml`:

    ```yaml
    chart_path: charts/maas-subscription
    USER_NAME: <USER_NAME>
    ```

    The chart's defaults give you both AI501 models with 20,000 tokens per minute each. You can see (and later change) them in the [chart's values](https://github.com/rhoai-genaiops/genaiops-helmcharts/tree/main/charts/maas-subscription).

3. Push it:

    ```bash
    cd /opt/app-root/src/genaiops-gitops
    git pull
    git add .
    git commit -m "🎟️ Request a MaaS subscription 🎟️"
    git push
    ```

4. In [Argo CD](https://argocd-server-<USER_NAME>-toolings.<CLUSTER_DOMAIN>), a new `maas-subscription` application appears and syncs a `MaaSSubscription` called `<USER_NAME>-canopy`.

    <p class="tip">
    💡 Your subscription lives in the shared `models-as-a-service` namespace, not in one of yours. Your Argo CD can put it there, and the user name prefix keeps everyone's subscriptions apart.
    </p>

## 🎉 Your models showed up

Ask MaaS again which models you can use:

```bash
curl -s https://maas.<CLUSTER_DOMAIN>/v1/models -H "Authorization: Bearer $(oc whoami -t)" | python3 -m json.tool | grep '"id"'
```

```
"id": "publishers/ai501/models/llama32",
"id": "publishers/ai501/models/llama32-fp8",
```

And your subscription, with its budget:

```bash
curl -s https://maas.<CLUSTER_DOMAIN>/v1/subscriptions -H "Authorization: Bearer $(oc whoami -t)" | python3 -m json.tool
```

Refresh **Gen AI studio** → [**API keys**](https://rh-ai.<CLUSTER_DOMAIN>/maas/keys-and-subs) → **My subscriptions**: your `Canopy (<USER_NAME>)` subscription is there too. Expand it to see its models and their token limits.

![maas-subscription.png](./images/maas-subscription.png)

 The platform team didn't have to do anything: the published models and the permission were ready, and your subscription completed the picture.

<p class="tip">
💡 <b>Governance in Git.</b> Who has access to which model, and how much, is now a file in a repository: reviewed, versioned and auditable. Want to give Canopy more tokens? That's a one-line change and a push. You'll do exactly that in the next lesson.
</p>

## 🧪 Knowledge Check

<details>
<summary>❓ What are the two things a user needs before they can call a MaaS model?</summary>

✅ **Answer:** A `MaaSAuthPolicy` that allows them (permission) and a `MaaSSubscription` that names them as owner (quota). With both, they can create an API key.
</details>

<details>
<summary>❓ Where are the token limits enforced?</summary>

✅ **Answer:** At the MaaS gateway, by Limitador, before the request ever reaches the model. A request over budget never costs any GPU time.
</details>
