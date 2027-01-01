# Awesome-Container-Registry-Integration

## Top Container Registry Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on OCI Artifact Storage, Image Distribution, Vulnerability Scanning, Cosign Signing & Registry Mirroring*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Container Registry Integration**. These tools store, distribute, mirror, sign, scan, and synchronize OCI container images, Helm charts, WebAssembly modules, and SBOM artifacts across CI/CD pipelines and Kubernetes clusters.

**Examples** include Elastic Container Registry Integrations, Docker Hub, JFrog Artifactory, Sonatype Nexus, GitHub Container Registry, GitLab Container Registry, AWS ECR, Google Artifact Registry, Azure Container Registry, and Quay.io (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cloud-native OCI registries, P2P image distribution, cryptographic artifact signing, and registry replication — ideal for DevOps engineers, platform teams, and SREs building secure, air-gapped, or multi-cloud container supply chains.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Container Registry Integrations](https://elastic.co)**  
  Observability and security integrations within Elastic Agent and Elastic Cloud that ingest container registry audit logs, image metadata, and vulnerability telemetry.

- **[Docker Hub](https://docker.com)**  
  Industry-standard cloud-hosted container registry providing official base images, automated builds, vulnerability scanning (Docker Scout), and team access controls.

- **[JFrog Artifactory](https://jfrog.com)**  
  Universal enterprise artifact and container registry platform supporting Docker, OCI, Helm, and binary packages with Xray security scanning and multi-site replication.

- **[Sonatype Nexus Repository](https://sonatype.com)**  
  Enterprise repository manager supporting private Docker/OCI registries, proxy caching, software supply chain firewall policies, and SBOM governance.

- **[GitHub Container Registry (GHCR)](https://github.com)**  
  Native container and OCI artifact registry integrated into GitHub Packages with granular repository permissions, Actions CI/CD integration, and attestation support.

- **[GitLab Container Registry](https://gitlab.com)**  
  Built-in secure private container registry integrated with GitLab CI/CD pipelines, automated cleanup policies, and dependency proxy caching.

- **[Amazon Elastic Container Registry (AWS ECR)](https://amazon.com)**  
  Fully managed AWS OCI container registry featuring IAM authentication, cross-region replication, pull-through cache rules, and Amazon Inspector scanning.

- **[Google Artifact Registry](https://google.com)**  
  Unified Google Cloud artifact management service for Docker images, Helm charts, and language packages with binary authorization and vulnerability scanning.

- **[Azure Container Registry (ACR)](https://microsoft.com)**  
  Managed OCI registry service on Microsoft Azure offering geo-replication, ACR Tasks automated builds, and Microsoft Defender container scanning.

- **[Red Hat Quay.io](https://quay.io)**  
  Cloud-hosted container registry featuring continuous Clair security vulnerability scanning, automated image builds, geo-replication, and time-machine rollbacks.

## Open-Source GitHub Projects

- **[Harbor](https://github.com)**  
  CNCF-graduated open-source trusted cloud-native registry project storing, signing, and scanning OCI artifacts with RBAC, multi-registry replication, and web UI.

- **[CNCF Distribution (Docker Registry)](https://github.com)**  
  Foundational open-source OCI Distribution Specification implementation powering Docker Hub and self-hosted private container registries worldwide.

- **[Project Zot](https://github.com)**  
  Vendor-neutral, OCI-native open-source container image and artifact registry written in Go with built-in Trivy scanning, Cosign verification, and sync extensions.

- **[Project Quay](https://github.com)**  
  Enterprise-grade open-source container registry platform (upstream of Red Hat Quay.io) featuring Clair vulnerability analysis, build triggers, and geo-replication.

- **[Dragonfly](https://github.com)**  
  CNCF-incubating open-source P2P-based intelligent image and file distribution system accelerating container image pulls across massive Kubernetes clusters.

- **[Kraken](https://github.com)**  
  Open-source P2P-powered Docker registry developed by Uber designed for high-scale image distribution and fast replication across hybrid cloud environments.

- **[Spegel](https://github.com)**  
  Stateless open-source cluster-local OCI registry mirror that enables Kubernetes nodes to share already-pulled container image layers directly over P2P.

- **[ORAS (OCI Registry As Storage)](https://github.com)**  
  CNCF open-source CLI and client libraries for pushing, pulling, and managing arbitrary artifacts (Helm charts, SBOMs, Wasm, AI models) in OCI-compliant registries.

- **[Skopeo](https://github.com)**  
  Essential open-source command-line utility for inspecting, copying, signing, and syncing container images between registries without requiring a local Docker daemon.

- **[Crane (go-containerregistry)](https://github.com)**  
  Fast, lightweight open-source Go CLI and library by Google for manipulating, mutating, copying, and rebasing remote container images directly in registries.

- **[Regclient (regctl / regsync / regbot)](https://github.com)**  
  Suite of open-source Docker and OCI registry tools for automated multi-registry mirroring (`regsync`), garbage collection (`regbot`), and manifest inspection.

- **[Cosign (Sigstore)](https://github.com)**  
  Industry-standard open-source tool for cryptographically signing, verifying, and storing OCI container image signatures and SBOM attestations inside registries.

- **[Trivy](https://github.com)**  
  Comprehensive open-source vulnerability and misconfiguration scanner integrating directly with container registries and CI/CD pipelines to audit images before deployment.

- **[Clair](https://github.com)**  
  Open-source static vulnerability analysis engine designed for deep container image layer inspection inside registries like Harbor and Quay.

- **[Trow](https://github.com)**  
  Lightweight, fast open-source container registry and image validation admission controller written in Rust for Kubernetes clusters.

- **[Docker Registry UI (Joxit)](https://github.com)**  
  Clean, simple open-source web user interface for browsing repositories, tags, manifests, and deleting images in standard CNCF Distribution registries.

- **[Gitea / Forgejo Container Registry](https://github.com)**  
  Lightweight self-hosted open-source Git forge with a built-in OCI container and Helm package registry tightly coupled with CI/CD Actions.

- **[Pulp Container](https://github.com)**  
  Open-source plugin for the Pulp platform enabling organizations to mirror, curate, version, and host private OCI container registries on-premises.

### Additional Strong Open-Source Options

- **[Nexus Repository OSS](https://github.com)** for open-source multi-format artifact hosting supporting Docker registries alongside Maven, npm, and PyPI.
- **[Kyverno](https://github.com)** for Kubernetes policy enforcement verifying Cosign image signatures and restricting untrusted container registries at admission time.
- **[Image Puller / Kube-fledged](https://github.com)** for pre-caching critical container images directly onto Kubernetes worker nodes to eliminate cold-start pull delays.
- **[Buildah](https://github.com)** for daemonless OCI image building and direct pushing to container registries in rootless CI runners.
- Many community **Harbor + Trivy + Cosign Helm charts** and **air-gapped OCI registry sync scripts** for regulated environments.

**Frameworks for building custom systems**: Combine **Harbor** or **Project Zot** (self-hosted OCI registry) with **Trivy** (vulnerability scanning), **Cosign** (supply-chain signing), **Dragonfly / Spegel** (P2P cluster distribution), and **Skopeo / Regsync** (cross-registry mirroring) for a secure, end-to-end open-source container registry stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Container registries store executable workloads and sensitive proprietary source layers; always enforce TLS encryption, fine-grained RBAC, immutable image tags, and cryptographic signature verification (Cosign/Notary) before deploying images to production.
- Public cloud registries impose API pull rate limits and cross-region network egress fees; deploy local pull-through cache mirrors or P2P distribution tools (such as Dragonfly or Spegel) to prevent rate-limit outages during cluster scale-outs.

---

**Made for DevOps engineers, platform teams, SREs, and open-source builders.**  

