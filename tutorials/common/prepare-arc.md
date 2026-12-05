# Prepare an Azure Arc-enabled Cluster

[Azure Arc-enabled Kubernetes](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/overview)
projects any CNCF-conformant Kubernetes cluster (on-prem, edge, or another
cloud) into Azure as a resource. `ada bootstrap` treats `--platform arc` as a
passthrough: it does no Azure-side automation and simply runs `helm`,
`kubectl`, and `rad` against the `kubectl` context you give it. This guide
connects your cluster to Azure Arc and leaves `kubectl` pointed at it.

## 0. Prerequisites

* An [Azure subscription](https://portal.azure.com/) where you can register
  resource providers and create resources (Owner or Contributor).
* [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/?view=azure-cli-latest),
  recent version.
* [kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) and
  [Helm](https://helm.sh/) (the Arc agents are installed with Helm).
* An existing Kubernetes cluster, with a kubeconfig that has cluster-admin
  rights, and outbound HTTPS (port 443) access to Azure. See the
  [network requirements](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/network-requirements).

> **NOTE:** No cluster yet? For evaluation you can create a local one with
> [`prepare-k3s.md`](prepare-k3s.md) and Arc-enable that. Production clusters
> should be real on-prem, edge, or other-cloud clusters.

## 1. Define a few environment variables for consistency

```bash
export AZURE_SUBSCRIPTION=<your Azure subscription id>
export RESOURCE_GROUP=<Azure resource group>
export AZURE_LOCATION=<Azure region, i.e. westus2>
export ARC_CLUSTER=<name to give the cluster in Azure>
```

## 2. Prepare the Azure CLI

1. Sign in and select your subscription:
    ```bash
    az login
    az account set --subscription $AZURE_SUBSCRIPTION
    ```

2. Install the Arc-enabled Kubernetes extension:
    ```bash
    az extension add --name connectedk8s --upgrade
    ```

3. Register the required resource providers (one-time per subscription):
    ```bash
    az provider register --namespace Microsoft.Kubernetes --wait
    az provider register --namespace Microsoft.KubernetesConfiguration --wait
    az provider register --namespace Microsoft.ExtendedLocation --wait
    ```
    Verify (each should print `Registered`):
    ```bash
    az provider show --namespace Microsoft.Kubernetes --query registrationState -o tsv
    az provider show --namespace Microsoft.KubernetesConfiguration --query registrationState -o tsv
    az provider show --namespace Microsoft.ExtendedLocation --query registrationState -o tsv
    ```

## 3. Point `kubectl` at your cluster

```bash
kubectl config get-contexts
kubectl config use-context <your-cluster-context>
kubectl get nodes
```

> **NOTE:** `az connectedk8s connect` uses your current `kubectl` context
> (or the one you pass with `--kube-context`). Make sure it is the cluster
> you intend to connect.

## 4. Connect the cluster to Azure Arc

1. Create a resource group to hold the Arc resource:
    ```bash
    az group create --name $RESOURCE_GROUP --location $AZURE_LOCATION
    ```

2. Connect the cluster. This installs the Arc agents into the `azure-arc`
   namespace and takes a few minutes:
    ```bash
    az connectedk8s connect \
      --name $ARC_CLUSTER \
      --resource-group $RESOURCE_GROUP \
      --location $AZURE_LOCATION
    ```

## 5. Verify

```bash
az connectedk8s show \
  --name $ARC_CLUSTER \
  --resource-group $RESOURCE_GROUP \
  --query "{name:name, connectivityStatus:connectivityStatus, provisioningState:provisioningState}" \
  -o table

kubectl get pods -n azure-arc
```

`connectivityStatus` should be `Connected` and the `azure-arc` pods should be
`Running`. It can show `Connecting` for a minute or two right after onboarding.
You can also see the cluster under **Azure Arc > Kubernetes clusters** in the
[Azure portal](https://portal.azure.com/).

## 6. Continue with the tutorial

`kubectl` is now pointed at the Arc-connected cluster. Return to the unified
tutorial at
[**§2 Bring up the platform**](../getting-started/README.md#2-bring-up-the-platform)
and either:

* run `ada bootstrap` with `--platform arc` (OPTION 1), or
* follow the manual steps from
  [§2.2.2](../getting-started/README.md#222-install-the-portfolio-chart)
  (OPTION 2). Skip §2.2.1, since you have already prepared the cluster.

The `rad` CLI and Radius workspace are set up in that section, so there is
nothing more to do here. AI portfolios (`*-ai`) additionally need
[`prepare-gpu-kaito.md`](prepare-gpu-kaito.md).

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| `MissingSubscriptionRegistration` error | A resource provider from step 2.3 is not registered yet. Register it and retry. |
| `az connectedk8s connect` hangs or times out | The cluster cannot reach Azure over outbound 443. Check your proxy and firewall against the [network requirements](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/network-requirements). |
| Connected to the wrong cluster | Run `kubectl config current-context`. Delete the Arc resource (see Clean up) and reconnect with `--kube-context`. |
| `connectivityStatus` stays `Connecting` | Check `kubectl get pods -n azure-arc` and `kubectl logs -n azure-arc <pod>` for the failing agent. |

See the [Azure Arc-enabled Kubernetes troubleshooting guide](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/diagnose-connection-issues)
for more.

## Clean up

Disconnect the cluster from Azure Arc (this removes the agents from the cluster
and the Arc resource from Azure):

```bash
az connectedk8s delete --name $ARC_CLUSTER --resource-group $RESOURCE_GROUP
```

Optionally delete the resource group if you created it only for this tutorial:

```bash
az group delete --name $RESOURCE_GROUP
```
