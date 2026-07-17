# Data Engineering Specialisation - Block 2: Azure Cloud Fundamentals

Green Bootcamps Data Engineering specialisation, **Block 2 of 3**. This block delivers the mandatory Microsoft **AZ-900** theory and maps every component of the Block 1 local pipeline onto its enterprise Azure equivalent. It is the applied bridge between the local, containerised baseline built in Block 1 and the distributed cloud scaling that follows in Block 3.

## The Programme at a Glance

The full specialisation follows a **4-4-4 framework** across 12 days:

| Block | Days | Focus |
|-------|------|-------|
| Block 1: Local Core Pipelines | 1-4 | Open-source local ingestion, storage, and containerisation |
| **Block 2: Azure Cloud Fundamentals** | 5-8 | Mandatory AZ-900 theory mapped onto the Block 1 architecture (this repo) |
| Block 3: Distributed Cloud Scaling | 9-12 | Spark, Databricks, Delta Lake, Airflow, and Streamlit |

By sandwiching the AZ-900 content directly between the local and cloud implementation phases, abstract cloud concepts (ADLS, ACI, RBAC) become concrete: students recognise each service because they spent the previous week building its local counterpart.

**Key services in Block 2:** Azure Resource Groups, Entra ID (IAM), ADLS Gen2, Azure Container Instances, Azure Advisor.

## The Golden Thread: Retail Pulse

The specialisation is built around a single **continuous capstone project, "Retail Pulse"**, rather than disposable daily exercises. Students carry one cohesive repository across all 12 days. In Block 2 they lift the local baseline into the cloud: mapping the containerised architecture to Azure assets, provisioning secure storage and networks, securing access with Entra ID and RBAC, and governing cost, all while preparing for the AZ-900 exam.

## Daily Rhythm

Each day follows the same 4-hour structure, reflected in the day's materials:

1. **Hour 1 - Core Theory & Architecture** (`.pptx` lecture deck): the day's official AZ-900 module, concepts, and trade-offs.
2. **Hours 2-3 - Guided Lab** (guided lab `.pdf`): hands-on Azure provisioning that extends the Retail Pulse capstone.
3. **Hour 4 - Scenario Challenge & QA Clinic** (scenario worksheet `.pdf`): a production-style failure drill and troubleshooting exercise.

## Contents

### Day 5 - Cloud Architecture
Official AZ-900 Module 1: core tenets of cloud computing (high availability, scalability, elasticity, agility, fault tolerance), Azure geographies, region pairs, availability zones, and resource groups. Students map every Block 1 local component to an Azure asset (Local Partitioned Storage to ADLS Gen2; Local Postgres to Azure SQL Database) and design a compliant multi-region architecture under budget.
- `Day5_Cloud_Architecture_GreenBootcamps.pptx` - Lecture slides
- `Day 5 - Guided Lab Retail Pulse.pdf` - Guided lab
- `Day 5 - Scenario Worksheet.pdf` - Scenario worksheet

### Day 6 - Cloud Storage Networks
Official AZ-900 Module 2: Azure Blob Storage service tiers (Hot, Cool, Archive), ADLS Gen2 hierarchical namespaces, Azure Files, Virtual Networks, and firewall configuration. Students initiate their Azure Free Trial, establish a secure root Resource Group, provision an ADLS Gen2 account with network firewall rules, and design cost-saving lifecycle retention policies.
- `Day6_Cloud_Storage_Networks_GreenBootcamps.pptx` - Lecture slides
- `Day 6 - Guided Lab Retail Pulse.pdf` - Guided lab
- `Day 6 - Scenario Worksheet.pdf` - Scenario worksheet

### Day 7 - Compute Identity RBAC
Official AZ-900 Module 3: Azure compute offerings (Virtual Machines, App Services, Azure Container Instances, Azure Kubernetes Service) and security perimeters via Entra ID and Role-Based Access Control (RBAC). Students secure their storage layer with service principals and scoped SAS tokens, then run a trade-off evaluation of ACI versus AKS.
- `Day7_Compute_Identity_RBAC_GreenBootcamps  .pptx` - Lecture slides
- `Day 7 - Guided Lab Retail Pulse.pdf` - Guided lab
- `Day 7 - Scenario Worksheet .pdf` - Scenario worksheet

### Day 8 - Governance Cost AZ900
Official AZ-900 Module 4: Azure Cost Management, Total Cost of Ownership (TCO), Service Level Agreements (SLAs), compliance lifecycles, and the AZ-900 exam framework. Students run full-length mock exams, configure real-time cost alerts, and trace cost anomalies using Azure Advisor to reach certification readiness.
- `Day8_Governance_Cost_AZ900_GreenBootcamps  .pptx` - Lecture slides
- `Day 8 Guided Lab.pdf` - Guided lab
- `Day 8 - Scenario Worksheet .pdf` - Scenario worksheet

## How to Use This Block

1. Open the day's **slide deck** (`.pptx`) to cover the AZ-900 module and core concepts.
2. Work through the **guided lab** (`.pdf`) to provision the Azure layer of your Retail Pulse pipeline hands-on.
3. Tackle the **scenario worksheet** (`.pdf`) to test your understanding against a production-style failure.

Carry the same repository forward each day. By the end of Block 2 you will have provisioned cloud security frameworks and storage topologies for Retail Pulse and reached AZ-900 certification readiness, ready to scale into distributed compute in Block 3.

## Repository Layout

```
DE_Specialization_Block_2/
├── Day 5 - Cloud Architecture/
├── Day 6 - Cloud Storage Networks/
├── Day 7 - Compute Identity RBAC/
└── Day 8 - Governance Cost AZ900/
```

The curriculum proposal PDF documents the full 12-day specialisation and the reasoning behind the 4-4-4 structure.
