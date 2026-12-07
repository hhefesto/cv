---
pagetitle: "Daniel Herrera — Cover letter, NVIDIA JR2029346"
---

# Daniel Alberto Herrera-Rendon

**Senior Software Engineer · Nix Packaging & Release Automation · Reproducible Infrastructure**

[hhefesto@rdataa.com](mailto:hhefesto@rdataa.com) · [hhefesto.dev](https://hhefesto.dev) · [GitHub](https://github.com/hhefesto) · [LinkedIn](https://www.linkedin.com/in/hhefesto/)

Denver, Colorado · U.S. citizen · No visa sponsorship required

## Senior Software Engineer, Nix Packaging and Release Automation · JR2029346

::: letter

Dear Kitmaker team,

I am applying for the Senior Software Engineer, Nix Packaging and Release Automation role (JR2029346). Rather than describe how I would do the job, I built a small version of it. [cuda-release-lab](https://cuda-release-lab.hhefesto.dev) takes CUDA 13.4.3 and 13.5.0 from your redist manifests to a signed Nix binary cache, and its source is public at [github.com/hhefesto/cuda-release-lab](https://github.com/hhefesto/cuda-release-lab).

It runs on nine local NixOS VMs, as one NixOS test. A watcher sees a new release and generates the pins from the manifest. Two builders build the toolkit and must agree byte for byte; the sample compiles with the new nvcc, and only then does the channel move. The cache signs what passed, and a client installs it from the cache and compiles a kernel with it. Eight drills make the pipeline fail on purpose, among them a tampered tarball, a driver too old, an unsigned path, a bad release rolled back and a lost repository restored from backup. Each prints a diagnostic that names its cause. The driver rules (minor-version compatibility, each release's own driver branch) are a function with laws, and I then watched them hold on two GPUs. Every decision the pipeline makes is stated as a law and machine-checked: 73 laws, proved.

That is how I work: I turn a recurring task or a failure into a tool, and into a test that can fail. Twelve years of engineering stand behind it. At RDATA, where I am CTO, I run the NixOS infrastructure, automated deployments and backups. At FPComplete I modernized Simspace's Nix infrastructure with flakes, haskell.nix and a binary cache. At Tontine Trust I built the deploy-rs pipeline across development, staging and production. Upstream, my work is merged in Ekala's corepkgs and haskell-pkgs and in stack2cabal, and I have been a core developer of Telomare since 2020, where I keep its Nix builds, CI and cache.

Your posting asks about agentic engineering workflows. I built the lab with mugen, an AI agent harness I wrote in Bend after Victor Taelin's UniiChat, and held it to gates an agent cannot argue with: proofs rechecked by a verified kernel, a must-fail test for every gate, and a deck in which every claim names its kind and its source.

Slide 2 of the deck sets your posting, line by line, against the lab, and slide 17 sets it against my record. I would be glad to walk you through it.

Daniel Herrera

:::

<!-- For the parser this file is uploaded to: with the wider letter spacing
     of the CV's headings and footer, a PDF's text comes out as "T ECHNICAL
     SKILLS" and "EDUCAT ION" (pdftotext); with this it comes out whole. -->
<style>h2 { letter-spacing: 0.3pt; } @page { @bottom-left { letter-spacing: 0; } }</style>
