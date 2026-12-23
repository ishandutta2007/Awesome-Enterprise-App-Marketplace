# Awesome-Enterprise-App-Marketplace

# Awesome-Enterprise-App-Marketplace

## Top Enterprise App Marketplace Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Enterprise Application Catalogs, Data & AI Model Exchanges, Internal Developer Portals, Cloud-Native Helm/Operator Hubs & Extensible Plugin Marketplaces*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise App Marketplaces**. These ecosystems enable enterprises, cloud providers, and data platforms to publish, discover, govern, and deploy third-party applications, live data products, AI models, Helm charts, Kubernetes operators, and workflow connectors with unified billing, RBAC governance, and automated lifecycle updates.



**Examples** include Palantir Foundry Marketplace, Databricks Marketplace, Snowflake Marketplace, AWS Data Exchange, Salesforce AppExchange, ServiceNow Store, Google Cloud Marketplace, Azure Marketplace, Atlassian Marketplace, and HubSpot App Marketplace (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, cloud-native application and Helm/Operator hubs (Artifact Hub, Kubeapps, OperatorHub, Harbor), Internal Developer Portal app catalogs (Backstage, Port/OpsLevel OSS alternatives like Roadie/GetPort community tools, Kratix), open data/model exchange protocols (Delta Sharing, Hugging Face Hub, Ollama), and extensible SaaS plugin architectures — ideal for platform engineers, enterprise architects, data platform teams, and SaaS ecosystem builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS Data Exchange & AWS Marketplace](https://amazon.com)** | Enterprise digital catalog for subscribing to, licensing, and deploying third-party software packages, SaaS products, containers, AI models, and live data feeds on AWS. | $716.9B (2025 Revenue) | $0/mo (Pay-as-you-go for AWS infra + ISV app/data fees; e.g., EC2 from ~$0.0042/hr) | Up to $200 credits for 6 months + 30+ Always Free services (ISV apps offer separate 14–30 day trials) |
| **[Google Cloud Marketplace](https://google.com)** | Enterprise cloud catalog enabling organizations to discover, procure, and deploy pre-configured VM images, Kubernetes apps, SaaS offerings, and BigQuery Analytics Hub datasets. | $402.8B (2025 Revenue) | $0/mo (Pay-as-you-go for GCP infra + ISV app fees; e.g., e2-micro from ~$6.11/mo) | $300 credits for 90 days + Always Free tier (1 e2-micro VM, 5 GB storage, 1 TB BigQuery/mo) |
| **[Microsoft Azure Marketplace](https://microsoft.com)** | Global enterprise catalog for deploying certified cloud applications, containers, managed services, and Dynamics 365 / Microsoft 365 extensions under unified Azure billing. | $331.8B (FY 2026 Revenue) | $0/mo (Pay-as-you-go for Azure infra + ISV app fees; e.g., B1s VM from ~$7.59/mo) | $200 credits for 30 days + 12 months free popular services + 55+ Always Free services |
| **[Salesforce AppExchange](https://salesforce.com)** | Leading enterprise cloud marketplace offering thousands of pre-built business applications, Lightning components, AI agents, and industry solutions integrated with Salesforce CRM. | $41.5B (FY 2026 Revenue) | Starts at $25/user/mo (Salesforce Starter Suite; ~56% of apps paid, ~39% free) | 30-day free trial on Salesforce Starter; many AppExchange apps offer free forever plans or 14–30 day trials |
| **[ServiceNow Store](https://servicenow.com)** | Enterprise workflow and IT service management marketplace featuring certified integrations, spokes, and scoped applications extending the ServiceNow Now Platform. | $13.3B (2025 Revenue) | Starts at ~$70–$100/fulfiller/mo (ITSM Standard estimate; requires Now Platform license) | 30-day free application trial in non-production instances via Now Support |
| **[Databricks Marketplace](https://databricks.com)** | Open data and AI marketplace powered by Delta Sharing allowing enterprises to exchange live datasets, notebooks, ML models, and solution accelerators across clouds without data replication. | $8.0B+ run-rate (Dec 2026; $236B valuation) | Starts at ~$0.07/DBU (Pay-as-you-go compute + cloud infra) | 14-day free trial with free DBUs + Free Forever Community Edition (15 GB memory, shared cluster) |
| **[Atlassian Marketplace](https://atlassian.com)** | Developer ecosystem offering thousands of cloud and data-center apps, Forge extensions, and workflow plugins for Jira, Confluence, Bitbucket, and Jira Service Management. | $6.6B (FY 2026 Revenue) | Starts at ~$7.50/user/mo (Jira Standard; ~70% of apps mirror Jira user tiers) | Free forever for up to 10 users (2 GB storage) on Atlassian Cloud & most Marketplace apps |
| **[Snowflake Marketplace](https://snowflake.com)** | Cloud data and native application marketplace enabling organizations to discover, query, and monetize live shared datasets and Snowflake Native Apps directly inside their accounts. | $6.2B LTM Revenue (2026; $100B+ market cap) | Starts at $2.00/credit (Standard Edition) + ~$23–$40/TB/mo storage | 30-day free trial with $400 in free credits (no credit card required) |
| **[Palantir Foundry Marketplace](https://palantir.com)** | Enterprise software and ontology packaging marketplace enabling organizations to package, share, and install end-to-end data pipelines, AI workflows, and operational apps across Foundry instances. | $4.48B (2025 Revenue; ~$415B+ market cap) | Starts at ~$250,000/yr (Enterprise Foundry/AIP contracts) | Free Forever AIP/Foundry Developer Tier (sandboxed compute & data volume limits, no overage charges) |
| **[HubSpot App Marketplace](https://hubspot.com)** | Curated enterprise SaaS integration directory connecting HubSpot CRM with thousands of vetted marketing, sales, billing, and data synchronization apps. | $3.1B (2025 Revenue) | Starts at $15–$20/mo (HubSpot Starter & entry-level paid native apps) | Free Forever CRM (up to 2 users, basic CRM) + free-to-install freemium Marketplace apps |



## Open-Source GitHub Projects



- **[Artifact Hub (`artifacthub/hub`)](https://github.com)**  

  Flagship CNCF open-source web-based application catalog and marketplace for discovering, publishing, and installing Helm charts, Kubernetes operators, KEDA scalers, and OPA policies.



- **[Backstage (Spotify / CNCF)](https://github.com)**  

  Industry-standard CNCF open-source framework for building Internal Developer Portals featuring a centralized Software Catalog, golden-path templates, and an extensible plugin marketplace.



- **[Kubeapps (`vmware-tanzu/kubeapps`)](https://github.com)**  

  Open-source web-based dashboard and internal enterprise marketplace enabling teams to browse, deploy, and upgrade packaged Helm, Carvel, and Flux applications on Kubernetes.



- **[Delta Sharing (`delta-io/delta-sharing`)](https://github.com)**  

  Linux Foundation open-source protocol powering Databricks Marketplace—enabling secure, real-time sharing of live Parquet/Delta Lake datasets and AI models across platforms without vendor lock-in.



- **[Operator Lifecycle Manager (OLM - Operator Framework)](https://github.com)**  

  CNCF open-source toolkit powering OperatorHub.io, providing an enterprise catalog system to discover, install, and automatically upgrade Kubernetes Operators across clusters.



- **[Harbor (`goharbor/harbor`)](https://github.com)**  

  CNCF graduated open-source cloud-native registry storing, signing, scanning, and distributing OCI container images, Helm charts, and WebAssembly artifacts across enterprise teams.



- **[Kratix (`syntasso/kratix`)](https://github.com)**  

  Open-source framework for building composable Internal Developer Platforms where platform teams publish "Promises" (as-a-Service capabilities) into a self-service enterprise marketplace.



- **[DevLake / DevPod / Coder (`coder/coder`)](https://github.com)**  

  Open-source cloud development environment platform providing an internal catalog of standardized Terraform-backed workspace templates for engineering organizations.



- **[Runtipi (Tipi)](https://github.com)**  

  Modern self-hosted open-source application orchestrator featuring a curated one-click App Store with automated reverse-proxy routing, TLS certificates, and version updates.



- **[CasaOS](https://github.com)**  

  Open-source personal and edge cloud OS featuring a sleek visual App Store supporting custom third-party community app catalogs and one-click Docker deployments.



- **[Activepieces](https://github.com)**  

  Open-source, TypeScript-first enterprise automation platform featuring an extensible npm-based "Pieces" connector marketplace for building and sharing custom SaaS integrations.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation platform with a rich ecosystem of community nodes (`n8n-nodes-*`) enabling plug-and-play enterprise connectors and AI workflow templates.



- **[Nextcloud App Store (`nextcloud/appstore`)](https://github.com)**  

  Official open-source App Store server and rating platform enabling enterprise administrators to browse, install, and update hundreds of collaborative and AI apps inside Nextcloud Hub.



- **[Odoo Community Edition (`odoo/odoo`)](https://github.com)**  

  Modular open-source enterprise ERP platform backed by an extensive ecosystem of tens of thousands of community modules covering accounting, CRM, inventory, HR, and e-commerce.



- **[ERPNext / Frappe Framework (`frappe/frappe`)](https://github.com)**  

  Metadata-driven open-source low-code web framework and app ecosystem allowing enterprises to install and compose modular business applications (ERPNext, HRMS, Helpdesk, Insights).



- **[MedusaJS](https://github.com)**  

  Modular open-source commerce engine designed around a clean plugin and module marketplace architecture as an open alternative to proprietary commerce app stores.



- **[Directus](https://github.com)**  

  Open-source composable data platform featuring an in-app Extension Marketplace for installing custom interfaces, dashboards, hooks, and API endpoints.



- **[Strapi](https://github.com)**  

  Leading open-source headless CMS offering an integrated Plugin Marketplace for extending content workflows, media storage, search, and authentication.



- **[Extism](https://github.com)**  

  Cross-language open-source WebAssembly plug-in system enabling enterprise platforms to safely load, sandbox, and execute third-party marketplace extensions in any language.



- **[CKAN (`ckan/ckan`)](https://github.com)**  

  World's leading open-source data portal and data exchange platform used by governments and enterprises to catalog, govern, preview, and distribute datasets via APIs.



### Additional Strong Open-Source Options



- **[DataHub (`datahub-project/datahub`)](https://github.com)** — Open-source metadata platform and internal data marketplace enabling enterprises to discover, govern, and request access to governed data assets.
