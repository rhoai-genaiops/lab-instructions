## AI501 Cluster Setup

<p class="warn">
    ⛷️ <b>NOTE</b> ⛷️ - You need an OpenShift 5 cluster with cluster-admin privilege. The lab installs OpenShift AI 3.6.
</p>

Just like we practice throughout the course, we keep the cluster configuration as code in a GitHub repository: https://github.com/rhoai-genaiops/deploy-lab

This repository has three main parts:
- **Operators**: A Helm chart that installs the operators at pinned versions: OpenShift AI, Pipelines, GitOps, Connectivity Link (Kuadrant), logging, Loki, observability (OpenTelemetry, Tempo, Cluster Observability), Grafana, Gitea, Keycloak and the image puller.
- **Toolings**: A Helm chart for the shared platform: the DataScienceCluster, S4 storage and Loki for logging, the Models-as-a-Service gateway, TrustyAI and EvalHub, community plugins, workbench images, HTPasswd users and the Helm chart catalogs.
- **Student Content**: A Helm chart for the shared models and apps in `ai501`, and the per-student environments (ArgoCD instances, Gitea repositories and Data Science projects).

## Prerequisites

Before you begin, ensure you have:

- OpenShift 5 cluster with cluster-admin access
- **cert-manager** installed on the cluster (the OpenShift AI monitoring stack needs it)
- **GPU nodes** with the Node Feature Discovery and NVIDIA GPU operators already installed (see below)
- Helm 3.x installed
- `oc` CLI configured and authenticated

### GPU Requirements

This lab requires **3 GPU nodes** with specific taints:

| Component | GPU Count | Instance Type | Taint |
|-----------|-----------|---------------|-------|
| Docling Serve | 1 | g4dn (T4) | `nvidia.com/gpu=g4dn` |
| Llama 3.2 3B | 1 | g5 (A10G) | `nvidia.com/gpu=g5` |
| Llama 3.2 3B FP8 | 1 | g5 (A10G) | `nvidia.com/gpu=g5` |

TinyLlama, the embedding model and the guardrails detectors run on CPU.

<p class="tip">
    💡 <b>TIP</b> 💡 - If you have different taints on your GPU nodes, update the tolerations in the <code>student-content/templates/</code> directory.
</p>

## Quick Installation

The fastest way to get started is using the automated installation script.

1. **Clone the repository**

    ```bash
    git clone https://github.com/rhoai-genaiops/deploy-lab.git
    cd deploy-lab
    ```

2. **Set the number of students**

    Edit `attendees` in `student-content/values.yaml`:

    ```yaml
    attendees: 20      # Number of students to create
    ```

3. **Run the installation**

    ```bash
    ./install.sh
    ```

    This script will:
    - Install the operators at their pinned versions and wait until they are ready
    - Deploy the shared toolings and turn on the OpenShift AI monitoring stack
    - Create the shared models and the student environments
    - Configure OAuth authentication with HTPasswd

<p class="warn">
    ⏳ <b>NOTE</b> ⏳ - The whole installation takes a while: operator catalogs, operator pods and model images all have to be pulled.
</p>

## Step-by-Step Installation

If you prefer more control over the installation process, you can run each step manually. These are the steps `install.sh` runs.

```bash
export CLUSTER_DOMAIN=$(oc get ingresses.config cluster -o jsonpath='{.spec.domain}')
```

### Step 1: Install Operators

The operator Subscriptions use Manual approval: a hook job in the chart approves only the pinned versions (`operators/values.yaml` → `pinnedOperators`). Each student's ArgoCD gets cluster-scoped permissions in its `userN-toolings` namespace:

```bash
# Example for 5 attendees
helm upgrade --install ai501-base operators \
    --namespace ai501 \
    --create-namespace \
    --timeout 25m \
    --set-string argocdClusterConfigNamespaces="user1-toolings\,user2-toolings\,user3-toolings\,user4-toolings\,user5-toolings"
```

Wait until every operator reports `Succeeded`:

```bash
oc get csv -A
```

Then two fixes for a fresh cluster:

```bash
# The OpenTelemetry operator only checks for cert-manager when it starts.
# Restart it, and check the logs say "Cert-Manager is available".
oc delete pod -n openshift-opentelemetry-operator -l app.kubernetes.io/name=opentelemetry-operator

# Enable the Pipelines and GitOps console plugins
oc patch consoles.operator.openshift.io cluster --type=json \
    -p '[{"op":"add","path":"/spec/plugins/-","value":"pipelines-console-plugin"},{"op":"add","path":"/spec/plugins/-","value":"gitops-plugin"}]'
```

### Step 2: Install Shared Toolings

```bash
helm dep up toolings
helm upgrade --install ai501-toolings toolings \
    --namespace ai501 \
    --create-namespace \
    --timeout 15m \
    --set cluster_domain="${CLUSTER_DOMAIN}"
```

This installs the DataScienceCluster, S4 and Loki for logging, the Models-as-a-Service gateway, TrustyAI and EvalHub, the community plugins, the workbench images, the HTPasswd users and the Helm chart catalogs. A post-install job finishes the Models-as-a-Service setup that a chart can't template, because the objects belong to operators: Authorino TLS, the usage dashboards' LokiStack, and per-user usage telemetry.

The OpenShift AI monitoring stack (Prometheus, OpenTelemetry collector, Tempo) only starts once its storage is configured on the `DSCInitialization`, which the operator creates itself, so patch it:

```bash
oc patch dscinitialization default-dsci --type merge -p '{
    "spec": {"monitoring": {
        "managementState": "Managed",
        "namespace": "redhat-ods-monitoring",
        "alerting": {},
        "metrics": {"replicas": 1, "storage": {"retention": "90d", "size": "5Gi"}},
        "traces": {"sampleRatio": "1.0", "storage": {"backend": "pv", "retention": "2160h0m0s", "size": "10Gi"}}
    }}
}'

oc wait datasciencecluster/default-dsc --for=condition=Ready --timeout=1800s

# The default 256Mi is too low for the collector with many students
oc patch opentelemetrycollectors.opentelemetry.io data-science-collector -n redhat-ods-monitoring \
    --type=json -p='[{"op": "replace", "path": "/spec/resources/limits/memory", "value": "1Gi"}]'
```

### Step 3: Install Student Content

Deploy the shared models and apps, and the per-student resources:

```bash
helm upgrade --install ai501-student-content student-content \
    --namespace ai501 \
    --create-namespace \
    --timeout 30m \
    --set cluster_domain="${CLUSTER_DOMAIN}"
```

<p class="tip">
    💡 <b>TIP</b> 💡 - Helm waits for the hook jobs that create the S4 buckets and upload the guardrails detector models from Hugging Face, hence the long timeout.
</p>

### Step 4: Configure Authentication

Set up HTPasswd authentication for students:

```bash
oc patch --type=merge OAuth/cluster -p '{
    "spec": {
        "identityProviders": [{
            "name": "Students",
            "type": "HTPasswd",
            "mappingMethod": "claim",
            "htpasswd": {
                "fileData": {
                    "name": "htpasswd-ai501"
                }
            }
        }]
    }
}'
```

### Step 5: Configure Tekton

Disable the affinity assistant for cost optimization, and restart the controller:

```bash
oc patch tektonconfig config --type merge -p '{"spec":{"pipeline":{"disable-affinity-assistant":true}}}'
oc patch configmap feature-flags -n openshift-pipelines --type merge \
    -p '{"data":{"disable-affinity-assistant":"true","coschedule":"disabled"}}'
oc patch configmap config-defaults -n openshift-pipelines --type merge \
    -p '{"data":{"default-affinity-assistant-pod-template":"","default-pod-template":""}}'
oc delete pod -l app=tekton-pipelines-controller -n openshift-pipelines
```

## GPU Provisioning (AWS)

If you're running on AWS and need to add GPU nodes yourself, you can use the machine provisioning script:

```bash
./machineset.sh
```

This script supports provisioning various GPU instance types:
- T4 (g4dn instances)
- A10G (g5 instances)
- A100 (p4d instances)
- H100 (p5 instances)
- L40 instances

Remember to taint the nodes as in the table above.

## Verify The Installation

After installation completes, verify everything is working:

1. **Check operators are ready**:
    ```bash
    oc get csv -A
    ```

2. **Check OpenShift AI is ready**:
    ```bash
    oc get dscinitialization,datasciencecluster
    ```

3. **Check the shared models**:
    ```bash
    oc get llminferenceservice,inferenceservice -n ai501
    ```

4. **Check student namespaces**:
    ```bash
    oc get namespaces | grep user
    ```

5. **Check Helm releases**:
    ```bash
    helm list -n ai501
    ```

6. **Monitor ArgoCD sync status**:
    ```bash
    oc get applications.argoproj.io -A   # "applications" alone now also matches the app.k8s.io CRD of RHOAI 3.6
    ```

Log in to the cluster via UI and use `htpasswd` login with your student username and password. You should only see your own `<USER_NAME>-*` namespaces.

## Getting the Necessary Links

The necessary links such as OpenShift console, OpenShift AI Dashboard, and other tools are embedded in the top right of this page under `Quick Links`.

## Troubleshooting

### Helm Release Issues

If a Helm release fails, check the release status:

```bash
helm list -n ai501
helm status <release-name> -n ai501
```

### ConfigMap Already Exists

If you encounter errors about ConfigMaps already existing (not owned by Helm), you may need to delete them first:

```bash
oc delete configmap <configmap-name> -n <namespace>
```

Then re-run the Helm installation.

### GPU Pods Not Scheduling

If GPU workloads aren't scheduling, verify:

1. GPU nodes are available:
    ```bash
    oc get nodes -l nvidia.com/gpu.present=true
    ```

2. Check node taints match deployment tolerations:
    ```bash
    oc describe node <gpu-node-name> | grep Taints
    ```

3. Verify the NVIDIA GPU operator is running:
    ```bash
    oc get pods -n nvidia-gpu-operator
    ```
