# Companies & Banks Using the Target Architecture
## Real-World Adoption of Open Source Data Lakehouse + AI Platforms

---

## Technology Giants & Tech Companies

### Netflix
- **Origin of Apache Iceberg** - Created internally by Ryan Blue and Dan Weeks
- **Scale:** Petabyte-scale data lakehouse
- **Stack:** Apache Iceberg, Spark, Trino
- **Use Cases:** Content recommendations, streaming analytics, ML model training
- **Source:** Iceberg open-sourced and donated to Apache in 2018

### Apple
- **Stack:** Apache Iceberg for data lakehouse
- **Role:** Active contributor to Iceberg community
- **Use Cases:** Large-scale analytics, ML workloads
- **Source:** Industry reports and Apache Iceberg community

### Airbnb
- **Stack:** Apache Iceberg, Spark
- **Use Cases:** Data warehouse modernization, ML feature engineering
- **Migration:** From Hive to Iceberg for better performance
- **Source:** Engineering blogs and conference presentations

### LinkedIn
- **Stack:** Trino (Presto), Apache Iceberg
- **Use Cases:** Interactive analytics, data discovery
- **Scale:** Exabyte-scale data platform
- **Source:** Engineering blogs

### Uber
- **Stack:** Apache Hudi (created at Uber), also uses Iceberg
- **Use Cases:** Real-time data ingestion, ML pipelines
- **Scale:** Processes billions of events daily
- **Source:** Uber Engineering blog

### Lyft
- **Stack:** Trino, Apache Iceberg
- **Use Cases:** Analytics, ML model training
- **Migration:** Migrated from Hive to modern lakehouse
- **Source:** Conference presentations

### Stripe
- **Stack:** Trino
- **Use Cases:** Financial analytics, fraud detection
- **Source:** Starburst case studies

### Salesforce
- **Stack:** Trino
- **Use Cases:** Customer analytics, data integration
- **Source:** Industry reports

---

## Major Banks & Financial Institutions

### Capital One
- **Stack:** Kubernetes, Apache Flink, Open Source technologies
- **Achievement:** First US bank to go 100% cloud-native (2020)
- **Scale:** 12,000+ technology staff
- **Key Metrics:**
  - Time to deploy new app: Quarter → 2 weeks
  - Cost savings: "Easily triple, quadruple" without Kubernetes
- **AI/ML:** Over 80,000 big data experiments annually
- **Open Source:** Contributed to 100+ open source projects
- **Source:** Kubernetes case study, Bain & Company report

### Goldman Sachs
- **Stack:** Apache Iceberg, Databricks Unity Catalog, Legend
- **Platform:** "Legend Lakehouse" - proprietary data governance platform
- **Use Cases:** Research data management, risk analytics, trading
- **Key Features:**
  - Open table format (Apache Iceberg)
  - Open catalog format (Unity Catalog)
  - Vendor neutrality
- **Source:** Databricks Data + AI Summit presentation

### JPMorgan Chase
- **Stack:** Kubernetes, Cloud-native architecture
- **AI Leadership:** Ranked #1 in banking AI adoption
- **Cloud Migration:** 75% of data, 70% of apps to cloud by end of 2024
- **AI Team:** 140,000 employees using LLM Suite
- **Open Source:** Active in Fintech Open Source Foundation
- **Source:** CIO Dive, Evident AI report

### Wells Fargo
- **Stack:** Kubernetes, Enterprise Open Source Data Science Platform
- **AI Platform:** Tachyon (proprietary LLM platform)
- **Cloud Strategy:** Hybrid private/public multi-cloud (Azure + GCP)
- **Key Products:**
  - Fargo™ virtual assistant (21M+ interactions)
  - Customer Engagement Engine (CEE)
- **AI Talent:** Among top 3 banks employing AI workforce
- **Source:** Wells Fargo annual reports, Axios, CIO.com

### DBS Bank (Singapore)
- **Stack:** Data Lakehouse, Kubernetes, Microservices
- **Scale:** 
  - 160M transactions daily
  - 1,500+ AI models in production (2024)
  - 370+ AI use cases deployed
- **Cloud:** 90% of applications on hybrid cloud
- **AI Value:** SGD 750M ($563M USD) economic value from AI (2024)
- **Key Achievement:** Reduced AI time-to-value from 18 months → 2-3 months
- **Source:** DBS Annual Report, McKinsey case study

### Nomura (Japan)
- **Stack:** MinIO, Dremio, Apache Iceberg
- **Challenge:** Legacy Hadoop struggled with 1.8B rows daily
- **Results:**
  - 13.9% performance improvement
  - 500,000+ queries daily
  - Improved platform stability
- **Migration:** Hadoop → Modern data lakehouse
- **Source:** MinIO case study

### Bank of the East (Japan)
- **Stack:** MinIO, Dremio
- **Migration:** Hadoop replacement project
- **Source:** MinIO blog, Subsurface conference

### Canadian Bank (Anonymous)
- **Stack:** MinIO (dual-site active-active replication)
- **Results:**
  - 50% reduction in storage footprint
  - Doubled storage capacity
  - 60% cost reduction
  - 30% improvement in ML task performance
- **Use Cases:** Canadian Banking Analytics, International Banking Analytics
- **Source:** MinIO case study - "Bank of the North"

### Financial Services Firm (Anonymous - Multi-national)
- **Stack:** MinIO, HashiCorp Vault, KES
- **Industry:** Digital banking and fintech
- **Use Cases:** CDRs, customer documents, transaction histories
- **Compliance:** GDPR, PCI-DSS, HIPAA
- **Source:** Ksolves case study

---

## Other Notable Companies

### Bloomberg
- **Stack:** Apache Iceberg
- **Use Cases:** Financial data analytics
- **Source:** Industry reports

### Tencent
- **Stack:** Apache Iceberg
- **Role:** Active community contributor
- **Source:** Apache Iceberg community

### Exness (Trading Platform)
- **Stack:** MinIO
- **Scale:** Petabytes of trading data
- **Traffic Peaks:** 200 Gbps
- **Use Cases:** AI workflows, disaster recovery
- **Source:** MinIO case study

### Microblink (AI Company)
- **Stack:** MinIO
- **Use Cases:** Image detection, identity verification
- **Migration:** Repatriated compute and storage from cloud
- **Source:** MinIO case study

### Kobiton (Mobile Testing)
- **Stack:** MinIO
- **Use Cases:** Mobile app testing platform
- **Source:** MinIO case study

### Symphony (Financial Messaging)
- **Backed by:** Goldman Sachs, JPMorgan, Morgan Stanley, Bank of America, Citi, Deutsche Bank, HSBC, UBS, Wells Fargo, and 15+ major banks
- **Users:** 310,000+ licensed users across 290+ companies
- **Stack:** Google Cloud, Kubernetes
- **Source:** Google Cloud case study

---

## Key Technology Vendors Using the Stack

### Databricks
- **Stack:** Apache Iceberg (acquired Tabular), Delta Lake
- **Action:** Acquired Tabular (Iceberg creators' company) in 2024
- **Strategy:** Promoting Iceberg alongside Delta Lake

### Snowflake
- **Stack:** Apache Iceberg (native support)
- **Product:** Polaris Catalog
- **Announcement:** Native Iceberg support for cross-platform compatibility

### Starburst
- **Stack:** Trino, Apache Iceberg
- **Product:** Galaxy platform
- **Customers:** Netflix, Lyft, Salesforce, and many others

### Dremio
- **Stack:** Apache Iceberg, MinIO
- **Customers:** Nomura, Bank of the East
- **Product:** Data lakehouse platform

---

## Summary Table: Bank Adoption

| Bank | Stack Components | Key Achievement |
|------|-----------------|-----------------|
| **Capital One** | Kubernetes, Flink, Open Source | First 100% cloud-native US bank |
| **Goldman Sachs** | Iceberg, Unity Catalog, Legend | Legend Lakehouse platform |
| **JPMorgan Chase** | Kubernetes, Cloud-native | #1 in banking AI adoption |
| **Wells Fargo** | Kubernetes, Open Source DS Platform | Fargo™ AI assistant |
| **DBS Bank** | Data Lakehouse, Kubernetes | 1,500+ AI models in production |
| **Nomura** | MinIO, Dremio, Iceberg | 500K+ queries daily |

---

## Why These Companies Chose This Architecture

### Common Drivers:
1. **Cost Reduction** - 40-60% savings vs proprietary solutions
2. **Vendor Independence** - Avoid lock-in with open standards
3. **AI/ML Readiness** - Native support for modern ML workflows
4. **Elastic Scalability** - Kubernetes-based auto-scaling
5. **Multi-Engine Support** - Query with Spark, Trino, Flink, etc.
6. **Cloud Portability** - Run on-prem, hybrid, or multi-cloud

### Key Benefits Realized:
- **Storage Efficiency** - 85% usable vs 33% with HDFS 3x replication
- **Time to Market** - New apps in weeks vs quarters
- **AI Deployment** - Model deployment in hours vs weeks
- **Query Performance** - Sub-second planning on petabyte tables

---

## References

1. [Netflix & Apache Iceberg](https://softwareengineeringdaily.com/2024/03/07/iceberg-at-netflix-and-beyond-with-ryan-blue/)
2. [Capital One Kubernetes Case Study](https://kubernetes.io/case-studies/capital-one/)
3. [Goldman Sachs Legend Lakehouse](https://www.databricks.com/dataaisummit/session/learning-goldman-sachs-legend-lakehouse-data-governance)
4. [Nomura MinIO Case Study](https://www.min.io/learn/data-lakehouse-examples)
5. [DBS Bank AI Transformation](https://www.mckinsey.com/about-us/new-at-mckinsey-blog/an-inside-look-at-how-mckinsey-helped-dbs-become-an-ai-powered-bank)
6. [Wells Fargo AI Strategy](https://www.klover.ai/wells-fargo-ai-strategy-analysis-of-dominance-in-financial-services-ai/)
7. [JPMorgan AI Leadership](https://www.ciodive.com/news/jpmorgan-chase-capital-one-ai-adoption-leaders-evident/730208/)
8. [Apache Iceberg Adoption](https://medium.com/@tfmv/how-apache-iceberg-actually-works-64f97fb13c45)

---

*Compiled: February 2026*
*This list represents publicly documented adoption. Many other companies use similar architectures but have not publicly disclosed details.*
