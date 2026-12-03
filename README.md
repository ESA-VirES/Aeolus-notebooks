# Aeolus Notebooks

Notebooks demonstrating access to products from the ESA Aeolus mission using [VirES for Aeolus](https://aeolus.services/) and the [ESA MAAP](https://explorer.maap.eo.esa.int/) platform.

* **Live Book:** [https://notebooks.aeolus.services](https://notebooks.aeolus.services)
* **Aeolus VRE (JupyterHub):** [https://vre.aeolus.services](https://vre.aeolus.services)

---

## Technology Stack

* **Documentation & Site Generation:** [Jupyter Book](https://jupyterbook.org) builds the static site deployed to Netlify.
* **Aeolus Mission Data Access:** [viresclient](https://viresclient.readthedocs.io/) provides programmatic access to Aeolus L1B, L2A, and L2B products via the VirES OWS API.
* **Earth Explorer / Raw Product Access:**
  * **Catalog & Data Discovery:** [ESA MAAP STAC Catalog](https://catalog.maap.eo.esa.int/catalogue/) (e.g. collection `AeolusBaseline16Products10`) with STAC Browser at `https://explorer.maap.eo.esa.int/mode/stac-browser/collections/AeolusBaseline16Products10`.
  * **Authentication:** OAuth2 OpenID Connect Bearer tokens from ESA MAAP IAM (`https://iam.maap.eo.esa.int/realms/esa-maap`).
  * **Reading Data:** [CODA](https://atmospherictoolbox.org/coda/) (Atmospheric Toolbox) for accessing parameters inside Earth Explorer `.DBL` / `.HDR` format files.
* **Analysis & Visualization:** `xarray`, `pandas`, `numpy`, `matplotlib`, `cartopy`, `netCDF4`, `ipywidgets`.

---

## Local Development & Testing

### 1. Environment Setup

You can use either a Python virtual environment or Conda/Mamba.

```bash
# Using Python venv
python3 -m venv .venv
source .venv/bin/activate

# Install Jupyter Book build and test dependencies
pip install -r requirements.txt
```

> **Note on executing notebooks:** To execute the notebooks locally (rather than just building HTML from existing outputs), you will also need the scientific libraries:
> ```bash
> pip install viresclient xarray pandas matplotlib cartopy netcdf4 ipywidgets watermark requests
> ```
> CODA python bindings require the underlying C library and product definition files (`CODA_DEFINITION`). On the Aeolus VRE and in the CI container these are pre-installed in `/usr/share/coda/definitions/`.

### 2. Configure VirES Token

Before executing notebooks, configure your VirES token (obtainable from [https://aeolus.services](https://aeolus.services)):

```bash
viresclient set_token https://aeolus.services/ows <YOUR_VIRES_TOKEN>
viresclient set_default_server https://aeolus.services/ows
```

### 3. Building the Jupyter Book

#### Quick Preview (build HTML from existing notebook outputs, no re-execution)
To quickly check formatting, styling, and navigation without running all notebooks:

```bash
jupyter-book build --config _config-testing.yml .
```

The generated HTML site will be in `_build/html/index.html`. Open it in any browser:

```bash
# macOS
open _build/html/index.html
# Linux
xdg-open _build/html/index.html
```

#### Full Execution & Build
To execute notebooks and then build the documentation:

```bash
# Execute notebooks using pytest with nbmake (in parallel or individually)
pytest --numprocesses 2 --nbmake --overwrite notebooks

# Build the book with cached execution
jupyter-book build --config _config.yml .
```

To run a single notebook:

```bash
pytest --nbmake notebooks/01a__Intro-Jupyter-Python.ipynb
```

---

## ESA MAAP STAC & OAuth Access

Notebook `notebooks/03e1_Demo-CODA.ipynb` retrieves original Earth Explorer products from the ESA MAAP STAC Catalog:

1. **Metadata Discovery:** Open and public via STAC API at `https://catalog.maap.eo.esa.int/catalogue/collections/AeolusBaseline16Products10` (or browser at `https://explorer.maap.eo.esa.int/mode/stac-browser/collections/AeolusBaseline16Products10`).
2. **Long-Lasting Token Retrieval:**
   * Visit the ESA MAAP portal: [https://portal.maap.eo.esa.int/ini/services/auth/token/](https://portal.maap.eo.esa.int/ini/services/auth/token/)
   * Authenticate using NASA Earthdata Login (EDL) or EO Sign-in and copy your 90-day offline token.
   * Documentation: [ESA MAAP Getting the Long-Lasting Token](https://docs.maap-project.org/en/hub/science/ESA_BIOMASS/ESA_BIOMASS_Simulated_Data_Access.html#Getting-the-ESA-MAAP-Long-Lasting-Token).
3. **Usage:**
   * Set the environment variable: `export MAAP_OFFLINE_TOKEN="<your_offline_token>"`
   * The notebook exchanges this token for a short-lived access token with the ESA MAAP Keycloak service (`https://iam.maap.eo.esa.int/realms/esa-maap/protocol/openid-connect/token`) to download the `.DBL` and `.HDR` data assets.
   * In automated builds or CI runs where no token is configured, the notebook safely skips live file downloading and preserves pre-computed outputs for display.

---

## Deployment & CI/CD Pipeline

Deployment is automated via GitHub Actions workflows in `.github/workflows/`:

* **`main.yml`:** Triggers on push to `main`. Runs the VRE docker image (`vre-aeolus-notebook:0.2.0d`), executes notebooks, builds the Jupyter Book, and deploys the production site to Netlify via `npx netlify-cli deploy --prod`.
* **`staging.yml`:** Triggers on push to `staging`. Deploys preview builds with the `staging` alias.

### Required GitHub Secrets:
* `EOX_REGISTRY_USER`, `EOX_REGISTRY_PASSWORD`: Access to the GitLab container registry.
* `VIRES_TOKEN`, `VIRES_TOKEN_STAGING`: VirES service authentication.
* `DATAU`, `DATAP` (or `MAAP_USERNAME`, `MAAP_PASSWORD`): Credentials for MAAP data retrieval.
* `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_API_ID`: Netlify deployment API credentials.

