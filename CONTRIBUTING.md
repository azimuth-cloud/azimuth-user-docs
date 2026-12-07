# Contributing to the user guide

Choose the page under `docs/` that covers the feature you want to update.
For a new page, add an entry to `nav` in `mkdocs.yml`.
Use the [preview and build instructions](README.md#preview-and-build) to check your changes locally.

## Check the behaviour

Use the [portal source](https://github.com/azimuth-cloud/azimuth) to check button labels, form fields and available actions.
The [deployment configuration](https://github.com/azimuth-cloud/ansible-collection-azimuth-ops) and [application charts](https://github.com/azimuth-cloud/azimuth-charts) define the default platforms and app forms.
Sites can change these defaults, so distinguish optional features and site settings from behaviour that applies to every installation.

In the pull request, state which Azimuth version or source revision you checked.
If you tested the steps on a deployment, include its version and relevant settings.
If you only checked the source, say so.

Keep instructions focused on what users need to do and what they should see afterwards.
Explain unfamiliar terms when they first appear, and link to the operator guide for deployment configuration.
Preserve existing text and line breaks when the content does not need to change.
Write each new or changed sentence on its own line.

## Screenshots

Capture screenshots from a running deployment and record its version in the pull request.
Remove personal details, credentials and other private information before adding an image.
Save images under `docs/assets/images/` and use a relative link from the page.
When a screenshot no longer matches the instructions, replace it or remove it.

## Before submitting

Run `mkdocs build --strict` and preview the pages you changed.
Check navigation, links, tables and images.
Describe the changed behaviour and how you checked it in the pull request.
