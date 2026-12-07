---
hide:
  - footer
---

Azimuth science platforms are powered by [Azimuth](https://github.com/azimuth-cloud/azimuth/), a self-service portal for managing cloud resources with a particular focus on simplifying the use of cloud for scientific computing, high-performance computing (HPC) and artificial intelligence (AI).

To sign in and choose your first platform, follow [Getting started](getting-started/getting-started.md).

The platforms, application templates and login methods available to you depend on your site and tenancy.
Some sites provide applications on an existing Kubernetes cluster without offering cloud machines or new clusters.

## Platforms
Platforms can be deployed directly from the Azimuth Platforms interface.
### [:fontawesome-solid-computer: Linux Workstation](platforms/linux-workstation.md)
A versatile Linux compute instance, which can be accessed using a web-browser.

### [:fontawesome-brands-python: Jupyter Notebook](platforms/jupyter-notebook.md)
A Jupyter notebook created from a [repo2docker-compatible](https://repo2docker.readthedocs.io/en/latest/) repository.
This appliance is deprecated but may still be available at your site.
For new notebooks, check whether your site provides [JupyterHub](platforms/kubernetes-applications/jupyterhub.md).

### [:fontawesome-solid-server: Slurm Cluster](platforms/slurm.md)
A multi-node [Slurm](https://slurm.schedmd.com/) batch-compute cluster.

### [:material-kubernetes: Kubernetes](platforms/kubernetes.md)
A fully-featured [Kubernetes](https://kubernetes.io/) container orchestration cluster.

## Kubernetes Applications
Kubernetes Applications run on an existing Kubernetes cluster.
Depending on your site, you can [create a cluster in Azimuth](platforms/kubernetes.md) or use one supplied by the site operator.
### [:fontawesome-brands-python: JupyterHub](platforms/kubernetes-applications/jupyterhub.md)
A multi-user JupyterHub on Kubernetes, powered by [zero-to-jupyterhub](https://zero-to-jupyterhub.readthedocs.io/en/latest/).

#### [:material-expansion-card-variant: GPU-enabled Jupyter Notebooks](platforms/kubernetes-applications/gpu-enabled-notebooks.md)
Launch a GPU-enabled Jupyter Notebook using JupyterHub.

### [:fontawesome-brands-python: DaskHub](platforms/kubernetes-applications/daskhub.md)
A multi-user DaskHub on Kubernetes. [Dask](https://docs.dask.org/en/stable/) is a flexible library for parallel computing in Python.

## Platform lifetimes

Before starting work, check whether your platform has an automatic deletion time.
See [Platform lifetimes and updates](platforms/lifetimes.md) for expiry, maximum lifetimes and deprecation notices.
