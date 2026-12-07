---
hide:
  - footer
---

!!! Warning "Legacy platform"

    This repo2docker-based Jupyter Notebook platform is deprecated and marked as end of life in current Azimuth deployment defaults.
    This guide applies to sites where it is still available.
    For the Kubernetes-based notebook platform, see [JupyterHub](kubernetes-applications/jupyterhub.md).

### Moving your notebooks to JupyterHub

Copy your notebooks and any files you need from `/data` to storage outside the appliance.
Open your saved notebooks in [JupyterHub](kubernetes-applications/jupyterhub.md) and check that they run with the packages and data you need.
Once you have checked your work, you can [delete the old platform](../getting-started/getting-started.md#delete-a-platform-you-no-longer-need).

### Introduction
The Jupyter Notebook platform opens an existing Jupyter notebook repository in an executable environment on a cloud instance, making the notebook code immediately reproducible. The notebook is [accessed](#accessing-the-platform) via a web browser.

The Jupyter notebook that you want to launch should be available from a [repo2docker-compatible](https://repo2docker.readthedocs.io/en/latest/index.html) repository, hosted at GitHub, GitLab, Zenodo, Figshare or Dataverse.
The underlying platform functions similarly to [Binder](https://mybinder.org/), and is able to launch any notebook repository that conforms to the [Reproducible Execution Environment Specification (REES)](https://repo2docker.readthedocs.io/en/latest/specification/).

The Jupyter notebook instance has a cloud volume (or virtual disk) available at `/data`, which may be useful for working on 
large datasets that cannot be distributed with the notebook repository because of their size. The capacity of this cloud volume is configurable when launching the platform.

### Launching the legacy appliance

If your site still offers the appliance, choose **Jupyter Notebook** under **New platform**.
It may be listed in the **Deprecated** catalogue.
Fill in the options below and select **Create platform**.

### Launch configuration
!!! Warning

    Platforms and their names are visible to all members of the cloud project!

|**Option**                                | Explanation|
-------------------------------------------|---------------------------|
|**Platform name**                        | A name to identify the Jupyter Notebook platform.|
|**Notebook repository**                  | A [REES](https://repo2docker.readthedocs.io/en/latest/specification/) compliant Jupyter notebook repository URL.|
|**Jupyter notebook size**              | The size of the cloud instance to run the Jupyter notebook. The options in this menu are set by the cloud operator, and the number of CPUs and quantity of RAM are displayed for each size.|
|**Volume size**                           | The size (in Gigabytes) of the cloud volume (virtual disk) available at `/data`.|

### Accessing the platform

Wait for the platform to reach **READY**, then open the **Jupyter Notebook** service on its platform card.
Follow the sign-in prompt to access the notebook.

### Advanced
#### Platform monitoring
A [Grafana](https://grafana.com/oss/grafana/) dashboard for system monitoring is included in the platform, and is accessible from the platforms page. General current and historical system information is visible.
