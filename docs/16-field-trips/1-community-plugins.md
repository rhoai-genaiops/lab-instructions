# 🧩 Field Trip: Community Plugins

> _"Community plugins enable high-velocity experimentation and innovation while keeping the core Red Hat AI Enterprise platform stable and supported."_

Open the OpenShift AI dashboard and look at the bottom of the left menu: **Community plugins**. You already know one: **Brewet**, the storage browser you set up in Ready to Scale 201 to look at the GuideLLM results.

AI moves faster than any enterprise release cycle. Community plugins are how new ideas reach your dashboard without waiting for one, and without touching the supported core:

```mermaid
flowchart LR
    subgraph core["🛡️ OpenShift AI: stable & supported"]
        D[Dashboard]
    end
    subgraph ring["🧩 Community plugins: fast & experimental"]
        P1[Brewet<br/>storage browser]
        P2[MaaS:PAL<br/>MaaS policy tester]
        P3[Quickstarts Manager]
        P4[GPU Booking]
        P5[...]
    end
    D --- P1 & P2 & P3 & P4 & P5
```

Simple install, simple removal: try a plugin, and if it's not for you, remove it without leaving a mark on the platform.

## 🗺️ A few to look at

| Plugin | What it does |
|--------|--------------|
| 🪣 **Brewet** | Browse, upload, download and move files across S3 buckets and PVCs |
| 🎟️ **MaaS:PAL** | Test your MaaS policies, access rules and rate limits on a live cluster |
| 🚀 **Quickstarts Manager** | Browse and deploy [AI Quickstarts](16-field-trips/2-ai-quickstarts.md) from the dashboard |
| 🎮 **GPU Booking** | Reserve full GPUs or MIG slices for a time window, with Kueue |
| 📊 **Kueue Visualizer** | See queues, workloads, cohort borrowing and resource flavors |
| 📈 **Apache Superset** | Launch Superset on demand, with its dashboards embedded in OpenShift AI |
| 🗂️ **Community Plugins Catalog** | Find, install and upgrade the others, from the dashboard itself |
| 👋 **Hello World** | The starter template, if you want to build your own |

## 🔗 Links

- Plugins: [github.com/rh-ai-community-plugins](https://github.com/rh-ai-community-plugins)
- How plugins are governed and submitted: [charter](https://github.com/rh-ai-community-plugins/charter)
