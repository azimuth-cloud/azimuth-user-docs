---
hide:
  - footer
---

# Platform lifetimes and updates

## Automatic deletion

Creating a cloud platform or Kubernetes cluster opens **Platform scheduling** to check resource quotas before you confirm creation.
When scheduling is enabled at your site, you can choose a lifetime under **Platform auto-deletion time**.
The duration starts when you confirm creation and includes the time spent deploying the platform.
You can delete the platform yourself when you finish using it.

The site operator can set a maximum lifetime for a platform type or Kubernetes cluster template.
If a maximum is set, the form displays it and requires an auto-deletion time within that limit.
If no maximum is set, **Never automatically delete this platform** is available.

Before starting a long-running job, check **Expires** on the platform card or in **Details**.
This is the end of the lease.
Your site may start shutting down the platform before that time.
Finish your work and copy any data you want to keep to storage outside the platform well in advance.
If you need more time, contact your site operator as early as possible.

## Applications on a Kubernetes cluster

Applications running on an Azimuth Kubernetes cluster depend on that cluster's lifetime.
If the cluster expires or is deleted, its applications become unavailable too.
The application card shows the parent cluster's expiry when one is set.

For applications on a cluster supplied by the operator in a standalone installation, ask the operator about the cluster's lifetime and maintenance policy.

## Deprecation and end-of-life notices

For Kubernetes, a **deprecated** template means you should review the replacement templates offered under **Details** and **Upgrade**.
The template determines the Kubernetes version and other cluster settings, so ask your site operator which upgrade is appropriate for your workloads.
See [Kubernetes access and updates](kubernetes.md#access-and-updates) before upgrading.

Some appliances display an end-of-life warning that the platform type will be removed in a future release.
For example, the repo2docker-based Jupyter Notebook appliance is deprecated but may still be offered by your site.
Ask your site operator about migration options and timing before starting new work on an appliance with this warning.
