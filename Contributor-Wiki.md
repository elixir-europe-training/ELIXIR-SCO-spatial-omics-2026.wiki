# Contributor Wiki

This wiki documents how the course infrastructure works: how each practical's software environment is defined with [Pixi](https://pixi.sh), how those environments are packaged into Docker containers, and how the containers are run on [SciLifeLab Serve](https://serve.scilifelab.se/) so participants can use them.

If you are **writing or maintaining a practical**, this is the page you need. It walks through the full lifecycle step by step.

> The rendered course website lives at <https://elixir-europe-training.github.io/ELIXIR-SCO-spatial-omics-2026/>. This wiki is for the people building the material, not the participants taking the course.

---

## Table of contents

1. [Overview: how it all fits together](#overview-how-it-all-fits-together)
2. [Prerequisites](#prerequisites)
3. [Repository layout](#repository-layout)
4. [Part 1: Creating and editing a Pixi environment](#part-1--creating-and-editing-a-pixi-environment)
5. [Part 2: Using a Pixi environment locally](#part-2--using-a-pixi-environment-locally)
6. [Part 3: Building a Docker container from an environment](#part-3--building-a-docker-container-from-an-environment)
7. [Part 4: Running a container locally to test it](#part-4--running-a-container-locally-to-test-it)
8. [Part 5: Running a container on SciLifeLab Serve](#part-5--running-a-container-on-scilifelab-serve)
9. [Part 6: Automated builds (GitHub Actions / GHCR)](#part-6--automated-builds-github-actions--ghcr)
10. [The download script (`download_labs.sh`)](#the-download-script-download_labssh)
11. [Practical data & Zenodo](#practical-data--zenodo)
12. [Troubleshooting & FAQ](#troubleshooting--faq)

---

## Overview: how it all fits together

Each practical ships as a self-contained, reproducible compute environment. The pipeline is:

```
pixi.toml  ──pixi──▶  pixi.lock  ──Docker build──▶  container image  ──push──▶  GHCR  ──▶  Serve
(you edit)          (locked deps)   (Jupyter or       (tagged)         (registry)   (participants
                                     RStudio)                                         run it)
```

- **Pixi** manages the conda/PyPI packages for each practical. You declare packages in `pixi.toml`; Pixi resolves them into a fully pinned `pixi.lock` for reproducibility.
- **Docker** turns a practical's locked environment into a runnable image. There are two Dockerfiles: one that launches **JupyterLab** (Python practicals) and one that launches **RStudio Server** (R practicals, e.g. practical 7).
- **GitHub Actions** builds and pushes these images to the **GitHub Container Registry (GHCR)** automatically when environment or Docker files change.
- **SciLifeLab Serve** is where the containers actually run for participants during the course.

You can do everything manually (Parts 1–5), but in practice the CI (Part 6) builds the images for you: you mostly just edit `pixi.toml`/`pixi.lock` and push.

---

## Prerequisites

Install these locally before you start:

| Tool | Why | Install |
|------|-----|---------|
| [Pixi](https://pixi.sh/latest/#installation) | Manage environments | `curl -fsSL https://pixi.sh/install.sh \| bash` |
| [Docker](https://docs.docker.com/get-docker/) | Build/run containers | Docker Desktop or engine |
| [Git](https://git-scm.com/) | Clone the repo, commit changes | system package manager |
| A [Docker Hub](https://hub.docker.com/) account (optional) | Push test images | for manual pushes |
| A [SciLifeLab Serve](https://serve.scilifelab.se/) account | Run containers for the course | sign up with your institution |

Clone the repo:

```bash
git clone https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026.git
cd ELIXIR-SCO-spatial-omics-2026
```

> **Apple Silicon / ARM note:** the containers target `linux/amd64`. Always build with `--platform linux/amd64` (shown below) so the image matches what runs on Serve.

---

## Repository layout

The parts that matter for environments and containers:

```
ELIXIR-SCO-spatial-omics-2026/
├── docker/
│   ├── README.md              # brief version of these instructions
│   ├── download_labs.sh       # participant helper to fetch practicals into the container
│   ├── jupyter/Dockerfile     # builds a JupyterLab image for a practical
│   └── rstudio/Dockerfile     # builds an RStudio Server image (used by practical 7)
├── practicals/
│   ├── practical_0/
│   │   ├── env/
│   │   │   ├── pixi.toml       # <- you edit this: declared dependencies
│   │   │   └── pixi.lock       # <- generated: fully pinned, reproducible
│   │   └── *.ipynb             # the notebook(s) for the practical
│   ├── practical_2/ … practical_9/   (same shape)
│   └── ...
├── scripts/
│   └── run_docker_image_jupyter.sh   # old local run command, to be deleted
└── .github/workflows/
    └── build_push.yml         # CI: builds & pushes all images to GHCR
```

Every practical has its own `env/` directory containing exactly two Pixi files: `pixi.toml` (what you edit) and `pixi.lock` (what Pixi generates). Replace `X` with the practical number throughout this guide.

---

## Part 1: Creating and editing a Pixi environment

Each practical's environment lives in `practicals/practical_X/env/`. Out of the box it contains a minimal environment that lets **JupyterLab** (or **RStudio**) run; you extend it with whatever packages your practical needs.

### 1a. Add packages

Navigate into the practical's `env/` directory and use `pixi add`:

```bash
cd practicals/practical_X/env/
pixi add --no-install <package-a> <package-b> ...
```

Example: adding a couple of Python analysis packages:

```bash
cd practicals/practical_0/env/
pixi add --no-install scanpy spatialdata squidpy
```

- `--no-install` updates `pixi.toml` **and** `pixi.lock` (resolving/pinning versions) **without** downloading the packages into a local `.pixi/` env. This keeps the step fast, the actual install happens later inside the Docker build. Drop `--no-install` if you want to install locally and try the environment on your own machine (see [Part 2](#part-2--using-a-pixi-environment-locally)).
- You can also **edit `pixi.toml` by hand** and then run `pixi install --no-install`..., but the cleaner path is `pixi add`/`pixi remove`, which keep the lockfile in sync automatically.

### 1b. What `pixi.toml` looks like

A Python (Jupyter) practical, e.g. `practical_0/env/pixi.toml`:

```toml
[workspace]
authors = ["Your Name <you@example.com>"]
channels = ["conda-forge", "bioconda"]
name = "env"
platforms = ["linux-64"]
version = "0.1.0"

[tasks]

[dependencies]
ipykernel = ">=7.2.0,<8"
jupyter   = ">=1.1.1,<2"
scanpy    = ">=1.12.1,<2"
spatialdata = ">=0.7.3,<0.8"
# ... your packages
```

An R (RStudio) practical, e.g. `practical_7/env/pixi.toml`, pulls R/Bioconductor packages (prefixed `r-` and `bioconductor-`) from the same channels:

```toml
[dependencies]
"r-spatstat.geom" = ">=3.8_1,<4"
r-ggplot2 = ">=4.0.3,<5"
bioconductor-spatialexperiment = ">=1.20.0,<2"
bioconductor-voyager = ">=1.12.0,<2"
# ...
```

Key points:
- **Channels** are `conda-forge` and `bioconda`: search these (e.g. on <https://prefix.dev>) for the correct package name before adding.
- **`platforms = ["linux-64"]`** because the containers run on Linux. If you develop on macOS/Windows and want to install locally, you may need to add your platform (e.g. `osx-arm64`) to the `platforms` list, but keep `linux-64` in the list, since that is what the container uses.
- **`ipykernel` + `jupyter`** must stay in Jupyter practicals, they're what makes the notebook kernel work inside the container.

### 1c. Remove or change packages

```bash
pixi remove <package-name>          # drop a package
pixi add <package-name>==1.2.3      # pin an exact version
```

If you have to remove a package because of a conflict, **flag it in your pull request** so the maintainers can discuss it.

### 1d. Commit both files

Always commit **both** `pixi.toml` and `pixi.lock` together. The lockfile is what guarantees the container is reproducible.

```bash
git add practicals/practical_X/env/pixi.toml practicals/practical_X/env/pixi.lock
git commit -m "practical X: add <packages>"
```

---

## Part 2: Using a Pixi environment locally

You don't have to build a container to try out an environment. From inside a practical's `env/` directory:

```bash
cd practicals/practical_X/env/

# Install the locked environment into a local .pixi/ folder
pixi install --locked

# Drop into a shell with the environment activated
pixi shell

# ...or run a single command in the environment without activating a shell
pixi run jupyter lab
pixi run python -c "import scanpy; print(scanpy.__version__)"
```

- `--locked` installs **exactly** what's in `pixi.lock` and errors if the lockfile is out of date, this is the reproducible path and mirrors what the Docker build does.
- To launch the notebook the same way participants will, `pixi run jupyter lab` from the practical directory works for Python practicals.
- If you're on Apple Silicon/Windows and installation fails, see the platform note in [Part 1b](#1b-what-pixitoml-looks-like).
- Apple macOS Tahoe+ currently have issues running emulated `linux/amd64` Jupyter server. If you see that the kernel is stuck at `Connecting` that means you've this bug.

Exit a `pixi shell` with `exit`. The local `.pixi/` folder is git-ignored and can be deleted anytime.

---

## Part 3: Building a Docker container from an environment

Two Dockerfiles turn a practical's environment into a runnable image:

| Dockerfile | IDE it launches | Port | Used by |
|------------|-----------------|------|---------|
| `docker/jupyter/Dockerfile` | JupyterLab | `8888` | Python practicals (0, 2, 3, 4, 5, 8, 9) |
| `docker/rstudio/Dockerfile` | RStudio Server | `8787` | R practicals (7) |

Both use a **multi-stage build**: a Pixi build stage runs `pixi install --locked` for the practical you select, then the environment is copied into a slim Ubuntu runtime image that starts the IDE. They pick which practical to build via the `PRAC` build argument, which points at `practicals/practical_${PRAC}/env/`.

### Build a Jupyter image

Run from the **repository root** (not the `docker/` directory, the build context must be the repo root so the Dockerfile can reach the `practicals/` tree):

```bash
docker build \
  --platform linux/amd64 \
  --build-arg PRAC=X \
  -t <YOUR-DOCKERHUB-ID>/elixir-prac-X:<version> \
  -f docker/jupyter/Dockerfile \
  .
```

### Build an RStudio image (practical 7)

```bash
docker build \
  --platform linux/amd64 \
  --build-arg PRAC=7 \
  -t <YOUR-DOCKERHUB-ID>/elixir-prac-7:<version> \
  -f docker/rstudio/Dockerfile \
  .
```

Replace:
- `X`: the practical number (e.g. `0`).
- `<YOUR-DOCKERHUB-ID>`: your Docker Hub username (only needed if you push manually; CI pushes to GHCR instead).
- `<version>`: a version tag such as `v1.0`. **Bump this every time you change the environment** (see the versioning note in [Part 5](#part-5--running-a-container-on-scilifelab-serve)).

### Push the image (manual route)

To make an image available to pull on Serve, push it to a registry you control:

```bash
docker push <YOUR-DOCKERHUB-ID>/elixir-prac-X:<version>
```

> In normal operation you don't need to build/push by hand: [GitHub Actions](#part-6--automated-builds-github-actions--ghcr) builds every practical image and pushes it to GHCR automatically. Manual builds are mainly for local testing or one-off images.

---

## Part 4: Running a container locally to test it

Before deploying to Serve, run the image on your machine to confirm the IDE starts and the packages import.

### Jupyter

```bash
docker run --rm -p 8888:8888 <YOUR-DOCKERHUB-ID>/elixir-prac-X:<version>
```

Then open <http://localhost:8888> in a browser. The JupyterLab password baked into the image is **`spatial`** (there is no token). Inside JupyterLab, choose the **"ELIXIR Spatial Omics Kernel"** for notebooks, that's the kernel wired to the Pixi environment.

To edit files on your host while working in the container, bind-mount a directory. There is an example run script at `scripts/run_docker_image_jupyter.sh` you can adapt; a minimal mounted run looks like:

```bash
docker run --rm \
  -p 8888:8888 \
  --mount type=bind,source="$PWD",target=/home/nbis/work \
  <YOUR-DOCKERHUB-ID>/elixir-prac-X:<version>
```

### RStudio (practical 7)

```bash
docker run --rm -p 8787:8787 <YOUR-DOCKERHUB-ID>/elixir-prac-7:<version>
```

Open <http://localhost:8787>. If asked, log in with username **`rstudio`** / password **`rstudio`**.

### Sanity checks
- Does the IDE load in the browser?
- Can you import/library-load your practical's key packages?
- Does the notebook/script for the practical run end to end?

---

## Part 5: Running a container on SciLifeLab Serve

The final containers run on [SciLifeLab Serve](https://serve.scilifelab.se/) during the course.

### Get access
Default Serve accounts are capped at **5 GB memory and 2 CPUs**, which is not enough for these practicals. There is a shared project **`test_elixir_spatial`** with more resources, **contact Aditya** for access once you have a Serve account.

### Deploy a custom app
1. Go to **My Projects → `test_elixir_spatial`**.
2. Find the **Custom App** section and click **Create**.
3. Fill in:
   - **Mount path:** `/home/nbis/work`
   - **Hardware:** pick an allocation large enough for the practical.
   - **Port:** `8888` (Jupyter), use `8787` for the RStudio practical.
   - **Image:** `docker.io/<YOUR-DOCKERHUB-ID>/elixir-prac-X:<version>` (or the GHCR path if you pushed there).
   - **Title:** any suitable name.
   - Leave the rest blank.
4. Click **Submit**, wait for the container to sync, then click **Open App**.

### Notes when running on Serve
- **JupyterLab password:** `spatial`.
- **Versioning is mandatory.** If you update the environment and rebuild the image but keep the *same* version tag, **Serve will not pick up the new image**. Always publish a new version tag and point the app at it.
- **Fetching materials:** use the download script (below) to pull the notebooks/scripts and data into `/home/nbis/work`. It fetches from the repo's **`main`** branch by default.
- **Disk quota / deleted files:** deleting files in the Serve GUI doesn't always free space. If you hit quota problems, check `/home/nbis/work/.Trash-1000/` and empty it if it holds large files.

---

## Part 6: Automated builds (GitHub Actions / GHCR)

You usually don't build images by hand. The workflow at `.github/workflows/build_push.yml` builds and pushes every practical image to the **GitHub Container Registry (GHCR)** automatically.

### When it runs
On every push to `main` that touches any of:
- `docker/jupyter/**`
- `docker/rstudio/**`
- `docker/download_labs.sh`
- `practicals/*/env/**`  ← editing a `pixi.toml`/`pixi.lock` triggers a rebuild
- `.github/workflows/build_push.yml`

### What it builds
A build matrix creates one image per practical with the right IDE:

| Practical | IDE |
|-----------|-----|
| 0, 2, 3, 4, 5, 8, 9 | Jupyter |
| 7 | RStudio |

(Practical 1 is intentionally absent.)

### How images are tagged
Each build produces two tags (image name = the repo path on GHCR):

```
practical-<N>-<ide>-<UTC-timestamp>    e.g. practical-0-jupyter-20260703-101500
practical-<N>-<ide>-latest             e.g. practical-0-jupyter-latest
```

Because Serve caches by tag, prefer pointing production apps at a **specific timestamped tag** rather than `-latest`, so an app doesn't silently change under participants.

### Practical takeaway
To ship an environment change: **edit `pixi.toml`, commit `pixi.toml` + `pixi.lock`, and push to `main`.** CI rebuilds and pushes the image; you then point (or re-point) the Serve app at the new tag.

---

## The download script (`download_labs.sh`)

`docker/download_labs.sh` lets participants fetch practicals from GitHub into the container's `work/` directory. It's baked into every image (as `~/download-labs.sh`) and can run interactively or with arguments.

```bash
bash download_labs.sh [OPTIONS] [COMMAND]
```

### Options (place **before** the command)

| Flag | Long form | Default | Description |
|------|-----------|---------|-------------|
| `-r` | `--repo` | `elixir-europe-training/ELIXIR-SCO-spatial-omics-2026` | GitHub repo (`OWNER/NAME`) |
| `-b` | `--branch` | `main` | Branch to download from |
| `-p` | `--parent` | `practicals` | Folder in the repo holding the practicals |
| `-n` | `--n-practicals` | `10` | Total number of practicals (status view / reset-all) |
| `-d` | `--dest` | `work/` | Local destination directory |

### Commands

| Command | Description |
|---------|-------------|
| *(none)* | Open the interactive menu |
| `all` | Download all practicals |
| `0 3 7` | Download specific practicals by number |
| `reset 2` | Delete practical 2 |
| `reset all` | Delete all practicals |

### Examples

```bash
# Interactive menu
bash download_labs.sh

# Everything, to a custom folder
bash download_labs.sh --dest ~/practicals all

# Practicals 0 and 3 from a feature branch
bash download_labs.sh -b dev 0 3

# Reset practical 5
bash download_labs.sh reset 5
```

---

## Practical data & Zenodo

If your practical needs large datasets, they will be hosted on **Zenodo** rather than committed to the repo. Let the maintainers know which files you need uploaded; they'll consolidate everything into a central Zenodo page and wire the files into the download script. If you need a dataset added sooner, open an issue requesting it.

---

## Troubleshooting & FAQ

**`pixi install --locked` fails saying the lockfile is out of date.**
Your `pixi.toml` and `pixi.lock` are out of sync. Run `pixi install` (without `--locked`) once to regenerate the lock, or re-run `pixi add`. Commit both files.

**A package name isn't found.**
Search <https://prefix.dev> for the exact name on `conda-forge`/`bioconda`. R packages are usually `r-<name>`; Bioconductor packages are `bioconductor-<name>`.

**Local `pixi install` fails on my Mac/Windows.**
The environments target `linux-64`. Add your platform to the `platforms` list in `pixi.toml` for local use (keep `linux-64` there too), or just test inside the Docker container instead.

**I updated the environment but Serve still shows the old packages.**
You reused the same image tag. Bump the `<version>` / use a fresh timestamped tag and re-point the Serve app.

**Docker build can't find the `practicals/` files.**
You're not building from the repo root. Run `docker build … -f docker/<ide>/Dockerfile .` with the trailing `.` being the repository root.

**Build works locally but the image is wrong architecture on Serve.**
Always pass `--platform linux/amd64`.

**"Where's the Jupyter password/token?"**
Password is `spatial`; the token is disabled. For RStudio, if prompted, it's user `rstudio` / password `rstudio`.

---

*Questions or gaps in this page? Open an issue or ping the maintainers. This wiki mirrors and expands on `docker/README.md` in the repo.*

