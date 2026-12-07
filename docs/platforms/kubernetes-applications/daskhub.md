---
hide:
  - footer
---
!!! Warning

    DaskHub runs on a [Kubernetes cluster](../kubernetes.md) selected in Azimuth or provided for your tenancy by the site operator.

### Introduction
[DaskHub](https://github.com/dask/helm-chart/tree/main/daskhub) provides a multi-user, Dask-Gateway enabled JupyterHub.

DaskHub is deployed from the Azimuth Platforms page.
The available templates and versions are determined by your site operator.
If DaskHub is not listed, ask your site operator whether it is available for your tenancy.

### Launch process

1. [Sign in to Azimuth and select your tenancy](../../getting-started/getting-started.md).

1. On the Platforms page, select **New platform**, then select **DaskHub**.

1. Use the form to customise your deployment.
    The options depend on the template version offered by your site:

    | Option | Explanation |
    |--------|-------------|
    | **Platform name** | A name for your DaskHub deployment, unique among apps in the tenancy. |
    | **Kubernetes cluster** | If shown, select the cluster to use, or use the **+** button to create one. |
    | **Notebook CPUs** | The CPU limit for each user's notebook. |
    | **Notebook RAM** | The memory limit for each user's notebook. |
    | **Notebook storage** | The persistent storage capacity for each user's notebook. |

1. Select **Create platform** to start the deployment.
    New apps use the latest version offered by the selected template.

1. Wait for the app to reach **Deployed**, then open the **Jupyter Notebook** service on its platform card.
    Follow the sign-in prompt to access your notebook environment.

Before deleting the app or its cluster, save any notebooks and data you need to keep.
See [Deleting a platform](../../getting-started/getting-started.md#delete-a-platform-you-no-longer-need) for cleanup.
