# Azimuth user documentation

This repository contains the [Azimuth user guide](https://azimuth-cloud.github.io/azimuth-user-docs/).
It covers signing in, deploying platforms and accessing their services.
For installing and operating Azimuth, see the [operator documentation](https://azimuth-config.readthedocs.io/).

The site is built from `docs/` using [MkDocs](https://www.mkdocs.org/).
Navigation and theme settings are in `mkdocs.yml`.

## Preview and build

Use Python 3.9 or newer and a virtual environment to install the documentation dependencies:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

Open the local URL printed by MkDocs to preview your changes.
To check the complete site before submitting a pull request:

```sh
mkdocs build --strict
```

The generated site is written to `site/`.
After a change is merged into `main`, check the [publishing workflow run](https://github.com/azimuth-cloud/azimuth-user-docs/actions/workflows/deploy-pages.yml) to see whether the site was updated.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for checking instructions against the portal and updating screenshots.
For code contributions, see the [Azimuth development guide](https://azimuth-config.readthedocs.io/en/latest/developing/).
