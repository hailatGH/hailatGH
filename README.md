# Hi, I'm Michael 👋

DevOps Engineer at [Idempotent](https://idempotent.ch), working remotely from Addis Ababa.

My day-to-day is infrastructure: take a bare server, end up with a production platform. At Idempotent — a Swiss infrastructure company — we build and run [Dixence](https://dixence.dev) — a software cloud that deploys end-to-end encrypted on the infrastructure clients choose, with quantum-resistant encryption and no lock-in.[^dixence] Behind that runs a fleet of RKE2 clusters across Infomaniak, Exoscale and Hetzner Cloud that I provision, upgrade and keep boring for clients like Cheel, Ketl, Eclara and Valbilon.

The stack is Terraform on OpenStack and AKS, CNPG and CSI for storage, Cilium, Falco, Teleport and GitLab CI for security and delivery. Multi-cloud means multi-failure-mode: you learn quickly that the same incident on different providers rarely looks the same, and that the runbook you wrote three months ago is usually wrong in exactly the right places.[^oncall]

Outside client work I maintain [opsloom](https://github.com/hailatGH/opsloom), a DevOps CLI toolbox I started in Python and am rewriting in Rust, and [k8s-exo-vol-scaler](https://github.com/hailatGH/k8s-exo-vol-scaler), a Kubernetes volume autoscaler for Exoscale.

## Footnotes

[^dixence]: Dixence runs on datacenters in Geneva, Zurich and Strasbourg, or on your own servers. Workloads and manifests stay in open formats — you can extend, change or leave whenever you choose.

[^oncall]: On-call is the fastest feedback loop in infrastructure engineering. Every alert you get once is a gap in your design; every alert you stop getting is a gap you closed.
