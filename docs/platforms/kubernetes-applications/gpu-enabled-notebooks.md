---
hide:
  - footer
---

# GPU-Enabled Jupyter Notebooks

!!! Warning

    GPU-enabled notebooks require a [JupyterHub](jupyterhub.md) deployment on a cluster with GPU worker nodes.
    Your site operator must configure GPU support on those nodes.

### Introduction

The available GPU notebook profiles depend on the cluster's GPU hardware and your site's configuration.
The default profiles include PyTorch environments for NVIDIA, Intel and AMD GPUs, but your site may provide different profiles.

### Launch process

1. Select or create a [Kubernetes cluster](../kubernetes.md) with a GPU worker node group.
    If your site provides the cluster for your tenancy, ask the site operator whether it supports GPU notebooks.

1. Deploy [JupyterHub](jupyterhub.md) on that cluster.

1. On the Platforms page, open the **Jupyter Notebook** service on the JupyterHub platform card.

1. Select a notebook profile that matches the cluster's GPU hardware, then start the notebook server.
    If no suitable profile is listed, ask your site operator to check the GPU nodes and JupyterHub configuration.

1. For an NVIDIA GPU, open a terminal in JupyterLab and check that the GPU is visible:

    ```bash
    nvidia-smi
    ```

    The output should list the GPU assigned to your notebook.
    The GPU model and driver version depend on your site.

Before deleting JupyterHub or its cluster, save any notebooks and data you need to keep.
See [Deleting a platform](../../getting-started/getting-started.md#delete-a-platform-you-no-longer-need) for cleanup.
