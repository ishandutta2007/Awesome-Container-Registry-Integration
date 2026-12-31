# Awesome-Container-Registry-Integration

## Top Cloud Cost & Usage Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on FinOps, Multi-Cloud Spend Visibility, Kubernetes Cost Allocation & Automated Cloud Optimization*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Cloud Cost & Usage Management (FinOps)**. These tools monitor, allocate, forecast, and optimize cloud infrastructure spend across AWS, Azure, GCP, Kubernetes clusters, and SaaS platforms using billing data, usage telemetry, spot instance automation, and rightsizing policies.

**Examples** include Elastic Pricing and Cost Management, CloudHealth, Cloudability, Vantage, Kubecost, Finout, Harness Cloud Cost Management, Ternary, Cast AI, and Spot by NetApp (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, Kubernetes cost monitoring, cloud waste cleanup, and FOCUS-compliant billing analytics — ideal for FinOps practitioners, platform engineers, and DevOps teams building transparent cost governance pipelines.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Elastic Pricing and Cost Management](https://elastic.co)**  
  Cloud cost monitoring and usage analytics capabilities integrated within Elastic Observability to correlate infrastructure spend with application performance.

- **[CloudHealth (VMware / Broadcom)](https://vmware.com)**  
  Enterprise multi-cloud financial management platform providing cost allocation, governance policies, reserved instance optimization, and chargeback reporting.

- **[Cloudability (IBM Apptio)](https://apptio.com)**  
  Comprehensive FinOps platform offering multi-cloud spend visibility, anomaly detection, container cost allocation, and commitment discount management.

- **[Vantage](https://vantage.sh)**  
  Modern cloud cost transparency and FinOps platform supporting multi-cloud, Kubernetes, Snowflake, and Datadog spend tracking with automated savings recommendations.

- **[Kubecost (IBM)](https://kubecost.com)**  
  Enterprise Kubernetes cost monitoring and optimization platform delivering real-time cluster spend visibility, savings insights, and multi-cluster governance.

- **[Finout](https://finout.io)**  
  Cloud-native FinOps observability platform featuring MegaBill unified cost views, virtual tagging, unit economics tracking, and anomaly alerts.

- **[Harness Cloud Cost Management](https://harness.io)**  
  Intelligent cloud cost management solution providing automated cloud asset governance, idle resource auto-stopping, and Kubernetes cluster orchestration.

- **[Ternary](https://ternary.app)**  
  Multi-cloud FinOps platform built for finance and engineering teams to manage budgets, forecast cloud spend, and operationalize cost optimization workflows.

- **[Cast AI](https://cast.ai)**  
  Autonomous Kubernetes cost optimization platform that continuously rightsizes workloads, manages spot instances, and automates bin-packing in real time.

- **[Spot by NetApp](https://spot.io)**  
  CloudOps and FinOps automation suite optimizing compute and storage infrastructure through predictive spot instance provisioning and commitment management.

## Open-Source GitHub Projects

- **[OpenCost](https://github.com)**  
  CNCF-incubating open-source cost monitoring tool for Kubernetes and cloud infrastructure providing real-time cost allocation by namespace, pod, and label.

- **[Cloud Custodian](https://github.com)**  
  CNCF open-source rules engine for cloud security, cost optimization, and governance that automatically detects and terminates idle or off-hours cloud resources.

- **[Komiser](https://github.com)**  
  Cloud-agnostic open-source resource manager and cost governance tool offering unified multi-cloud asset inventory, spend tracking, and custom policy alerts.

- **[Infracost](https://github.com)**  
  Open-source cloud cost estimation tool for Terraform and OpenTofu that displays infrastructure cost diffs directly inside pull requests before deployment.

- **[Kube-green](https://github.com)**  
  Lightweight open-source Kubernetes operator that automatically scales down non-production deployments and cronjobs during nights and weekends to save compute costs.

- **[Goldilocks](https://github.com)**  
  Open-source Kubernetes utility by Fairwinds that uses Vertical Pod Autoscaler recommendations to identify over-provisioned CPU and memory requests.

- **[Karpenter](https://github.com)**  
  High-performance open-source Kubernetes node autoscaler that dynamically provisions right-sized, cost-effective compute instances and consolidates underutilized nodes.

- **[OptScale](https://github.com)**  
  Enterprise-grade open-source FinOps and multi-cloud cost optimization platform featuring resource rightsizing, anomaly detection, and ML/AI workload cost tracking.

- **[Cloud-Nuke](https://github.com)**  
  Open-source CLI tool by Gruntwork for cleaning up orphaned and unused cloud resources across AWS and GCP to eliminate lingering sandbox and test spend.

- **[AWS Nuke](https://github.com)**  
  Open-source utility designed to safely remove all non-essential resources from AWS accounts based on granular filters to prevent runaway development costs.

- **[Kepler (Kubernetes Efficient Power Level Exporter)](https://github.com)**  
  CNCF sandbox open-source project exporting container energy consumption metrics to help correlate Kubernetes workload power usage with cloud cost and sustainability.

- **[Kube-downscaler](https://codeberg.org)**  
  Open-source Kubernetes controller that automatically scales down deployments, statefulsets, and horizontal pod autoscalers during non-working hours.

- **[VPA (Vertical Pod Autoscaler)](https://github.com)**  
  Official open-source Kubernetes autoscaling component that automatically adjusts pod CPU and memory requests based on historical usage to reduce cluster waste.

- **[Terratag](https://github.com)**  
  Open-source CLI tool that automatically applies consistent cost-allocation tags and labels across AWS, Azure, and GCP resources managed via Terraform.

- **[Prowler](https://github.com)**  
  Open-source cloud security and governance tool featuring extensive compliance and hygiene checks that help identify unused, exposed, or misconfigured cloud assets.

- **[Steampipe](https://github.com)**  
  Open-source SQL query engine for cloud APIs enabling teams to audit multi-cloud resource utilization, unattached volumes, and cost-allocation tags using standard SQL.

- **[Cartography](https://github.com)**  
  CNCF open-source infrastructure asset graph tool that maps relationships across cloud accounts and services to uncover orphaned resources and ownership gaps.

- **[FOCUS (FinOps Open Cost and Usage Specification)](https://github.com)**  
  Open-source technical specification backed by the FinOps Foundation defining a unified, vendor-neutral schema for cloud billing and usage datasets.

### Additional Strong Open-Source Options

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)** for scaling Kubernetes workloads down to zero based on event queue depth to minimize idle compute spend.
- **[Kubecost Cost-Model](https://github.com)** for open-source Prometheus-backed Kubernetes cost allocation APIs and custom pricing integrations.
- **[CloudMapper](https://github.com)** for auditing AWS account configurations, identifying unused services, and visualizing infrastructure footprints.
- **[Grafana FinOps & OpenCost Dashboards](https://github.com)** for building open-source multi-cloud billing visualizations and budget threshold alerts.
- Many community **FOCUS billing ingestion pipelines** and **Terraform cost-policy Sentinel/OPA packs** for automated FinOps governance.

**Frameworks for building custom systems**: Combine **OpenCost** and **Infracost** with **Cloud Custodian** (automated waste cleanup), **Karpenter** (dynamic node consolidation), and **Prometheus + Grafana** (FOCUS billing dashboards) for an end-to-end open-source FinOps stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Automated resource cleanup and downscaling tools (such as Cloud Custodian or AWS Nuke) can permanently delete live workloads or data if misconfigured; always run dry-run simulations and enforce strict tag exclusions before enabling automated deletion.
- Cloud billing exports (AWS CUR, Azure Cost Management, GCP Billing) often carry a 6-to-24-hour ingestion delay; combine billing data with real-time telemetry for accurate anomaly alerting.

---

**Made for FinOps practitioners, SREs, platform engineers, and open-source developers.**  
Let's make cloud cost and usage management more open, transparent, and efficient.
