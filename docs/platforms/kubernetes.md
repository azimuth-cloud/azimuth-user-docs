---
hide:
  - footer
---

### Introduction
When you create a Kubernetes cluster, you can choose whether to enable Headlamp, cluster monitoring and external ingress.
Use the cluster to run [Kubernetes applications](../index.md#kubernetes-applications) from Azimuth or deploy your own workloads with [Helm](https://helm.sh/) or [Kustomize](https://kustomize.io/).

This page covers clusters created by Azimuth on OpenStack.
If your site provides the cluster for you, follow the [application guide](../index.md#kubernetes-applications) for the app you want to use.

### Launch configuration
!!! Warning

    Platforms and their names are visible to all members of the cloud project!

|**Option**                                | Explanation|
|------------------------------------------|---------------------------|
|**Cluster name**                          | A name to identify the Kubernetes cluster platform.|
|**Cluster template**                      | The cluster template defines the deployed Kubernetes [version](https://kubernetes.io/releases/), alongside any cluster-specific customisations defined by the cloud operator. There may be multiple templates for each Kubernetes version, and you may need to consult the cloud operator's documentation for information on how these are customised.|
|**Control Plane Size**                      | The size of the cloud instances to run the [Kubernetes control plane](https://kubernetes.io/docs/concepts/overview/components/#control-plane-components). The options in this menu are set by the cloud operator, and the number of CPUs and quantity of RAM are displayed for each size.|
|**Control plane count**                     | Choose one or three control plane nodes. The form defaults to three for high availability; one uses fewer cloud resources but has no redundant control plane nodes.|

#### Node groups
!!! Info
    
    All Kubernetes clusters must contain at least one node group of [Kubernetes worker nodes](https://kubernetes.io/docs/concepts/architecture/nodes/).

!!! Info
    
    If you are creating a Kubernetes cluster to use with [GPU-enabled Jupyter notebooks](kubernetes-applications/gpu-enabled-notebooks.md), be sure to select a Node Size that contains GPUs.

|**Option**                                | Explanation|
|------------------------------------------|---------------------------|
|**Name**                         | A name to identify the node group. Names are available inside the Kubernetes cluster as [node labels](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#built-in-node-labels).|
|**Node Size**                      | The size of the cloud instances that form the node group. The options in this menu are set by the cloud operator, and the number of CPUs and quantity of RAM are displayed for each size. Cloud sizes may also dictate access to other hardware, such as GPUs or high-speed network interfaces.|
|**Enable autoscaling for this node group?**                      | When autoscaling is **selected**, the amount of cloud instances in the node group will increase when existing resources are not sufficient to run the requested amount of pod resources. As the amount of requested pod resources declines, cloud instances are removed from the node group.<br/>When autoscaling is **not selected**, the size of the node group remains fixed.|
|**Node Count**                      | When autoscaling is **selected**, the minimum and maximum amount of cloud instances to allow in this node group. When autoscaling is **not selected**, the fixed amount of cloud instances in this node group. |


#### Cluster addons
!!! Info
    
    The creation form enables Headlamp and cluster monitoring by default.
    Check these options before submitting; your site's templates determine which features are available.

|**Option**                                | **Explanation**|
|------------------------------------------|---------------------------|
|**Enable Headlamp Dashboard?**                         | The [Headlamp dashboard](https://headlamp.dev/) provides browser access to the Kubernetes resources in your cluster through a service link on the platforms page.|
|**Enable cluster monitoring?**                      | A [Grafana](https://grafana.com/oss/grafana/) instance with pre-configured dashboards for visualising cluster telemetry will be available from the platforms page.|

Install [Kubernetes applications](../index.md#kubernetes-applications) through **New platform** in Azimuth.

#### Advanced Options
!!! Danger
    
    Advanced options are set to reasonable defaults and changing them may result in unexpected behaviour, including Kubernetes clusters failing to deploy. **Do not change these unless you know what you are doing!**

|**Option**                                | **Explanation**|
|------------------------------------------|---------------------------|
|**Enable auto-healing?**                         | If enabled, the cluster will try to remediate unhealthy nodes automatically.|
|**Enable Kubernetes Ingress?**                      | Allows the use of [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) to expose services in the cluster via a load balancer. Disabled by default. **Requires an external IP for the load balancer.**|
|**Ingress controller external IP**                  | The external IP for the ingress controller. DNS records for services exposed this way must point to this address; Azimuth does not create those records for you.|
|**Metrics volume size**                            | Storage for monitoring metrics. If space runs low, older metrics are removed.|
|**Logs volume size**                               | Storage for cluster logs. If the volume fills up, logging can stop and existing logs may be corrupted.|

Auto-healing is enabled by default.
Both monitoring volumes default to 10 GiB.
With the default monitoring settings, metrics are kept for up to 90 days and logs for 72 hours.
Your site can set different retention periods.
Monitoring volume sizes can be increased when updating a cluster, but cannot be reduced.

### Access and updates

Once deployment is complete, open the cluster's **Details** to check the control plane, worker nodes and enabled services.
If Headlamp or Grafana is enabled, open its service link and sign in with the account you use for platform services.

To connect from a terminal, open **Kubeconfig** in the cluster details and select **Download**.
If the file uses `oidc-login`, install the [kubectl login plugin](https://github.com/int128/kubelogin#setup) and follow the sign-in prompt on first use.
For a cluster named `my-cluster`, this command lists the pods in the `default` namespace:

```sh
kubectl --kubeconfig ./my-cluster-kubeconfig.yaml get pods -n default
```

An empty list is normal if you have not deployed anything in that namespace yet.

The cluster template determines the Kubernetes version.
If the template is marked **deprecated**, open **Details** and **Upgrade** to review the available replacement templates.
Back up application data and plan for disruption before confirming an upgrade; an upgrade cannot be stopped once it starts.
Ask your site operator if no suitable replacement is available.

If your cluster reports a Kubernetes API certificate expiry date, you can find it in **Details**.
