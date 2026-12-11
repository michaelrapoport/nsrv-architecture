# nsrv-architecture

**Formal technical whitepaper: *Neuro-Symbolic Recursive Verification (NSRV) Architecture: Formal Proof-DAG Structural Divergence Attention-Masking and Shared Paged-KV-Cache Pruning*.**

[![HTML5](https://img.shields.io/badge/Format-HTML5%20Whitepaper-1a2a6c?style=flat-square)](https://michaelrapoport.github.io/nsrv-architecture/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![Sponsor](https://img.shields.io/badge/Sponsor-Michael%20Rapoport-ea4aaa?style=flat-square&logo=github)](https://github.com/sponsors/michaelrapoport)

Live whitepaper: **[https://michaelrapoport.github.io/nsrv-architecture/](https://michaelrapoport.github.io/nsrv-architecture/)**  
Also indexed in: **[My-AI-Related-Whitepapers](https://michaelrapoport.github.io/My-AI-Related-Whitepapers/)**

`nsrv-architecture` presents the **Neuro-Symbolic Recursive Verification (NSRV)** architecture for 70B+ automated formal theorem proving and hardware/software equivalence verification (Lean 4, Coq, Isabelle, RTL) under deep MCTS search budgets. The repository ships a self-contained HTML5 publication ([`index.html`](index.html)) with MathJax 3 equations and five vector SVG engineering diagrams, alongside a full Markdown edition ([`WHITEPAPER.md`](WHITEPAPER.md)).

## What Makes It Different

- **DAG-Indexed Copy-on-Write Paged-KV Sharing:** Binds every verified Proof-DAG node 1-to-1 to $16$-token ($5.00\text{ MiB}$) physical GPU HBM3 KV pages, eliminating prefix re-prefilling across concurrent MCTS rollouts.
- **Formal AST Structural Divergence Attribution:** Compares kernel elaboration failure AST subtrees against target open sub-goal ASTs to compute token-span divergence scores $\delta_j \in [0, 1]$ mapped directly to cached ancestor KV tokens.
- **Block-Sparse Fused Attention & Failure-Trie Logit Masking:** Combines tile-level hard-mask page skipping ($M_{\text{div}} = +\infty$), graded premise-suppression bias ($-\lambda_{\text{div}}\mathbf{M}_{\text{div}}$, $\lambda_{\text{div}} \in [2.0, 8.0]$), and per-node prefix-trie vocabulary masking ($\mathcal{L}_{\text{ban}} = -\infty$).
- **Zero-Dependency Vector Publication:** Includes five scalable inline SVG schematics and benchmark plots plus print-ready `@media print` styling.

## Key Benchmark & Memory Scaling Results (70B GQA FP16)

| Metric | Baseline (Append-Error / Unshared) | NSRV Architecture | Delta |
|---|---:|---:|---:|
| Active HBM3 KV Footprint ($N=1,000$) | 127.0 GiB / 97.7 GiB (OOM >80G) | **12.46 GiB** | **-90.2% / -87.2%** |
| Per-Token HBM Read Bandwidth | 600.0 MiB/tok | **280.0 MiB/tok** | **2.14&times; speedup** |
| Invalid Premise Attention Mass | 52.3% | **1.22%** ($\lambda_{\text{div}} = 5.0$) | **-97.7% relative** |
| Modeled Solve Rate ($N=500$ / $N=1,000$) | 52.4% / 64.4% | **76.2% / 83.3%** | **+23.8 / +18.9 pp** |

## Repository Contents

- [`index.html`](index.html) — Self-contained formal HTML5 whitepaper with sticky TOC, MathJax 3 equations, Table 1, and Figures 1–5 (inline vector SVGs).
- [`WHITEPAPER.md`](WHITEPAPER.md) — Markdown + LaTeX edition of the complete specification for reading directly on GitHub.
- [`LICENSE`](LICENSE) — MIT License.

## Quick Start

Browse the live publication via GitHub Pages or open `index.html` locally:

```bash
git clone https://github.com/michaelrapoport/nsrv-architecture.git
cd nsrv-architecture
python -m http.server 8000
```

Then visit `http://localhost:8000` in any modern web browser.

## Support

- **GitHub Sponsors:** https://github.com/sponsors/michaelrapoport
- **Buy Me a Coffee:** https://www.buymeacoffee.com/michaelrapoport
- **Ko-fi:** https://ko-fi.com/michaelrapoport

## Author & License

- **Author:** **Michael Rapoport** — Polaritronics LLC · michaelrapoport@gmail.com · https://github.com/michaelrapoport
- **License:** MIT License — see [LICENSE](LICENSE)
