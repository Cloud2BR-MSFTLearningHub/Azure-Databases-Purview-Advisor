# Azure SQL Managed Instance – News & Updates

Costa Rica

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-07-17

----------

> This page includes selected historical highlights, not a complete or continuously updated release history. Check Microsoft's [current release notes](https://learn.microsoft.com/azure/azure-sql/managed-instance/doc-changes-updates-release-notes-whats-new) for feature status, update policy, and regional availability.

> [!TIP]  
> For technical deep dives and product team insights, visit the [Azure SQL Blog](https://techcommunity.microsoft.com/t5/azure-sql-blog/bg-p/AzureSQLBlog).

<details>
<summary><b>List of References</b> (Click to expand)</summary>

- [What’s New in Azure SQL Managed Instance](https://learn.microsoft.com/azure/azure-sql/managed-instance/doc-changes-updates-release-notes-whats-new)
- [Azure SQL Managed Instance Updates – Ignite 2024](https://techcommunity.microsoft.com/blog/azuresqlblog/azure-sql-managed-instance-updates-%E2%80%93-msignite-2024/4305772)
- [Azure SQL Documentation](https://learn.microsoft.com/azure/azure-sql/)
- [Azure Updates – SQL](https://azure.microsoft.com/updates/?product=sql-managed-instance)

</details>

<details>
<summary><b>Table of Content</b> (Click to expand)</summary>

- [Selected current updates](#selected-current-updates)
- [Historical announcements](#historical-announcements)
  - [Microsoft Build 2025](#microsoft-build-2025)
  - [May 2025 Release](#may-2025-release)
  - [Microsoft Ignite 2024](#microsoft-ignite-2024)
  - [Microsoft Build 2024](#microsoft-build-2024)
- [Feature Highlights](#feature-highlights)
  - [High Availability & Disaster Recovery](#high-availability--disaster-recovery)
  - [Security & Compliance](#security--compliance)
  - [Developer Productivity](#developer-productivity)
- [Best Practices](#best-practices)

</details>

## Selected current updates

- **SQL Server 2025 update policy:** Generally available since March 2026; evaluate compatibility and supported features before changing policy.
- **Next-gen General Purpose:** Generally available since November 2025. Zone redundancy became generally available in November 2026 where the required regional storage support is available.
- **Vector capabilities:** Generally available for the Always-up-to-date policy since September 2026; vector index and search are in preview with the SQL Server 2025 policy.

See the [release notes](https://learn.microsoft.com/azure/azure-sql/managed-instance/doc-changes-updates-release-notes-whats-new) for details and changes.

## Historical announcements

### Microsoft Build 2025

- **Always-Up-to-Date Update Policy**: New opt-in policy allows access to the latest SQL engine features as soon as they’re available in Azure. Ideal for teams building with cutting-edge capabilities.  
- **Modernization Advisor**: A new portal-based tool helps assess cost savings and performance benefits when migrating from SQL Server VMs to SQL Managed Instance.

### May 2025 Release

- **Vector and JSON Data Types (Preview)**: Native support for vector search and JSON data types enables AI-powered applications and modern data modeling.  
- **Flexible Memory Configuration**: Choose memory allocation for General Purpose tier based on workload needs, improving cost efficiency.

### Microsoft Ignite 2024

- **General Availability of Instance Pools**: Create cost-effective 2 vCore instances with fast provisioning and flexible scaling. Ideal for small workloads.  
- **Fabric Mirroring (Preview)**: Seamlessly replicate operational data into Microsoft Fabric OneLake for analytics and AI—no ETL required.  
- **Free SQL MI Offer (Expanded)**: Broader eligibility for free-tier SQL Managed Instances, including Dev/Test and Visual Studio subscriptions.

### Microsoft Build 2024

- **Managed Instance Link Enhancements**: Improved bidirectional replication between SQL Server 2022 and SQL MI for hybrid DR and migration scenarios.  
- **SDK-Style SQL Projects**: Support for cross-platform CI/CD pipelines using Microsoft.Build.Sql in Azure Data Studio and VS Code.

## Feature Highlights

### High Availability & Disaster Recovery

- Built-in HA with 99.99% SLA.  
- Zone-redundant configurations and auto-failover groups.  
- Managed Instance Link for hybrid DR with SQL Server 2022.

### Security & Compliance

- Microsoft Entra ID (formerly Azure AD) integration.  
- Endpoint policies for subnet-level access control.  
- Advanced threat protection and auditing.

### Developer Productivity

- Native support for vector search, JSON, and regular expressions.  
- SDK-style SQL projects for DevOps pipelines.  
- Database Watcher for deep performance insights.

## Best Practices

- **Choose the right update policy**: Compare Always-up-to-date and available SQL Server version policies, including SQL Server 2025, against compatibility and feature requirements.
- **Use Instance Pools** to optimize cost for small workloads.  
- **Enable Fabric Mirroring** to unlock real-time analytics without ETL.  
- **Secure your subnet** with endpoint policies and private IPs.  
- **Monitor performance** using Database Watcher and Azure Monitor.  
- **Use Modernization Advisor** to evaluate migration from SQL Server VMs.

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1282-limegreen" alt="Total views">
  <p>Refresh Date: 2025-07-17</p>
</div>
<!-- END BADGE -->
