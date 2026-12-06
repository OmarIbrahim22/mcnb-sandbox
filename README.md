# MetaCentrum Jupyter Notebooks

Sample Jupyter notebooks demonstrating integration with [MetaCentrum](https://metavo.metacentrum.cz/) and [e-INFRA CZ](https://www.e-infra.cz/) services. Each notebook covers one service, includes step-by-step documentation, and is designed to run on [ondemand.metacentrum.cz](https://ondemand.metacentrum.cz/) and [jupyter.e-infra.cz](https://jupyter.e-infra.cz/).

See them run: [omaribrahim22.github.io/metacentrum-notebooks-site](https://omaribrahim22.github.io/metacentrum-notebooks-site/) shows every notebook with its real output, readable without an account or any installation.

---

## Notebooks

| # | Notebook | Service | Credentials |
|---|----------|---------|-------------|
| 00 | [Environment Check](notebooks/00_environment_check.ipynb) | Diagnostics & credential setup wizard | None |
| 01 | [S3 Object Storage](notebooks/01_s3_object_storage.ipynb) | [CESNET S3 storage](https://docs.du.cesnet.cz/en/docs/object-storage-s3/s3-service) | S3 endpoint, access key, secret key (bucket optional) |
| 02 | [Invenio Repository](notebooks/02_invenio_repository.ipynb) | [NRP Data Catch-all Repository](https://datarepo.eosc.cz) | NRP API token |
| 03 | [OpenStack API](notebooks/03_openstack_api.ipynb) | [e-INFRA Cloud](https://docs.platforms.cloud.e-infra.cz/en/docs/iaas-cloud/technical-reference/brno-g2-site) | OpenStack application credentials |
| 04 | [Open WebUI Chat API](notebooks/04_open_webui_chat_api.ipynb) | [e-INFRA AI Chat](https://docs.cerit.io/en/docs/ai-as-a-service/chat-ai) | AI API token |
| 05 | [GPU + Local AI Model](notebooks/05_gpu_container_ai_model.ipynb) | Session GPU, PyTorch, [Ollama](https://ollama.com) | None (Ollama install, optional config) |
| 06 | [R Kernel Demo](notebooks/06_r_kernel_demo.ipynb) | R language kernel | None (R kernel required) |
| 07 | [MATLAB Kernel Demo](notebooks/07_matlab_kernel_demo.ipynb) | MATLAB kernel | None (MATLAB kernel required) |
| 08 | [Jupyter AI Assistant](notebooks/08_jupyter_ai_assistant.ipynb) | [Jupyter AI](https://jupyter-ai.readthedocs.io/en/v3/) with [e-INFRA AI](https://docs.cerit.io/en/docs/ai-as-a-service/ai-api) | AI API token (same as 04) |

---

## For Reviewers

Each notebook is self-contained, so you only need the one for your service.

1. Clone the repository and install the dependencies for your notebook (see [How to Use](#how-to-use)).
2. Put your own credentials for that service into `.env` -- the variables are listed in `env.example` and at the top of the notebook.
3. Run the notebook top to bottom.

Notebooks are committed without outputs on purpose. Notebooks 01 and 02 create a few test objects / one draft record and delete them again in their Cleanup section (01 also creates and deletes a temporary bucket when `S3_BUCKET` is not set); 03 and 04 only read; 05 downloads a small language model (about 1 GB; on MetaCentrum into `$SCRATCHDIR`, otherwise kept in `~/.ollama`) when Ollama is installed and stops its local model server in Cleanup. Notebooks 06 and 07 need an R or MATLAB kernel and no credentials. 08 only reads; one of its cells fails on purpose to show error explanation.

---

## How to Use

### On MetaCentrum OnDemand

OnDemand's Python is the operating system's own copy: plain `pip install` is refused there. The packages therefore go into a separate Python environment in the session's scratch directory (`$SCRATCHDIR`: fast local disk, nothing large in your home quota), registered as the Jupyter kernel "Python 3.11 (mcnb)".

1. Open a terminal in JupyterLab and clone the repository into your home directory, then copy `env.example` to `env` (no leading dot -- OnDemand blocks dotfiles) and fill in your credentials (see [Credential Setup](#credential-setup)):
   ```bash
   git clone https://github.com/OmarIbrahim22/mcnb-sandbox.git
   cd mcnb-sandbox
   cp env.example env
   ```
2. Set up the environment, from the repository folder:
   ```bash
   python3 -m venv --clear --without-pip --system-site-packages $SCRATCHDIR/venv          # 1. create an empty Python environment in scratch
   $SCRATCHDIR/venv/bin/python -m pip install --upgrade --ignore-installed pip             # 2. give it its own, current pip
   TMPDIR=$SCRATCHDIR $SCRATCHDIR/venv/bin/python -m pip install --no-cache-dir -e ".[all,jupyterai]"   # 3. install this repository and its libraries
   $SCRATCHDIR/venv/bin/python -m ipykernel install --user --name mcnb --display-name "Python 3.11 (mcnb)"   # 4. offer it as a Jupyter kernel
   ```
   Scratch is deleted when the session ends, so run these four lines again at the start of every session (a few minutes). The repository and your `env` file stay in your home.
3. Reload the JupyterLab browser tab, open **`00_environment_check.ipynb`** and run all cells -- it verifies your environment. The notebooks open in the "Python 3.11 (mcnb)" kernel; if JupyterLab asks for a kernel, choose that one.
4. Open any other notebook and run it.

### On e-INFRA CZ JupyterHub

1. Upload or clone this repository into your JupyterHub home directory.
2. Open a terminal in JupyterLab and run `pip install -e ".[all]"` once (see the table below if you'd rather install only what a specific notebook needs).
3. Copy `env.example` to `env` and fill in your credentials (see [Credential Setup](#credential-setup)).
4. Open **`00_environment_check.ipynb`** and run all cells -- it verifies your environment. When JupyterLab asks for a kernel (the notebooks name the OnDemand kernel "Python 3.11 (mcnb)"), choose the default Python 3 kernel.
5. Open any other notebook and run it. Each notebook's first cell only *checks* that its dependencies are importable; it never installs anything on your behalf. If something is missing, it prints the exact `pip install -e ".[...]"` command to run.

### Locally

```bash
git clone https://github.com/OmarIbrahim22/metacentrum-notebooks.git
cd metacentrum-notebooks
python3.11 -m venv .venv && source .venv/bin/activate   # Python 3.11 or newer
pip install -e ".[all]" jupyterlab
jupyter lab
```

`jupyterlab` is installed separately because JupyterHub platforms already provide it. If `python3.11` is not installed, `uv venv --python 3.11 .venv` downloads it. Then start with `00_environment_check.ipynb`. `.[all]` installs every notebook's dependencies in one go; use one of the narrower extras below if you only need a subset.

| Extra | Installs | Needed by |
|-------|----------|-----------|
| `.[s3]` | `boto3` | 01 - S3 Object Storage |
| `.[invenio]` | `requests` | 02 - Invenio Repository |
| `.[openstack]` | `openstacksdk` | 03 - OpenStack API |
| `.[openwebui]` | `openai` | 04 - Open WebUI Chat API, 05 - local model chat |
| `.[all]` | all of the above | everything except 08 |
| `.[jupyterai]` | `jupyter-ai[magics,jupyternaut]` | 08 - Jupyter AI Assistant (not part of `.[all]`; the chat panel appears after a JupyterLab restart) |

Notebook 00 needs no extras beyond the base `pip install -e .`. Notebook 05 runs with the base install too; it uses `openai` (`.[openwebui]`), PyTorch (`pip install torch`) and Ollama when they are present and skips those steps otherwise.

---

## Credential Setup

Credentials are **never stored in the repository**. Options:

1. **Manual file (recommended)** -- Copy `env.example` to `env` in the repo root and fill in your values. Use `env` rather than `.env` on OnDemand, whose file browser blocks dotfiles; locally either name works. Both are gitignored.

2. **Home directory config** -- Create `~/.config/mcnb/env` manually. This file has the highest priority and is shared by every checkout of the repository.

3. **Interactive wizard (optional)** -- `00_environment_check.ipynb` contains a commented-out call to `setup_env()`. Uncomment it to be prompted for each value; it writes `~/.config/mcnb/env` (option 2).

The file `env.example` lists all variables with links to documentation for obtaining each credential.

---

## What Each Notebook Demonstrates

**00 -- Environment Check**: Detects runtime (local vs MetaCentrum vs e-INFRA), Python version, GPU availability, free space in home, `$SCRATCHDIR` and `/tmp`. Explains credential setup and contains the optional credential wizard.

**01 -- S3 Object Storage**: Full CRUD cycle using `boto3` -- list buckets, use your bucket or create a temporary one, upload a uniquely named test object, download and verify, generate a presigned URL, retrieve metadata, copy a real file with `upload_file` / `download_file`, read a CSV straight into memory, clean up (including the temporary bucket).

**02 -- Invenio Repository**: Invenio REST API for the National Repository Platform (default: Data Catch-all Repository) -- create a draft record, upload a file (three-step process), retrieve draft details, delete the draft. Nothing is published.

**03 -- OpenStack API**: Read-only exploration of e-INFRA OpenStack cloud using `openstacksdk` -- authenticate, list flavors/images, check compute quotas, list servers and networks.

**04 -- Open WebUI Chat API**: OpenAI-compatible API for e-INFRA AI chat -- list models and pick a chat-capable one, simple chat completion, multi-turn conversation, code generation, streaming responses.

**05 -- GPU + Local AI Model**: Check the session's GPU, compare a PyTorch matrix multiplication on CPU and GPU, start an Ollama server and run a small language model on the GPU, chat with it through the same OpenAI client as notebook 04. Optional: test whether containers start from the session, with a PBS job script for running Apptainer with `--nv` on a GPU node.

**08 -- Jupyter AI Assistant**: Jupyter AI (version 3) connected to e-INFRA AI -- `%%ai` commands for questions, data from the session, generated code as a new cell, formulas, HTML and JSON answers, follow-up questions, references to earlier cells (`In`, `Out`), explaining and fixing an error (`%ai fix`); optionally a local Ollama model; setup of the chat panel with the Jupyternaut assistant.

**06 -- R Kernel Demo**: Basic R usage in Jupyter -- vectors and data frames, base R graphics, correlation and linear regression, the built-in `iris` dataset, checking for installed packages.

**07 -- MATLAB Kernel Demo**: MATLAB in Jupyter -- arrays and matrices, plotting, solving a linear system, basic statistics, numerical integration, symbolic math (if the toolbox is available).

---

## Shared Helper Package (`mcnb`)

All Python notebooks import from `src/mcnb/` to keep credential handling and utilities consistent:

| Function | Purpose |
|----------|---------|
| `env.need("VAR")` | Return a required env var or raise a clear error |
| `env.optional("VAR")` | Return an env var or `None` if not set |
| `env.mask(value)` | Mask credentials for safe printing (`****abcd`) |
| `env.setup_env()` | Interactive credential configuration wizard |
| `util.detect_environment()` | Detect platform, Jupyter, MetaCentrum, e-INFRA |
| `util.check_gpu_available()` | Check GPU availability via nvidia-smi |
| `util.fmt_error(e, label)` | Format exceptions consistently |
| `util.check_deps(deps)` | Return the pip names of any missing dependencies |
| `util.require_deps(deps, extra)` | Raise `ImportError` with the install command if anything is missing (never installs) |

---

## Requirements

- Python 3.11+ (the Jupyter kernel must run Python 3.11 or newer; check with `python3 -V` in a terminal)
- Jupyter environment (JupyterLab, JupyterHub, or local)
- Service-specific credentials (see table above)
- For notebook 06: R kernel ([IRkernel](https://irkernel.github.io/))
- For notebook 07: MATLAB kernel

---

*Bachelor thesis project -- Faculty of Informatics, Masaryk University*

---

## License

The code in this repository is released under the MIT License; see [LICENSE](LICENSE).
