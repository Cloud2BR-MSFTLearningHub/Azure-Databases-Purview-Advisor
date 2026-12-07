# Azure SQL Managed Instance - Overview

Costa Rica

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2025-07-17

----------

> Azure SQL Managed Instance is a managed database service with broad SQL Server compatibility. Assess each workload for supported features and necessary migration changes.

<details>
<summary>List of References</summary>

- [Feature comparison: Azure SQL Database vs. SQL Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/database/features-comparison)
- [SQL Server Agent automation in Managed Instance](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/job-automation-managed-instance)
- [Persisting SQL Agent job history in Managed Instance](https://techcommunity.microsoft.com/blog/azuresqlblog/persisting-sql-agent-job-history-in-managed-instance/386243)
- [Performance baseline guide for migrating to Managed Instance](https://learn.microsoft.com/en-us/data-migration/sql-server/managed-instance/performance-baseline)
- [Best practices for restoring large databases to SQL MI](https://techcommunity.microsoft.com/blog/modernizationbestpracticesblog/database-migrations-to-azure-sql-managed-instance---restore-with-full-and-differ/3157076)

</details>

<details>
<summary>Table of Content</summary>

- [Benefits](#benefits)
- [Use Cases](#use-cases)
- [Sample Code Snippet](#sample-code-snippet)
- [Differences Between Azure SQL Managed Instance and Azure SQL Database](#differences-between-azure-sql-managed-instance-and-azure-sql-database)
- [Implications of Using SQL Server Agent in a Managed Instance](#implications-of-using-sql-server-agent-in-a-managed-instance)
- [Performance Considerations When Migrating Large Databases to Azure SQL Managed Instance](#performance-considerations-when-migrating-large-databases-to-azure-sql-managed-instance)

</details>

## Benefits

- **Simplified Migration**: Allows for easy migration from on-premises SQL Server environments with minimal changes.
- **Managed Service**: Automates routine tasks such as backups, patching, and monitoring, reducing operational overhead.
- **Compatibility**: Supports SQL Server Agent, linked servers, and cross-database transactions, making it suitable for enterprise applications.

## Use Cases

- Ideal for enterprise app migrations from legacy environments.
- Suitable for applications that require SQL Server features not available in Azure SQL Database.

## Sample Code Snippet

```sql
-- Sample SQL code to create a new database in Azure SQL Managed Instance
CREATE DATABASE SampleDatabase;

-- Sample SQL code to create a table
USE SampleDatabase;
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName NVARCHAR(50),
    LastName NVARCHAR(50),
    HireDate DATE
);

-- Sample SQL code to insert data into the table
INSERT INTO Employees (EmployeeID, FirstName, LastName, HireDate)
VALUES (1, 'John', 'Doe', '2023-01-15');
```

## Differences Between Azure SQL Managed Instance and Azure SQL Database

> **Managed Instance** is best for enterprises needing familiar SQL Server behavior and multi-database capabilities with minimal rework.
> These two PaaS options from Azure differ significantly in functionality and ideal use case.

| Feature | Azure SQL Database | Azure SQL Managed Instance |
|--------|---------------------|-----------------------------|
| Deployment | Single database or elastic pool | Managed instance with broad, but not complete, SQL Server compatibility |
| Feature Parity | Database-focused capabilities | Broad instance-level capabilities; check feature-specific limits |
| Cross-Database Queries | Some scenarios use elastic query | Supported within the instance, subject to feature limits |
| SQL Server Agent | Not available; elastic jobs are an alternative | Available with differences and limitations |
| Use Cases | Cloud-native apps | Lift-and-shift of legacy SQL workloads |
| Linked Servers | Unsupported | Supported |

## Implications of Using SQL Server Agent in a Managed Instance

> This support is particularly useful when trying to preserve automation behavior after migration from on-premises environments.
> SQL Server Agent is built into Azure SQL Managed Instance, bringing robust automation capabilities:

- **Job Scheduling**: Automate backups, ETL workflows, maintenance, or monitoring jobs using tried-and-true T-SQL.
- **Migration Benefits**: Existing Agent jobs from on-prem SQL Server can be migrated with few or no changes.
- **Operational Limits**: Managed Instance restricts job history retention (1,000 total records, 100 per job), and certain advanced configurations are not exposed.
- **Workarounds**: Persist job logs externally or leverage native alerting/telemetry in tandem with Azure Monitor or Log Analytics for rich insights.

Review the current [SQL Agent feature comparison](https://learn.microsoft.com/en-us/azure/azure-sql/managed-instance/job-automation-managed-instance) before migrating jobs; not every SQL Server Agent feature is supported.

## Performance Considerations When Migrating Large Databases to Azure SQL Managed Instance

> Fine-tuning post-migration with **Query Store**, **automatic tuning**, and **indexing insights** helps stabilize workloads and improve long-term performance.
> Successfully lifting large enterprise databases to MI requires foresight:

- **Establish a Baseline**: Measure CPU, memory, IOPS, query wait stats, and plan cache usage on source before the move.
- **Choose the Right Tier**:
  - *General Purpose*: Remote storage; good for most workloads.
  - *Business Critical*: Local SSDs; better IOPS and lower latency for heavy OLTP systems.
- **TempDB Monitoring**: Keep an eye on TempDB size, contention, and latency—it’s critical for workloads with sorts, joins, or intermediate result sets.
- **Resource Scaling**: Monitor performance post-migration and scale vCores and memory based on workload pressure.
- **Migration Tactics**:
  - Use **backup/restore to Azure Blob Storage** for full database fidelity.
  - Or use **Azure DMS with continuous sync** for minimal downtime transitions.

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1282-limegreen" alt="Total views">
  <p>Refresh Date: 2025-07-17</p>
</div>
<!-- END BADGE -->
