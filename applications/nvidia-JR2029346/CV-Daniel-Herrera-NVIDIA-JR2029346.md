# Daniel Alberto Herrera-Rendon

**Senior Software Engineer · Nix Packaging & Release Automation · Reproducible Infrastructure**

[hhefesto@rdataa.com](mailto:hhefesto@rdataa.com) · [hhefesto.dev](https://hhefesto.dev) · [GitHub](https://github.com/hhefesto) · [LinkedIn](https://www.linkedin.com/in/hhefesto/)

Denver, Colorado · Open to fully remote U.S. roles  
U.S. and Mexican citizen · No U.S. visa sponsorship required · Native English and Spanish

## Summary

Software engineer with twelve years across backend engineering, DevOps and release automation. Specialize in reproducible infrastructure with Nix and NixOS, from packages and binary caches to CI/CD and deployment, in production at RDATA and for the clients of FPComplete and Tontine Trust, and upstream in Ekala's package sets and Telomare. For this role I built cuda-release-lab: CUDA releases from NVIDIA's redist manifests to a signed Nix binary cache, every release decision a function whose laws are proved.

## Built for This Role

**cuda-release-lab — a CUDA Release Pipeline in Nix**  
*December 2026* · [Deck](https://cuda-release-lab.hhefesto.dev) · [Code](https://github.com/hhefesto/cuda-release-lab)

- Packaged the CUDA Toolkit 13.4.3 and 13.5.0 (nvcc, cudart, crt, nvvm, cccl, cuobjdump) from NVIDIA's redist manifests: tarballs fixed by sha256, ELF files patched to the Nix store, nvcc wrapped with its host compiler; three builds of each release gave one NAR hash.
- Automated the release from discovery to delivery on nine local NixOS VMs, as one NixOS test: a watcher diffs the new manifest and generates the pins, two builders must agree, a binary cache signs the result (S3, static files or harmonia behind one address, each tested), and a client installs it from the cache and compiles a kernel with nvcc.
- Wrote CUDA driver and runtime compatibility as a function with laws (minor-version compatibility, each release's own driver branch, read from NVIDIA's manifests), then confirmed it on two GPUs: one driver ran 13.4 in full and 13.5 only as minor, the other refused both.
- Drilled eight failures (a tampered tarball, a driver too old, builders that disagree, an unsigned path, a bad release rolled back, a restore refused over live data, a lost forge restored, a cache outage alerting), each with a diagnostic that names its cause; every gate has a test that makes it fail.
- Runs like production: Prometheus, Alertmanager and Grafana on every VM, restic backups restored and compared on every run, a runbook section for every alert. The pipeline's 73 laws are proved in Bend and rechecked by a Lean-verified kernel.

## Professional Experience

**CTO — RDATA S de RL MI · [xpsoasis.org](https://xpsoasis.org)**  
*2016–Present*

- Maintain NixOS infrastructure, automated deployments, PostgreSQL, and backups; trained and mentored developers in Haskell.
- Migrated XPSOasis from PHP to Haskell/Yesod; developing its Servant/Reflex successor with shared API types and desktop compatibility.
- Ported AAnalyzer to Linux and the web; collaborate with Los Alamos National Laboratory on AI-assisted X-ray photoelectron spectroscopy (XPS) fitting.

**Senior DevOps & Haskell Developer — Tontine Trust**  
*April–August 2025*

- Built and maintained a deploy-rs deployment pipeline across Rumble and OVH for development, staging, and production environments.
- Managed PostgreSQL migrations and Cachix build caching; integrated OVH Object Storage (S3) through Amazonka.

**Senior Haskell Developer — FPComplete**  
*July 2022–May 2023*

- Held site reliability engineering responsibilities for client Simspace, maintaining and modernizing its Nix infrastructure.
- Introduced Nix flakes, updated haskell.nix, and configured Cachix binary caching.

**Software Engineering Intern — Microsoft · Redmond, Washington**  
*Summer 2016*

- Built an Excel add-in with a Scratch-inspired macro recorder, delivered as part of an internal productivity initiative.

**Earlier roles**  
*2014–2016*

- Co-Founder & Developer, Slice (2015–2016): a REST API in Clojure; production Linux servers with PostgreSQL, Tomcat, and nginx. Software Developer, Blue Messaging (2015): Java parsers for natural-language numbers and dates.
- CTO & Innovation Coordinator, Red Wolf (2014–2015): backend API, database, and AWS EC2 hosting; technical interviews to grow the team.

## Open Source & Upstream Work

**Upstream Contributions to Nix Projects**  
*2022–Present*

- Ekala (a Nix package set): added GHC 9.10.3's binary distribution to corepkgs and fixed its musl build ([#178](https://github.com/ekala-project/corepkgs/pull/178), [#180](https://github.com/ekala-project/corepkgs/pull/180)); built haskell-language-server's closure in haskell-pkgs ([#4](https://github.com/ekala-project/haskell-pkgs/pull/4)). All merged, 2026.
- Also merged: a Nix flake on haskell.nix for [stack2cabal](https://github.com/hasufell/stack2cabal/pull/43), a lock-file fix for HVM1's Nix build ([#101](https://github.com/HigherOrderCO/HVM1/pull/101)), and a fix to Bend's CLI ([#2122](https://github.com/bendlang/bend/pull/2122)).

**Core Language Developer — [Stand-In Language / Telomare](https://github.com/Stand-In-Language/stand-in-language)**  
*January 2020–Present*

- Maintain its Nix builds (ekapkgs), GitHub Actions CI, and Cachix caching; over 100 merged pull requests; mentored two Haskell contributors.
- Develop Telomare's Haskell compiler, evaluators, and language server; accelerated the tic-tac-toe compilation benchmark from approximately 122 to 14 seconds (8.7×).

**ana — Language Modeling, Formal Methods & GPU Training**  
*2025–Present* · [Site](https://ana.hhefesto.dev) · [Code](https://github.com/hhefesto/ana)

- Built a CUDA/cuBLAS training backend for a 115-million-parameter language model whose specification is theorems Bend checks; deployed prebuilt Nix closures to rented GPUs to avoid compiling on paid time.
- Built resumable training pipelines with dataset and tokenizer identity checks; outputs and gradients are checked across implementations.

**Agentic Engineering & Bend Tools**  
*2026* · [mugen](https://github.com/hhefesto/mugen) · [bendbis](https://bendbis.hhefesto.dev) · [bend-frp](https://github.com/hhefesto/bend-frp)

- mugen: an AI agent harness in Bend 2, after Victor Taelin's UniiChat (tools, subagents, goals, a memory as a tree of summaries). cuda-release-lab was built with it, under gates an agent cannot argue with: proofs, must-fail tests, sourced claims.
- bendbis and Telomare-from-its-laws: a model builds an implementation from laws alone; proofs and hidden tests judge it.

## Technical Skills

- **Nix:** the Nix language, nixpkgs packaging (stdenv derivations, fixed-output fetches, autoPatchelf), flakes, flake-parts, NixOS modules and tests, remote builders, binary caches (Cachix, harmonia, S3), haskell.nix, deploy-rs, agenix, home-manager.
- **Release & operations:** GitHub Actions, Prometheus, Alertmanager, Grafana, restic, nginx, PostgreSQL; Hetzner, OVH, GCE, AWS.
- **GPU:** CUDA Toolkit packaging (nvcc, cudart, NVRTC), driver/runtime compatibility, cuBLAS.
- **Languages:** Haskell, Bend, Nix, shell, C/C++, PureScript, Agda; additional experience with Clojure, Java, SQL, and PHP.

## Education & Honors

**Instituto Tecnológico Autónomo de México (ITAM) — Mexico City**

- Undergraduate studies in Computer Engineering, Applied Mathematics and Economics.
- Third place, Concurso Interuniversitario Iberoamericano de Matemáticas, 2013; honorable mention, Mexican National Mathematics Olympiad; three ACM-ICPC regional rounds.

<!-- For the parser this file is uploaded to: with the wider letter spacing
     of the CV's headings and footer, a PDF's text comes out as "T ECHNICAL
     SKILLS" and "EDUCAT ION" (pdftotext); with this it comes out whole. -->
<style>h2 { letter-spacing: 0.5pt; } @page { @bottom-left { letter-spacing: 0; } }</style>
