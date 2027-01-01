<p align="center">
  <img src="assets/banner.svg" alt="Awesome Container Registry Integration — Curated SaaS & Open-Source OCI Registry Ecosystem" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Container-Registry-Integration/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Container-Registry-Integration?style=social" alt="GitHub stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🐳 Awesome Container Registry Integration

## 🚀 Top Container Registry & OCI Artifact Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on OCI Artifact Storage, Image Distribution, Vulnerability Scanning, Cosign Signing & Registry Mirroring*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Container Registry Integration**. These tools store, distribute, mirror, sign, scan, and synchronize OCI container images, Helm charts, WebAssembly modules, and SBOM artifacts across CI/CD pipelines and Kubernetes clusters.

**Examples** include Elastic Container Registry Integrations, Docker Hub, JFrog Artifactory, Sonatype Nexus, GitHub Container Registry, GitLab Container Registry, AWS ECR, Google Artifact Registry, Azure Container Registry, and Quay.io (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cloud-native OCI registries, P2P image distribution, cryptographic artifact signing, and registry replication — ideal for DevOps engineers, platform teams, and SREs building secure, air-gapped, or multi-cloud container supply chains.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📚 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Container Registries](#️-saas--hosted-container-registries)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global container registry and artifact management market is estimated at **$1.8B–$2.5B+ annually** (part of the broader $15B+ DevSecOps & cloud-native infrastructure market), growing at >20% CAGR driven by Kubernetes adoption and software supply-chain security mandates. The market is **moderately fragmented with strong hyperscaler gravity**: cloud providers (AWS, Google, Microsoft) dominate production workloads via native IAM/billing integration, while independent DevSecOps leaders (JFrog, Docker, GitLab, Sonatype) compete on multi-cloud portability, vulnerability scanning, and universal binary support.

## ☁️ SaaS / Hosted Container Registries

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon Elastic Container Registry (AWS ECR)](https://aws.amazon.com/ecr/)** | Fully managed AWS OCI container registry featuring IAM authentication, cross-region replication, pull-through cache rules, and Amazon Inspector scanning. | `$0.10/GB/mo` storage; `$0.09/GB` egress | `500 MB/mo` private storage for 1 year (new AWS accounts); `50 GB/mo` public | `$638B+ rev (Amazon)` |
| **[Google Artifact Registry](https://cloud.google.com/artifact-registry)** | Unified Google Cloud artifact management service for Docker images, Helm charts, and language packages with binary authorization and vulnerability scanning. | `$0.10/GB/mo` storage; `$0.12/GB` egress | `0.5 GB/mo` storage free forever | `$350B+ rev (Alphabet)` |
| **[Azure Container Registry (ACR)](https://azure.microsoft.com/en-us/products/container-registry)** | Managed OCI registry service on Microsoft Azure offering geo-replication, ACR Tasks automated builds, and Microsoft Defender container scanning. | `$5/mo` (`$0.167/day` Basic tier, 10 GB) | `$200` Azure credit for 30 days (no permanent free ACR tier) | `$245B+ rev (Microsoft)` |
| **[Red Hat Quay.io](https://quay.io)** | Cloud-hosted container registry featuring continuous Clair security vulnerability scanning, automated image builds, geo-replication, and time-machine rollbacks. | `$15/mo` (Micro plan, 5 private repos) | Unlimited public repos free forever; `30-day free trial` for private repos | `$6B+ rev (Red Hat)` |
| **[GitHub Container Registry (GHCR)](https://github.com/features/packages)** | Native container and OCI artifact registry integrated into GitHub Packages with granular repository permissions, Actions CI/CD integration, and attestation support. | `$4/user/mo` (Team plan) | `500 MB` storage & `1 GB/mo` transfer (private); unlimited public | `$2B+ ARR (GitHub)` |
| **[Elastic Container Registry Integrations](https://www.elastic.co/integrations)** | Observability and security integrations within Elastic Agent and Elastic Cloud that ingest container registry audit logs, image metadata, and vulnerability telemetry. | `$95/mo` (Elastic Cloud Standard) | `14-day free trial` on Elastic Cloud (no permanent free hosted tier) | `$1.4B+ rev (Elastic)` |
| **[GitLab Container Registry](https://docs.gitlab.com/ee/user/packages/container_registry/)** | Built-in secure private container registry integrated with GitLab CI/CD pipelines, automated cleanup policies, and dependency proxy caching. | `$29/user/mo` (Premium) | `5 GB` storage & `10 GB/mo` transfer per namespace (Free tier) | `$759M+ rev` |
| **[JFrog Artifactory](https://jfrog.com/artifactory/)** | Universal enterprise artifact and container registry platform supporting Docker, OCI, Helm, and binary packages with Xray security scanning and multi-site replication. | `$150/mo` (Pro X Cloud) | `2 GB` storage / `5 GB` transfer free forever; `14-day free trial` on Pro | `$428M+ rev` |
| **[Sonatype Nexus Repository](https://www.sonatype.com/products/sonatype-nexus-repository)** | Enterprise repository manager supporting private Docker/OCI registries, proxy caching, software supply chain firewall policies, and SBOM governance. | `$120/user/yr` (`~$10/user/mo` Pro) | Free OSS self-hosted edition; `14-day free trial` for Pro | `$200M+ ARR` |
| **[Docker Hub](https://hub.docker.com)** | Industry-standard cloud-hosted container registry providing official base images, automated builds, vulnerability scanning (Docker Scout), and team access controls. | `$9/user/mo` (Pro) | Unlimited public repos, 1 private repo, `200 pulls/6 hrs` (authenticated) | `$100M+ ARR` |

## 🛠️ Open-Source GitHub Projects

- **[Gitea / Forgejo Container Registry](https://github.com/go-gitea/gitea)** [![GitHub stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Lightweight self-hosted open-source Git forge with a built-in OCI container and Helm package registry tightly coupled with CI/CD Actions.

- **[Trivy](https://github.com/aquasecurity/trivy)** [![GitHub stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source vulnerability and misconfiguration scanner integrating directly with container registries and CI/CD pipelines to audit images before deployment.

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF-graduated open-source trusted cloud-native registry project storing, signing, and scanning OCI artifacts with RBAC, multi-registry replication, and web UI.

- **[Clair](https://github.com/quay/clair)** [![GitHub stars](https://img.shields.io/github/stars/quay/clair?style=social&color=white)](https://github.com/quay/clair/stargazers)  
  Open-source static vulnerability analysis engine designed for deep container image layer inspection inside registries like Harbor and Quay.

- **[CNCF Distribution (Docker Registry)](https://github.com/distribution/distribution)** [![GitHub stars](https://img.shields.io/github/stars/distribution/distribution?style=social&color=white)](https://github.com/distribution/distribution/stargazers)  
  Foundational open-source OCI Distribution Specification implementation powering Docker Hub and self-hosted private container registries worldwide.

- **[Skopeo](https://github.com/containers/skopeo)** [![GitHub stars](https://img.shields.io/github/stars/containers/skopeo?style=social&color=white)](https://github.com/containers/skopeo/stargazers)  
  Essential open-source command-line utility for inspecting, copying, signing, and syncing container images between registries without requiring a local Docker daemon.

- **[Buildah](https://github.com/containers/buildah)** [![GitHub stars](https://img.shields.io/github/stars/containers/buildah?style=social&color=white)](https://github.com/containers/buildah/stargazers)  
  Daemonless OCI image building and direct pushing to container registries in rootless CI runners.

- **[Kyverno](https://github.com/kyverno/kyverno)** [![GitHub stars](https://img.shields.io/github/stars/kyverno/kyverno?style=social&color=white)](https://github.com/kyverno/kyverno/stargazers)  
  Kubernetes policy enforcement verifying Cosign image signatures and restricting untrusted container registries at admission time.

- **[Cosign (Sigstore)](https://github.com/sigstore/cosign)** [![GitHub stars](https://img.shields.io/github/stars/sigstore/cosign?style=social&color=white)](https://github.com/sigstore/cosign/stargazers)  
  Industry-standard open-source tool for cryptographically signing, verifying, and storing OCI container image signatures and SBOM attestations inside registries.

- **[Kraken](https://github.com/uber/kraken)** [![GitHub stars](https://img.shields.io/github/stars/uber/kraken?style=social&color=white)](https://github.com/uber/kraken/stargazers)  
  Open-source P2P-powered Docker registry developed by Uber designed for high-scale image distribution and fast replication across hybrid cloud environments.

- **[Project Quay](https://github.com/quay/quay)** [![GitHub stars](https://img.shields.io/github/stars/quay/quay?style=social&color=white)](https://github.com/quay/quay/stargazers)  
  Enterprise-grade open-source container registry platform (upstream of Red Hat Quay.io) featuring Clair vulnerability analysis, build triggers, and geo-replication.

- **[Crane (go-containerregistry)](https://github.com/google/go-containerregistry)** [![GitHub stars](https://img.shields.io/github/stars/google/go-containerregistry?style=social&color=white)](https://github.com/google/go-containerregistry/stargazers)  
  Fast, lightweight open-source Go CLI and library by Google for manipulating, mutating, copying, and rebasing remote container images directly in registries.

- **[Dragonfly](https://github.com/dragonflyoss/dragonfly)** [![GitHub stars](https://img.shields.io/github/stars/dragonflyoss/dragonfly?style=social&color=white)](https://github.com/dragonflyoss/dragonfly/stargazers)  
  CNCF-incubating open-source P2P-based intelligent image and file distribution system accelerating container image pulls across massive Kubernetes clusters.

- **[Nexus Repository OSS](https://github.com/sonatype/nexus-public)** [![GitHub stars](https://img.shields.io/github/stars/sonatype/nexus-public?style=social&color=white)](https://github.com/sonatype/nexus-public/stargazers)  
  Open-source multi-format artifact hosting supporting Docker registries alongside Maven, npm, and PyPI.

- **[Docker Registry UI (Joxit)](https://github.com/Joxit/docker-registry-ui)** [![GitHub stars](https://img.shields.io/github/stars/Joxit/docker-registry-ui?style=social&color=white)](https://github.com/Joxit/docker-registry-ui/stargazers)  
  Clean, simple open-source web user interface for browsing repositories, tags, manifests, and deleting images in standard CNCF Distribution registries.

- **[ORAS (OCI Registry As Storage)](https://github.com/oras-project/oras)** [![GitHub stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  CNCF open-source CLI and client libraries for pushing, pulling, and managing arbitrary artifacts (Helm charts, SBOMs, Wasm, AI models) in OCI-compliant registries.

- **[Spegel](https://github.com/spegel-org/spegel)** [![GitHub stars](https://img.shields.io/github/stars/spegel-org/spegel?style=social&color=white)](https://github.com/spegel-org/spegel/stargazers)  
  Stateless open-source cluster-local OCI registry mirror that enables Kubernetes nodes to share already-pulled container image layers directly over P2P.

- **[Project Zot](https://github.com/project-zot/zot)** [![GitHub stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Vendor-neutral, OCI-native open-source container image and artifact registry written in Go with built-in Trivy scanning, Cosign verification, and sync extensions.

- **[Regclient (regctl / regsync / regbot)](https://github.com/regclient/regclient)** [![GitHub stars](https://img.shields.io/github/stars/regclient/regclient?style=social&color=white)](https://github.com/regclient/regclient/stargazers)  
  Suite of open-source Docker and OCI registry tools for automated multi-registry mirroring (`regsync`), garbage collection (`regbot`), and manifest inspection.

- **[Trow](https://github.com/ContainerSolutions/trow)** [![GitHub stars](https://img.shields.io/github/stars/ContainerSolutions/trow?style=social&color=white)](https://github.com/ContainerSolutions/trow/stargazers)  
  Lightweight, fast open-source container registry and image validation admission controller written in Rust for Kubernetes clusters.

- **[Image Puller / Kube-fledged](https://github.com/senthilrch/kube-fledged)** [![GitHub stars](https://img.shields.io/github/stars/senthilrch/kube-fledged?style=social&color=white)](https://github.com/senthilrch/kube-fledged/stargazers)  
  Pre-caches critical container images directly onto Kubernetes worker nodes to eliminate cold-start pull delays.

- **[Pulp Container](https://github.com/pulp/pulp_container)** [![GitHub stars](https://img.shields.io/github/stars/pulp/pulp_container?style=social&color=white)](https://github.com/pulp/pulp_container/stargazers)  
  Open-source plugin for the Pulp platform enabling organizations to mirror, curate, version, and host private OCI container registries on-premises.
- Many community **Harbor + Trivy + Cosign Helm charts** and **air-gapped OCI registry sync scripts** for regulated environments.

**Frameworks for building custom systems**: Combine **Harbor** or **Project Zot** (self-hosted OCI registry) with **Trivy** (vulnerability scanning), **Cosign** (supply-chain signing), **Dragonfly / Spegel** (P2P cluster distribution), and **Skopeo / Regsync** (cross-registry mirroring) for a secure, end-to-end open-source container registry stack.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Container registries store executable workloads and sensitive proprietary source layers; always enforce TLS encryption, fine-grained RBAC, immutable image tags, and cryptographic signature verification (Cosign/Notary) before deploying images to production.
- Public cloud registries impose API pull rate limits and cross-region network egress fees; deploy local pull-through cache mirrors or P2P distribution tools (such as Dragonfly or Spegel) to prevent rate-limit outages during cluster scale-outs.

---

**Made for DevOps engineers, platform teams, SREs, and open-source builders.**

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Container-Registry-Integration&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Container-Registry-Integration&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Container Registry Integration**! If this curated guide helped you evaluate container registries, OCI artifact tools, or supply-chain security solutions, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing your favorite tools or updates
- 📣 **Sharing** it with your DevOps, SRE, and platform engineering teams

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?style=for-the-badge&logo=github" alt="Sponsor ishandutta2007" /></a>

