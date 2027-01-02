---
title: "The Recycler: In-Transit Machine Learning on High-Fidelity Data from Simulation Campaigns as an Optimized Approach for Building Frontier Models"
authors: "Nikhil Rao, Mark Berrill, Ankush Checkervarty, Alexander Debus, Greg Eisenhauer, Ana Gainaru, et al."
venue: "Accepted at IPDPS 2027"
date: 2027-06-02
link: "https://arxiv.org/abs/2611.31434"
link_label: "arXiv preprint"
image: /assets/images/papers/highlight-ipdps27.png
image_alt: "Masked ViT autoencoder architecture: an input crop of simulation patches is partially masked, encoded, compressed to a latent representation, decoded, and reconstructed."
image_width: 450
collection: highlighted_publications
keywords: Data streaming, Surrogate model training, Plasma simulations, Continual learning
---

This paper studies how to train a latent surrogate model of plasma dynamics while streaming high-fidelity field data in real time from multiple PIConGPU laser wakefield acceleration (LWFA) simulations running in parallel, instead of reading it back from files. 
Since storing all of that data at full resolution isn't feasible, each training batch is augmented with samples drawn from a long-term-storage buffer holding data from previous simulation runs, kept at a lower resolution to limit storage costs. 
Mixing the live streamed samples with this recycled historical data lets the model keep learning from past runs without catastrophic forgetting, while training on far more data than could ever be kept on disk at full fidelity.

<i>Other papers related to this topic</i>:
- AI-coupled HPC workflow applications, middleware and performance.
W Brewer, A Gainaru, et al.
[2026 ACM Computing Surveys] <a href="https://doi.org/10.1145/3844499">Link</a>
- HPC I/O innovations in the exascale era.
G Eisenhauer, N Podhorszki, A Gainaru et al.
[2025 Journal of High Performance Computing Applications] <a href="https://doi.org/10.1177/10943420251330446">Link</a>
- Enabling Command-and-Control in Advanced In Situ Workflows.
K Mehta, E Suchyta, F Suter, A Gainaru, et al.
[2025 Workshop Proceedings of the 54th International Conference on Parallel Processing] <a href="https://doi.org/10.1145/3750720.3757296">Link</a>

