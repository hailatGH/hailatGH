# Hi, I'm Hailat 👋

I love building systems that stay up, scale quietly, and page you less.

At [Idempotent](https://idempotent.ch), I work as a DevOps Engineer building and running [Dixence](https://dixence.dev) — a software cloud that runs end-to-end encrypted on the infrastructure clients choose, with quantum-resistant encryption and no lock-in.[^dixence] My work spans the full stack: provisioning bare servers into running platforms, managing RKE2 cluster lifecycles across Infomaniak, Exoscale and Hetzner Cloud, and keeping everything observable enough that alerts arrive before clients notice.

I've built the infrastructure for a growing portfolio of clients — Cheel, Ketl, Eclara, Valbilon and others — using Terraform for AKS and OpenStack, cloud-native storage with CNPG and CSI drivers, and security tooling with Cilium, Falco, Teleport and GitLab CI. The lesson from running production clusters across multiple clouds is the same every time: resilience is designed in, not bolted on.[^sre]

I'm also building [opsloom](https://github.com/hailatGH/opsloom), a unified DevOps CLI toolbox being rewritten in Rust, and [k8s-exo-vol-scaler](https://github.com/hailatGH/k8s-exo-vol-scaler), a Kubernetes volume autoscaler for Exoscale. As infrastructure tooling matures and agents automate the routine, I focus on what stays hard: closed feedback loops, upgrade safety, and the gap between what monitoring shows and what actually breaks.

## Footnotes

[^dixence]: Dixence runs on datacenters in Geneva, Zurich and Strasbourg, or on your own servers. Capacity is prepaid, workloads and manifests stay in open formats, and you can leave whenever you choose.

[^sre]: Managing clusters across multiple cloud providers teaches you blast radius and recovery time the hard way — every incident is a free architecture review.
