# Testing the ELIXIR Spatial Omics 2026 practical containers on Serve

This page is for the SciLifeLab Serve team testing the course containers for **ELIXIR Spatial Omics 2026** ahead of the course. It covers where the containers come from, how to launch each one as a Custom App, how to pull in the practical notebooks and data once it's running, and what to check while testing.

If anything here doesn't match what you see on Serve, please report it (see [Reporting issues](#reporting-issues)) rather than assuming it's expected: some of this has not been end-to-end tested on Serve yet, and specific open questions are called out below.

## 1. Background

Each practical in the course has its own Docker image, built automatically by GitHub Actions and pushed to the **GitHub Container Registry (GHCR)** whenever the `docker/` folder or a practical's environment changes. There is no manual build step: you always pull a ready-made image.

Two container flavours exist:

- **JupyterLab**: used by practicals 0–6 (6 is split into two parts), 8 and 9.
- **RStudio Server**: used by practical 7 only.

Source repo: <https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026>
Build workflow: [`.github/workflows/build_push.yml`](https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026/blob/main/.github/workflows/build_push.yml)

## 2. Where the images live

Registry: **`ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026`**

These packages are **public**: no GHCR login/PAT is needed to pull them on Serve.

Each build produces two tags per practical: a timestamped one (e.g. `practical-0-jupyter-20260924-162317`) and a rolling `...-latest` tag.

**Which tag to use:**
- **Quick/throwaway testing**: `-latest` is fine, since you just want whatever the most recent build is.
- **Anything that will actually be used for the course, or any app you're setting up to keep around**: use the specific **timestamped tag** of the build you validated, not `-latest`. `-latest` keeps moving as new builds land, so an app pinned to it can silently start running different content than what you tested. Pin the exact timestamped tag, record which one you used, and only move to a newer timestamped tag deliberately (re-testing it first).

You can see all available timestamped tags for an image by browsing the package on GitHub: <https://github.com/elixir-europe-training/ELIXIR-SCO-spatial-omics-2026/pkgs/container/elixir-sco-spatial-omics-2026>.

The table below shows the `-latest` tag for each practical: fine for quick testing, but see the tag-choice guidance right after the table before setting up anything meant to stick around.

| Practical | Type | Image (`-latest`, for quick testing) |
|---|---|---|
| 0 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-0-jupyter-latest` |
| 1 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-1-jupyter-latest` |
| 2 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-2-jupyter-latest` |
| 3 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-3-jupyter-latest` |
| 4 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-4-jupyter-latest` |
| 5 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-5-jupyter-latest` |
| 6, part 1 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-6_part1-jupyter-latest` |
| 6, part 2 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-6_part2-jupyter-latest` |
| 7 | **RStudio** | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-7-rstudio-latest` |
| 8 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-8-jupyter-latest` |
| 9 | Jupyter | `ghcr.io/elixir-europe-training/elixir-sco-spatial-omics-2026:practical-9-jupyter-latest` |

Practical 6 is split into two independent containers/apps: treat `6_part1` and `6_part2` as two separate things to launch and test.

Some of these practicals depend on the output of the previous ones, so it's ideal to run them in order.

## 3. Prerequisites

- A Serve account: <https://serve.scilifelab.se/signup/>
- Access to the `test_elixir_spatial` project on Serve

## 4. Launching a practical as a Custom App

For each practical/image you're testing:

1. In Serve, go to **My Projects → test_elixir_spatial**.
2. Open **Custom App** and click **Create**.
3. Fill in:
   - **Image**: the full `ghcr.io/...:tag` value from the table above.
   - **Port**:
     - `8888` for Jupyter containers
     - `8787` for the RStudio container (practical 7)
   - **Mount path**:
     - `/home/nbis/work` for Jupyter containers
     - `/home/rstudio/work` for the RStudio container: **note**: this differs from the currently-published `docker/README.md`, which lists `/home/nbis/work` for all containers. That's believed to be an oversight for the RStudio case (its container user is `rstudio`, not `nbis`); please confirm this mount path actually works and let us know if `/home/nbis/work` behaves differently.
   - **Hardware**: choose a generous allocation: practical 4 in particular downloads a sizeable Zenodo dataset plus a classifier model, so give it headroom on memory.
   - **Title**: anything identifying (e.g. `practical-3-test`).
   - Leave everything else blank.
4. Click **Submit** and wait for the app to sync, then **Open App**.

**Versioning gotcha**: Serve keys off the tag you entered and does **not** re-pull it automatically: if you re-launch with the same tag (whether that's `-latest` or a timestamped one) after we've pushed a new image, you'll keep running the old content until you create a new app/version to force a fresh pull. This is exactly why `-latest` isn't a good choice for anything long-lived: it gives you no auto-update benefit on Serve, only ambiguity later about which build is actually running. If you're re-testing after we've said "we pushed a fix," pull the new timestamped tag and recreate the app rather than reusing the old one.

## 5. Accessing the running app

- **Jupyter containers**: password is **`spatial`**.
- **RStudio container (practical 7)**: no login prompt: the container is configured to skip authentication entirely and drop you straight into a session as the `rstudio` user. This is expected behaviour, not a bug.

## 6. Fetching the practical notebooks and data

Every container ships with a helper script pre-installed **in the container image itself**: you do not need to download anything from GitHub separately to get the script.

- Jupyter containers: `/home/nbis/download-labs.sh` (open a Terminal from the JupyterLab launcher)
- RStudio container: `/home/rstudio/download-labs.sh` (open the RStudio **Terminal** tab, not the R console)

**Important:** the file inside the container is named with a **hyphen**: `download-labs.sh`: even though the copy of the script in the GitHub repo is named `download_labs.sh` (underscore). You must run it as `download-labs.sh`; typing `download_labs.sh` (underscore) will fail with "file not found."

Run it with no arguments for an interactive menu, or non-interactively, e.g.:

```bash
# Interactive menu: shows per-practical status, lets you pick one
bash download-labs.sh

# Download this practical's own materials directly (recommended for testing one image)
bash download-labs.sh <practical-number>
# e.g. inside the practical 3 container:
bash download-labs.sh 3

# Download everything the repo has (useful if you want to test the full course experience)
bash download-labs.sh all
```
There is no need to download all practicals in one practical and will take up a lot of space, this feature exists for testing.