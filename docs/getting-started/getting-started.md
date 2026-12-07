---
hide:
  - footer
---

This guide is for users who create and manage platforms in the Azimuth portal.
If you have been given a link to an existing platform, such as JupyterHub, its owner can give you access without an Azimuth portal account.

## Before you start

You need the Azimuth portal address, a login method supported by your site and access to a tenancy.
Your site operator can provide these.
A tenancy is a shared workspace for a group of Azimuth users.

On sites using OpenStack, each tenancy corresponds to a cloud project, and resources belong to that project rather than to individual users.
Access to those resources depends on project membership, assigned roles and the cloud's access policies.

## Sign in

Sign in to the portal using the method provided by your site, then select the tenancy you want to work in.

- For the default OpenStack login, enter your OpenStack username and password.
- For organisation login, follow the link to your organisation's sign-in page.
- If your site offers application credential login, enter the credential ID and secret.
  To create cloud platforms this way, you need an unrestricted application credential for the project.

If your tenancy is missing, ask the operator to check your project access or group membership.

## Create your first platform

In **Platforms**, choose a platform type available to your tenancy and follow its guide below.

| What you want to do | Guide |
| --- | --- |
| Use a Linux desktop or shell in your browser | [Linux Workstation](../platforms/linux-workstation.md) |
| Work with notebooks | [JupyterHub](../platforms/kubernetes-applications/jupyterhub.md), or [DaskHub](../platforms/kubernetes-applications/daskhub.md) for parallel Python workloads |
| Run batch jobs | [Slurm](../platforms/slurm.md) |
| Manage a Kubernetes cluster and deploy your own applications | [Kubernetes](../platforms/kubernetes.md) |

Applications such as JupyterHub need a Kubernetes cluster, which you select or create as described in the application guide.
If your site runs in standalone mode, the operator supplies the cluster for your tenancy.

Before confirming creation, check the requested resources against your quota and review any [automatic deletion time](../platforms/lifetimes.md).

## Open a service

Wait for deployment to complete, then use a service link on the platform card or in **Details**, such as the desktop, JupyterHub or Grafana link.
If a service asks you to sign in, use the Azimuth identity provider to reuse your portal login, or the other login method supplied by the platform owner.
Access to a platform's services is managed separately from access to the portal, so a collaborator can use a service without managing the platform itself.

## Delete a platform you no longer need

Copy any data you need to keep to storage outside the platform before deleting it.
For a shared platform, check with the other users first.

Open the platform's **Details** and select **Delete**, then confirm with **Delete platform**.

Deletion cannot be undone through the portal.
Deleting a Kubernetes cluster also removes access to the applications running on it.
