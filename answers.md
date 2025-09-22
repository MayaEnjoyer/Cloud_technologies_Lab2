<h1 align="center">
 <img src="images/intro2.png">
  <br />
Cloud Computing and services
</h1>

#### In this work, we will do the job about cloud technologies and services. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

Topic: Introduction to global and Ukrainian cloud service providers and overview of their capabilities.

1) **Objective:** To explore the capabilities of different cloud service providers
2) **Software:** browser with Internet access, cloud service provider websites

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

#### In this article, we are going to answer questions about cloud service and Ukrainian cloud service.

![Cloud Computing](images/Cloud_Computing2.gif)

## Before we start looking at the services for comparison, let's define them:

>Performed by Slyusarchuk Anton:

### What is AWS?
#### AWS (Amazon Web Services) is a comprehensive, evolving cloud computing platform provided by Amazon. It includes a mixture of infrastructure-as-a-service (IaaS), platform-as-a-service (PaaS) and packaged software-as-a-service (SaaS) offerings. AWS offers tools such as compute power, database storage and content delivery services. AWS offers many different tools and products for enterprises and software developers in 245 countries and territories. Government, education institutions, nonprofits and private organizations use AWS services.

### What is Windows Azure?
#### Microsoft Azure, formerly known as Windows Azure, is Microsoft's public cloud computing platform. It provides a broad range of cloud services, including compute, analytics, storage and networking. Users can choose from these services to develop and scale new applications or run existing applications in the public cloud. The Azure cloud platform aims to help businesses manage challenges and meet their organizational goals. It offers tools that support all industries - including e-commerce, finance and a variety of Fortune 500 companies - and is compatible with open source technologies. This gives users the flexibility to use their preferred tools and technologies. In addition, Azure offers four different forms of cloud computing: infrastructure as a service (IaaS), platform as a service (PaaS), software as a service (SaaS) and serverless functions.

### What is Google Cloud Platform?
#### Google Cloud Platform (GCP) is a cloud computing service by Google that helps businesses, developers, and enterprises run applications, store data, and manage workloads on a secure, scalable, and high-performance infrastructure. Whether you're building a website, handling large datasets, or running AI models, GCP provides the tools and flexibility to do it efficiently. What makes GCP stand out is its global network, strong security, and seamless integration with other Google services. It offers everything from virtual machines and Kubernetes for containerized applications to data analytics and machine learning tools like BigQuery and TensorFlow. Companies of all sizes use GCP to cut costs, improve performance, and scale their operations without worrying about server management.

>Performed by Hubar Maksym and Bilous Maya:

### Comparative table of the capabilities of these cloud service providers:

| Benchmark                          | **Amazon Web Services (AWS)**                                            | **Microsoft Azure**                                                                       | **Google Cloud Platform (GCP)**                                                              |
|------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| **Core Compute (VM)**              | **EC2**, Auto-Scaling, Spot/Reserved Instances, Graviton (ARM)           | **Azure Virtual Machines**, Scale Sets, Spot/Reserved, SAP/ML Series                      | **Compute Engine**, Per-Second Pricing, Preemptible VMs                                      |
| **Containers & Orchestration**     | **ECS**/Fargate, **EKS** (Kubernetes), ECR                               | **AKS** (Kubernetes), ACR, Containerized Applications                                     | **GKE** (Kubernetes) with Autopilot, Artifact Registry, **Cloud Run** (Serverless Container) |
| **Serverless/FaaS**                | **AWS Lambda**, Step Functions, EventBridge                              | **Azure Functions**, Durable Functions, Event Grid                                        | **Cloud Functions**, Eventarc, **Cloud Run**                                                 |
| **Object Storage**                 | **Amazon S3** (Classes: Standard, IA, Glacier), Multi-Region, S3 Select  | **Azure Blob Storage**, Hot/Cool/Archive, Data Lake Storage Gen2                          | **Cloud Storage** (Standard/Nearline/Coldline/Archive), Multi-Region, Autoclass              |
| **Relational Databases (PaaS)**    | **RDS** (MySQL/PostgreSQL/SQL Server/Oracle), **Aurora**                 | **Azure SQL Database**, **Azure Database for** MySQL/PostgreSQL                           | **Cloud SQL** (MySQL/PostgreSQL/SQL Server), **AlloyDB**                                     |
| **NoSQL / Key-Value**              | **DynamoDB**, ElastiCache (Redis/Memcached), DocumentDB                  | **Cosmos DB** (Multi-Region/Multi-Model), Azure Cache for Redis                           | **Firestore**, **Bigtable**, Memorystore (Redis)                                             |
| **Analytics & Data**               | **Redshift**, EMV, Athena, Clay, Kinesis, Lake Formation                 | **Azure Synapse**, HDInsight, Databricks (managed), Data Factory                          | **BigQuery**, Dataflow (Apache Beam), Dataproc, Pub/Sub, Dataplex                            |
| **ML/AI Platforms**                | **SageMaker**, Bedrock (gen-AI), Comprehend, Rekognition                 | **Azure ML**, OpenAI Service (gen-AI), Cognitive Services                                 | **Vertex AI** (end-ML), Generative AI Studio, Vision/NLP API                                 |
| **Network & DNS**                  | VPC, Transit Gateway, PrivateLink, **Route 53**, Direct Connect          | **Virtual Network**, Peering, Private Link, **Azure DNS**, ExpressRoute                   | VPC, Cloud NAT, **Cloud DNS**, Network/HTTP(S) LB, Cloud Interconnect                        |
| **CDN/Edge**                       | **Amazon CloudFront**, Global Accelerator, Local/Wavelength Zones        | **Azure Front Door**, CDN (Verizon/Edgio/Microsoft), Edge Zones                           | **Cloud CDN**, Cloud Armor (WAF), Global LB, Media CDN                                       |
| **Security & Keys**                | IAM, **KMS**, Secrets Manager, GuardDuty, Security Center, Macie         | **Microsoft Entra ID** (formerly AAD), **Key Vault**, Defender for Cloud, Sentinel (SIEM) | IAM, **Cloud KMS**, Secrets Manager, **Security Command Center**, Chronicle SIEM             |
| **DevOps & CI/CD**                 | CodeCommit/Build/Deploy/Pipeline, **CloudFormation**, **CDK**, Terraform | **Azure DevOps**, GitHub Actions, **ARM/Bicep**, Terraform                                | **Cloud Build/Deploy**, Cloud Source Repositories, **Deployment Manager**, Terraform         |
| **Hybrid/Multi-Cloud**             | **AWS Outposts**, Local Zones, EKS Anywhere                              | **Azure Arc**, **Azure Stack HCI/Hub** — the strongest hybrid                             | **Anthos** (Kubernetes/service management between GCP/AWS/Azure/on-prem)                     |
| **Access and Identity Management** | AWS IAM, Organizations, SCP, SSO                                         | Entra ID, RBAC/ABAC, PIM, Conditional Access, M365 integration                            | IAM (policy-based), Organizations, Workforce/Federation                                      |
| **Monitoring/Logging**             | **CloudWatch**, CloudTrail, X-Ray                                        | **Azure Monitor**, Log Analytics, App Insights                                            | **Cloud Monitoring**, **Cloud Logging**, Trace, Error Reporting                              |
| **Marketplace/Ecosystem**          | **AWS Marketplace**, huge partner network                                | **Azure Marketplace**, deep integration with Microsoft                                    | **Google Cloud Marketplace**, strong OSS partnerships                                        |
| **Payment models/savings**         | Pay-as-you-go; Savings Plans/Reserved/Spot; advanced savings in S3/EC2   | Pay-as-you-go; Reservations/Spot; Hybrid Benefit (Windows/SQL)                            | Pay-as-you-go; automatic discounts for duration and usage, preemptible VM                    |
| **Free limits and credits**        | Free Tier (always free/12 months), active programs for startups          | Free Services/Trial, Azure for Students/Startups                                          | Free Tier/Trial, Google for Startups, Always Free resources                                  |
| **SLA and service maturity**       | Very high portfolio maturity; SLA on most PaaS/IaaS                      | High SLA, strong enterprise features                                                      | High SLA; especially strong global data services, Google network                             |
| **Strengths/positioning**          | Largest ecosystem, variety of services, mature tools for heavy workloads | Best integration with Windows/AD/M365, top solution for hybrid (Arc/Stack)                | Leader in **BigQuery**, **GKE/Anthos**, global network, Dev/ML-friendly                      |

### Next, let's look at promising areas of development for cloud providers AWS, Azure, and GCP:

>Performed by Slyusarchuk Anton:

#### Amazon Web Services (AWS): 
AWS is consistently moving towards generative AI, optimizing infrastructure costs and “seamless” work with data. At the hardware level, the company has built its own stack: Nitro hardware virtualization provides better isolation and bandwidth, and Graviton (ARM) processors provide a tangible gain in the price/performance ratio for general loads. For machine learning, AWS relies on specialized Trainium and Inferentia chips, which allows for cheaper training and scaling of inference of large models. At the service level, the company continues to unify the event-driven, serverless architecture: Lambda, Fargate, Step Functions and EventBridge naturally combine into managed event pipelines with low TCO. At the same time, the hybrid and edge direction is expanding - Outposts, Local Zones and Wavelength under 5G reduce delays where it is critical (industry, retail, media).

In recent years, AWS has materialized these vectors in a line of completely applied innovations. Amazon Bedrock has become the only entry point to LLM/gen-AI with RAG patterns out of the box, and AWS Q (Q Developer, Q Business) is a practical assistant for developers and businesses right in their daily tools. There is a noticeable shift in data towards “lakehouse” and ETL minimization: Zero-ETL integrations between Aurora/RDS and Redshift, S3 Express One Zone for high IOPS in model training scenarios, and deeper Glue/Athena capabilities over data lakes. Kubernetes clustering has been simplified with EKS Anywhere and Karpenter auto-provisioning, and security has been strengthened with new IAM Access Analyzer, GuardDuty, and Security Hub capabilities.

#### Microsoft Azure:
Azure is focused on building a “single workspace” for data and AI with deep integration into the Microsoft ecosystem and a distinct hybrid focus. At the AI ​​level, Microsoft has consolidated the Azure OpenAI service and deployed the Copilot family across M365, GitHub, and Azure itself, making AI an everyday tool for developers, analysts, and administrators. In parallel, a unified data layer is being formed — Microsoft Fabric. It combines OneLake, Power BI, Data Factory, and Synapse into one controlled space where teams can build lakehouse architectures without service fragmentation. In hybrid, Azure maintains leadership: Azure Arc allows you to manage Kubernetes, SQL, and servers equally regardless of the platform, and Azure Stack HCI/Hub brings cloud patterns to customer data centers.

Recent releases have solidified these priorities. In addition to the “Copilots” that appeared in portal interfaces and DevOps tools, Microsoft introduced Fabric as an extension of the ideas of Synapse and Power BI in the direction of lakehouse. In the container world, AKS received improved multi-cluster orchestration (Fleet), an updated identity model, and a better experience of updates without downtime, and Azure Container Apps simplified the launch of microservices without the "heavy" management of clusters. In databases, Hyperscale/Serverless mode for Azure SQL and vector capabilities in Cosmos DB appeared - important for gen-AI scenarios. At the "hardware" level, Microsoft presented its own chips Maia (AI) and Cobalt (ARM), and in security, it strengthened the offer through Defender for Cloud and Sentinel with generative tips and incident analytics. Additionally, the Telecom/IoT directions are actively developing - Azure Operator Nexus, Digital Twins, Azure Orbital.

#### Google Cloud Platform (GCP):
GCP has traditionally relied on data, a Kubernetes-first approach, and Google’s network infrastructure, extending this into the era of generative AI. The heart of the analytics platform remains BigQuery, which together with BigLake and Dataplex forms a managed lakehouse with unified metadata and policy management. At the ML lifecycle level, Vertex AI provides an end-to-end platform for training, inferencing, and monitoring models — today with a full set of tools for generative AI (vectors, RAG, prompt engineering studios). Kubernetes is truly a “first citizen” here: GKE (especially Autopilot) minimizes operational costs, and Anthos allows you to manage workloads equally in a multi-cloud environment. At the hardware level, Google continues to invest in its own TPUs (v5e/v5p series) and large-scale GPU clusters (A3/A3 Mega with H100), and also announced Axion (ARM CPU) to reduce the cost of general computing.

In practical innovations, this was manifested through the expansion of Vertex AI (Generative AI Studio, integrated vector search and memory, Gemini assistants for developers and admins), the emergence of BigQuery Studio with built-in support for vector functions and tighter integration with the lakehouse layer. GKE Autopilot has become even more “self-healing” thanks to automatic rightsizing and recovery policies, Cloud Run and Workflows provide “serverless for containers” without vendor lock-in, and Cross-Cloud Interconnect simplifies communication between different clouds at the network level. In security, GCP is developing Security Command Center, Chronicle and Confidential Space, offering a meaningful implementation of zero-trust with a strong network core (Cloud Armor, global balancing, Cloud DNS).

---

## Next, let's review Internet sources and identify the top 5 Ukrainian cloud service providers:

>Performed by Mykhalyov Vladislav:

### Top 5 Ukrainian cloud service providers (2023–2025):

#### GigaCloud: 
IaaS/DRaaS provider with a strong focus on enterprises. Typical stack — VMware Cloud Director, Veeam Cloud Connect, S3-compatible object storage, private/hybrid clouds, turnkey migrations. Has sites in Ukraine and the EU, offers isolation across virtual data centers, Active/Standby DR-schemes, L2/L3/MPLS connectivity, 24/7 support.

#### DeNovo: 
One of the pioneers of enterprise cloud in Ukraine with Tier III data center and focus on critical systems. Typical services: enterprise IaaS on VMware, SAP hosting/certifications, managed backups and DR, building private and hybrid solutions, auditing and migration. Strong competencies in high reliability, security and compliance (ISO/PCI, etc.).

#### Kyivstar Cloud:  
Cloud from a telecom operator. Provides VMware-based IaaS, S3-compatible storage, Veeam-BaaS/DRaaS, network privileges (direct channels, MPLS, VPN), integration with corporate communications, and 24/7 NOC. The benchmark is a quick start, clear billing service in hryvnias, and proximity to the operator's network infrastructure.

#### Tucha:
Cloud provider with a focus on SMB/SME: virtual servers, remote desktops, backup, mail/web services, hosting in Ukrainian and foreign data centers. Strong support and flexible pricing, fast migration of small business systems to the cloud.

#### Datagroup-Volia (Volia Cloud): 
Cloud as part of a large telecom holding. Typical services: IaaS on VMware, backup/DR, object/block storage, private communication channels, DDoS protection, integration with the holding's network services.

### Comparative table of Ukrainian cloud service:

| Comparison criteria          | **GigaCloud**                                                        | **DeNovo**                                                              | **Kyivstar Cloud**                                                  |
|------------------------------|----------------------------------------------------------------------|-------------------------------------------------------------------------|---------------------------------------------------------------------|
| **Service model**            | IaaS, private/hybrid cloud, DRaaS, BaaS, S3                          | IaaS, private/hybrid cloud, SAP hosting, DRaaS, BaaS                    | IaaS, S3 storage, DRaaS/BaaS, hybrid with operator networks         |
| **Virtualization stack**     | VMware Cloud Director (vDC, org-VDC, isolation), Veeam Cloud Connect | VMware (enterprise profile), Veeam/Zerto (depending on the case)        | VMware Cloud Director, Veeam Cloud Connect                          |
| **Geography/DC**             | Ukraine + EU (asset/reserve), Tier III-class                         | Ukraine (Tier III) + geo-reserve capabilities                           | Ukraine + EU location capability via partner zones                  |
| **SLA/Reliability**          | 99.95%+ SLA (typical for enterprise IaaS), separate client isolation | High SLAs, historically strong focus on reliability                     | Carrier-grade SLA, 24/7 monitoring from NOC                         |
| **Compute (VM/CPU/RAM)**     | Flexible flavors, dedicated clusters/resource pools for workloads    | Enterprise performance classes, dedicated node options                  | Flexible presets, fast scaling, "by project" options                |
| **Storage**                  | Block/file + **S3-compatible** object (archive, backups, content)    | Block/file + object; performance profiles for DB/OLTP                   | Block/file + **S3-compatible**; quick start for backups/media       |
| **DR/Backups**               | **Veeam Cloud Connect**, Active/Standby/DC-to-DC scenarios           | **Veeam/Zerto**, complex DR topologies for critical systems             | **Veeam Cloud Connect**; simple DR for typical systems              |
| **Network/Connectivity**     | L2/L3, IPsec/MPLS, private L2VPN between sites                       | VPN/MPLS, integration with client WAN, L2-extension options             | Strong network options: **MPLS/VPN** from Kyivstar, direct channels |
| **Security/Compliance**      | vDC-level segmentation, SOC/NOC 24/7, ISO 27001/PCI practices\*      | Mature security policies, ISO/PCI\*, access control, auditing           | Carrier-level protection (DDoS, FW), ISO 27001/PCI\*                |
| **Containers/K8s**           | Containers — in VMs; **K8s via partner solutions** or self-managed   | Self-managed K8s in VMs, integrations with CICD; managed — by agreement | Self-managed K8s in VMs; quick start for microservices via VMs      |
| **Managed DB/Software**      | Classic approach: DB/Software in VMs + managed backups/monitoring    | Enterprise stack (Oracle/MS SQL/SAP) in VMs, OPS support                | DB in VMs + backups, fast rollout of typical stacks                 |
| **Identity/IAM**             | SSO/SAML/AD integrations, roles in Cloud Director                    | AD/LDAP/SSO integrations, environment separation                        | AD/SSO, access policies, tenant isolation                           |
| **Migrations/Onboarding**    | Assessment → PoC → turnkey migration, conversion tools               | Full consulting and design for critical systems                         | Accelerated onboarding + operator communication channels            |
| **Billing and currency**     | UAH, monthly/contract; Pay-as-you-go/fixed pools                     | UAH/contract; enterprise-calculation "for the system"                   | UAH, monthly; convenient billing from the operator                  |
| **Scenarios where stronger** | DRaaS between UA↔EU, mixed workloads, fast vDC build                 | Critical systems, SAP/ERP, high SLAs/compliance                         | Cloud + networks/telecom, fast branch/office connectivity           |
| **Support**                  | 24/7, Ukrainian/English, dedicated managers                          | 24/7 L2/L3 + architects for enterprise cases                            | 24/7 NOC, short escalation path through the operator                |

### Which global and Ukrainian platform would we choose to deploy our own cloud server:

>Performed by Hubar Maksym:

#### For a global platform, I choose AWS (Amazon Web Services) because:

As someone who has already had experience with this platform, I consciously choose AWS because it is here that mature managed services, operational reliability, and speed of change are best combined. In most real projects, “time-to-value” weighs more than the theoretical “instance price”: when you assemble a VPC with a multi-zone network topology, balancer, container orchestrator, managed database, WAF/Shield, Secrets, centralized auditing, and clear access policies from one vendor in a day, this strategically reduces opex risks and quickly brings business value. It is in AWS that this “pains” the least, because the ecosystem with IAM, Organizations/SCP, Control Tower, CloudTrail, GuardDuty, Config is really interconnected and well documented. Azure is strong for Microsoft-oriented landscapes (AD, M365, Windows workloads), GCP is brilliant in data/ML scenarios and network stack, but for a universal web backend with a classic DevSecOps lifecycle, AWS often offers the fewest compromises.

I like that in AWS Multi-AZ is the norm for almost everything: from RDS to ECS/EKS/ALB. If I say production, I want the basic fault tolerance not to be a “hand-assembled scheme” from a bunch of third-party tools. And another important argument is scale and network: Route 53 + CloudFront + Global Accelerator and edge locations allow you to reduce latency to customers without fanaticism, and this is often a cheaper way to “bring up availability and speed” than to tighten the infrastructure.

AWS is also convincing with security and compliance: KMS/HSM, IAM with conditions/timescales, demarcation via SCP, account catalogs via Organizations — all this allows you not to heroically “invent standards”, but to build them in a repeatable form. In total, this reduces the risks of human error and allows you to scale the team calmly.

#### How it looks in architecture:
I create a separate AWS Organization with production/staging accounts, centralize logging via CloudTrail/CloudWatch, manage access via IAM Identity Center (SAML/OIDC). In each account — VPC with two private and two public subnets in two AZs. Traffic enters via ALB, the application goes either to ECS Fargate (when I want a fully managed runtime without EC2), or to ASG with EC2 (when I need fine-grained control or non-standard agents/binaries). Images are in ECR. The database is RDS PostgreSQL Multi-AZ, I enable backups via AWS Backup with a separate backup vault and retention policies, and for static artifacts — S3, where you can immediately enable object lock (WORM) for immutable backups. Secrets — in Secrets Manager. On the perimeter — AWS WAF + AWS Shield (with default rule groups against bot/DDoS).

>Performed by Bilous Maya:

#### For the Ukrainian platform, I choose GigaCloud because:
For work environments where UA/EU data residency, UAH billing, local support are critical and where most services are regular IaaS (VM, network, S3 storage), GigaCloud shows a healthy balance. Under the hood is VMware Cloud Director, hence isolation via org VDC, Edge-gateway, understandable NAT/Firewall/VPN, and also Veeam Cloud Connect for BaaS/DRaaS with immutable backups — something that actually “saved the day”. This is a quick lift-&-shift for on-prem, and when DR is needed in the EU — you can build a simple replication scheme. For a large number of businesses, this is a fair compromise: you manage the VMs yourself (Linux/Windows), but the network, backups, storage, DR — are from a provider of mature, standard tools.

It is important to me that support is really available, you speak Ukrainian, and the bill is in hryvnia. This removes organizational barriers when you need to quickly coordinate changes or get rDNS/BGP/bandwidth, and also not fight with the payment infrastructure of foreign providers. Yes, compared to AWS/Azure/GCP, there are fewer “managed” services here: PostgreSQL/WAF/Observability will have to be built independently (VMs or managed appliances). But if the requirements are IaaS + DR and local presence is important, then GigaCloud provides less friction and allows you to be productive “here and now”.

#### What does it look like in architecture:

I create an Org VDC, raise an Edge-gateway, build two networks (public/private) and FW/NAT rules. Deployment: 2× app-VM (Docker/Podman or systemd-services) in a private network + 1× PostgreSQL-VM (or 2× with synchronous replication). Statics and backups — to S3-compatible storage. For BaaS/DR — Veeam with daily increments and immutability policy. VPN for the team — IPSec on Edge or OpenVPN/WireGuard on a separate VM. Monitoring — Prometheus/Grafana or Zabbix (agents on VM), logging — filebeat/Vector + S3/Elasticsearch. If you need “cold DR” in the EU — I replicate backups to the European GigaCloud/partner’s DC and check regular DR tests.

From a financial point of view, the scenario is transparent: several medium-sized VMs, 100–300 GB disks, S3 for backups and Veeam traffic give a bill within 6–15 thousand UAH/month (depending on CPU/RAM/disks and DR). For most Ukrainian companies, this is a manageable and predictable budget with local support.

---

>Performed by Bilous Maya:

#### Conclusions: In Lab 2, we reviewed global and Ukrainian clouds, compared them, and systematized the selection criteria. For AWS, Azure, and GCP, we formed a normalized set of criteria from over ten dimensions — regions and Multi-AZ/SLA, network and balancing, compute models (VM/containers/serverless), managed DB and storage, security/IAM and compliance, monitoring and logging, ML/AI stack, cost management, support, and operational maturity — and based on them, described the positioning of each provider: AWS stands out for its breadth of services and integrity of the operating ecosystem, Azure is a natural choice in Microsoft-centric landscapes (Entra ID/M365/Windows), while GCP has strong advantages in data/ML and the global network layer. Separately, we summarized the current innovative directions that affect architectural solutions: in AWS it is Graviton/Nitro, maturity of Organizations/Control Tower/SCP, strengthening of Backup/WAF/Shield and Bedrock for GenAI; in Azure — Azure OpenAI, Arc for hybrid and confidential compute; in GCP — Vertex AI, evolution of TPU and GKE Autopilot. In the Ukrainian market, we reviewed Internet sources, outlined the top 5 providers and performed a conceptual head-to-head comparison of three competing providers by key parameters: data residency and jurisdiction, DC/SLA level, connectivity and peering, compatibility with VMware/Kubernetes, availability of BaaS/DRaaS, S3-compatible storage, security confirmation, support models and tariff transparency. Conceptually, we are inclined to believe that for global reach, a rich set of managed services, and fast time-to-value, it is advisable to choose AWS (which is consistent with our preferences), while for UA/EU residency requirements and low latency, it is worth considering a proven Ukrainian provider.


























































