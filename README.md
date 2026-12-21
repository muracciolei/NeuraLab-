# NeuralLab

**Browser AI research laboratory** — a static, privacy-first Progressive Web App where every experiment runs locally in your browser using WebAssembly, Web Workers, WebGPU and WebLLM. No backend, no accounts, no cloud compute.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-muracciolei.github.io%2FNeuraLab--2dd4bf?style=flat-square&logo=github&logoColor=white)](https://muracciolei.github.io/NeuraLab-/)
[![Repository](https://img.shields.io/badge/GitHub-muracciolei%2FNeuraLab--181717?style=flat-square&logo=github&logoColor=white)](https://github.com/muracciolei/NeuraLab-)
[![React 19](https://img.shields.io/badge/React-19-38bdf8?style=flat-square&logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)](https://vite.dev/)
[![WebAssembly](https://img.shields.io/badge/WebAssembly-654ff0?style=flat-square&logo=webassembly&logoColor=white)](https://webassembly.org/)
![WebGPU](https://img.shields.io/badge/WebGPU-compute%20%2B%20LLM-0f172a?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-offline%20shell-5a0fc8?style=flat-square)

**Live demo (GitHub Pages):** <https://muracciolei.github.io/NeuraLab-/>  
**Original deployment:** <https://neuralab-h3ozv7.freebuff.site/>

---

## Overview

NeuralLab turns the browser tab into a small AI research lab. It bundles four runnable experiments plus a research dashboard and a methodology reference, all shipped as a fully static site:

- **Machine learning in WebAssembly** — a complete supervised-learning loop, from dataset generation to held-out evaluation.
- **Local LLM evaluation** — open-weight language models loaded with WebLLM and scored by deterministic checkers, without prompts or outputs ever leaving the device.
- **Classical reinforcement learning** — tabular Q-learning on a stochastic GridWorld, trained in a Web Worker.
- **Parallel computing benchmarks** — the same Monte Carlo π workload executed sequentially, in Web Workers and on the GPU via a WebGPU compute shader.

Every number shown in the interface is either measured by real code running in the current browser session or explicitly labelled as an estimate or as theory. Nothing is simulated, mocked or pre-filled with placeholder results.

The interface is available in **English** and **German** (switchable from the sidebar on desktop or the top bar on mobile).

---

## Experiments

| # | Experiment | What it does | Compute path |
|---|------------|--------------|--------------|
| 01 | **ML Baseline** | Logistic regression vs. a small 2 → H → 1 MLP on a reproducible Two-Moons dataset. Reports train / validation / test metrics, confusion matrices, learning curves and timings. | AssemblyScript → WebAssembly |
| 02 | **LLM Evaluation** | Loads an open-weight model (SmolLM2 360M/1.7B, Qwen2.5 0.5B/1.5B, Llama 3.2 1B/3B Instruct) and runs 17 fixed prompts in six categories, scored by code. | WebLLM on WebGPU |
| 03 | **Reinforcement Learning** | Tabular Q-learning on an 8×8 GridWorld with walls, traps and stochastic slips. Compares the trained greedy policy with a random policy and visualises the learned policy and value function. | Web Worker + WebAssembly |
| 04 | **Parallel Lab** | One Monte Carlo π workload across sequential JavaScript, sequential WebAssembly, a Web Worker pool (JS or WASM per worker) and a WebGPU compute shader (WGSL). Reports time, throughput, speedup and correctness checks. | JS, WASM, Web Workers, WebGPU |

### 01 · ML Baseline

- Generates a seeded Two-Moons dataset (default 1,200 samples, configurable noise and train/validation/test split) with a deterministic PRNG.
- Trains logistic regression (full-batch gradient descent) and a one-hidden-layer MLP (mini-batch SGD with momentum) inside the WASM kernel.
- Parameters such as epochs, learning rate, L2 regularisation, hidden units, batch size and momentum are passed straight to the kernel; the same seed reproduces the same dataset, initialisation and mini-batch order.
- The gap between the linear baseline and the MLP is an empirical result on synthetic data, not a general claim about model families.

### 02 · LLM Evaluation

- Loads curated open-weight models from the WebLLM prebuilt catalogue. The model runs entirely on the local GPU through WebGPU; model weights are downloaded on first use and cached by the browser.
- Runs **17 deterministic benchmark items** in six categories: logical reasoning, mathematical reasoning, instruction following, English comprehension, German comprehension and structured JSON.
- Every item has one expected answer and a deterministic checker (multiple-choice letter extraction, numeric comparison with tolerance, format constraints, JSON parsing and schema validation).
- Repeats and temperature are configurable. Consistency is reported separately from accuracy: exact-match rate across repeated responses and mean Jaccard similarity of word sets.
- Models load as their `q4f16_1` variant when the GPU can compile fp16 WGSL shaders; otherwise the `q4f32_1` variant of the same model is used and recorded in the run.
- Not measured: writing style, helpfulness, open-ended factuality, safety or reasoning depth beyond the expected answer.

### 03 · Reinforcement Learning

- Tabular Q-learning in an 8×8 GridWorld with a start cell, a goal, traps, walls and a slip probability that makes transitions stochastic.
- Training runs in a Web Worker on top of the shared WASM module; the UI shows reward per episode, a moving average, episode length, the learned greedy policy and state values `V(s) = max Q(s, a)`.
- The trained greedy policy is evaluated against an untrained random policy on the same dynamics.
- This is classical tabular RL — not LLM reinforcement learning, RLHF or policy-gradient training of a neural network.

### 04 · Parallel Lab

- All backends compute the same Monte Carlo π estimate from the same sample set and seed: sequential JavaScript, sequential WebAssembly, a pool of Web Workers (JavaScript or WASM per worker) and a WebGPU compute shader written in WGSL.
- Reports wall time, throughput, speedup versus the sequential JavaScript baseline, the π estimate and the absolute error; verifies that every backend produces identical inside-circle counts.
- Worker pool, WASM modules and the GPU pipeline are created and warmed up before timing; reported times are compute-phase wall time.
- It measures data-parallel throughput on one CPU and one GPU adapter. It is not multi-GPU or distributed training, and it does not claim to be.

---

## Research dashboard and methodology

- **Research dashboard** — browser capabilities (WebGPU adapter and features, WebAssembly feature detection), CPU and memory, storage quota and PWA state, language-model status, saved run history and cross-run comparisons.
- **Methodology page** — scoring rules for the LLM benchmark, provenance policy, reproducibility record, PWA/offline behaviour and the platform's limitations and non-goals.
- **Run history** — every run stores its configuration, results and execution-environment snapshot in IndexedDB on the device. Saved runs can be reloaded for inspection and exported as **JSON** (full record) or **CSV** (flat tables with UTF-8 BOM for spreadsheet tools).
- **Reproducibility** — explicit seeds everywhere (mulberry32 in WASM/JS, splitmix32 for π, sampling seeds for WebLLM), hyperparameters stored exactly as passed to the kernels, and the environment (browser, logical cores, device memory, WASM features, WebGPU availability, adapter, app version, timestamp) recorded with every run. Identical seeds reproduce identical ML and RL results in the same WASM build; LLM outputs may still vary across GPU drivers and browser versions.

### Data provenance labels

| Label | Meaning |
|-------|---------|
| **Measured** | Recorded from a real execution in this browser: timings, losses, accuracies, token counts, generated text, RNG-based estimates. |
| **Estimated** | Derived from measurements with a stated formula or approximation (for example CPU utilisation estimates or GPU memory requirements reported by WebLLM). |
| **Theory** | Definitions, hypotheses, formulas and explanations. Clearly marked and containing no experimental numbers. |

---

## Architecture

NeuralLab is a static Progressive Web App. It needs no backend: all computation, storage and inference happen in the browser.

- **Single-page app** built with React 19, TypeScript and Vite, with hash-based navigation and a fully static output directory.
- **WebAssembly kernels** — classification training, Q-learning and Monte Carlo π are written in AssemblyScript and compiled ahead of time into one WebAssembly module: `wasm/neurallab.wasm`.
- **Web Workers** — Q-learning training and parallel Monte Carlo batches run off the main thread; the worker code loads the same WASM module.
- **WebGPU** — powers the compute-shader π backend and, through WebLLM, local language-model inference. Feature detection disables these paths gracefully when no compatible adapter exists.
- **WebLLM** — runs open-weight LLMs locally in the browser; model libraries and weights come from the WebLLM catalogue (Hugging Face / MLC) on first use and are then cached by the browser.
- **IndexedDB** — stores run records (configuration, results, environment snapshot).
- **Service Worker (Workbox)** — precaches the application shell (HTML, JS, CSS, icons, WASM kernel) so the app and the non-LLM experiments work offline.
- **Charts** — custom SVG charts, no charting or UI framework.

### Technology stack

React 19 · TypeScript · Vite · AssemblyScript → WebAssembly · Web Workers · WebGPU (WGSL) · WebLLM 0.2.89 · IndexedDB · Service Worker (Workbox 7 via vite-plugin-pwa) · custom SVG charts.

---

## Privacy, offline use and storage

- **No backend, no accounts, no telemetry.** Experiment data never leaves the browser.
- **Model weights are not bundled.** The first load of a WebLLM model needs an internet connection and enough free storage (roughly 1–3 GB depending on the model); WebLLM then caches the files in the browser.
- **History is local** to one browser profile in IndexedDB. Clearing site data removes it, so export important runs as JSON or CSV.
- **Installable PWA** with an offline app shell. Experiments that do not need a language model keep working offline.

---

## Browser support

- Any current browser with JavaScript and WebAssembly can run the app; the ML, RL and parallel (JS/WASM) paths work without WebGPU.
- The **WebGPU π backend** and **WebLLM evaluation** require a current Chromium-based browser (Chrome, Edge, Opera) on a machine with a compatible GPU. When WebGPU is unavailable, those paths are disabled and the interface explains why.

---

## Repository layout

This repository hosts the static production build of NeuralLab, served with **GitHub Pages**:

```text
.
├── index.html                  # App shell (relative asset paths, works from a sub-path)
├── favicon.svg
├── manifest.webmanifest        # PWA manifest
├── sw.js                       # Workbox service worker (precached app shell)
├── workbox-835c8c05.js         # Workbox runtime loaded by sw.js
├── .nojekyll                   # Tells GitHub Pages to serve the files as-is
├── assets/
│   ├── index-*.js              # Application bundle (React UI, experiments, GitHub button)
│   ├── index-*.css             # Application styles
│   ├── rl.worker-*.js          # Web Worker: Q-learning training
│   ├── compute.worker-*.js     # Web Worker: Monte Carlo π batches
│   ├── lib-*.js                # WebLLM engine (lazy-loaded when a model is used)
│   └── workbox-window*.js      # Service-worker registration helper
├── wasm/
│   └── neurallab.wasm          # AssemblyScript kernels (ML training, Q-learning, Monte Carlo π)
├── icons/                      # PWA / touch icons
├── .github/workflows/
│   └── deploy.yml              # GitHub Actions workflow: publishes the site to the gh-pages branch
└── README.md
```

### GitHub button

The deployed app adds one small feature on top of the original build: a **“View on GitHub”** button that links to <https://github.com/muracciolei/NeuraLab->.

- **Desktop:** full-width button at the top of the sidebar footer, above the language switcher.
- **Mobile / narrow screens:** compact GitHub icon button in the top bar, next to the EN / DE switch.
- The label is localised (English: “View on GitHub”, German: “Auf GitHub ansehen”) and the link opens in a new tab.

---

## Run it locally

Because the site is fully static and uses relative paths, any static file server works:

```bash
# from the repository root
python3 -m http.server 8000
# then open http://localhost:8000/
```

> Open the site over `http://localhost` or `https://` rather than `file://`: ES modules, Web Workers, the service worker and WebAssembly streaming instantiation require an HTTP(S) origin.

## Deployment

The site is published on **GitHub Pages** from the `gh-pages` branch, and every push to `main` updates it automatically through [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml):

1. The workflow runs on each push to `main` (it can also be started manually from the **Actions** tab).
2. [`peaceiris/actions-gh-pages`](https://github.com/peaceiris/actions-gh-pages) publishes the repository root (the static build, without `.github/` and `README.md`) to the `gh-pages` branch as a fresh single commit.
3. GitHub Pages serves that branch at <https://muracciolei.github.io/NeuraLab-/>. The included `.nojekyll` file tells Pages to serve every asset unchanged.

The Pages site is configured as **Settings → Pages → Source:** *Deploy from a branch* → branch `gh-pages`, folder `/ (root)`. Pushing a `gh-pages` branch to a public repository without a Pages site enables Pages automatically; no other setup is required.

Because everything is plain static files, the repository root of `main` can also be served directly from any static host.

All URLs in the app (assets, workers, WASM kernel, manifest, service worker scope) are relative, so the build also works from any sub-path or custom domain.

---

## Links

- **Live app (GitHub Pages):** <https://muracciolei.github.io/NeuraLab-/>
- **Repository:** <https://github.com/muracciolei/NeuraLab->
- **Original deployment:** <https://neuralab-h3ozv7.freebuff.site/>
