# Integrating Azure Cache for Redis with Microsoft Purview

> **Azure Cache for Redis retirement:** Enterprise and Enterprise Flash retire March 31, 2027; Basic, Standard, and Premium retire September 30, 2028. Plan migration to Azure Managed Redis and check tier-specific requirements in [Microsoft's retirement FAQ](https://learn.microsoft.com/en-us/azure/azure-cache-for-redis/retirement-faq).

> **Data governance transition:** Microsoft is retiring Purview Unified Catalog and classic Purview data governance capabilities. New Purview data governance accounts can no longer be created; existing capabilities remain in maintenance mode through November 12, 2027. Microsoft is consolidating data governance in Fabric. Evaluate your requirements and [Microsoft's transition guidance](https://aka.ms/DG-Deprecation); do not assume feature-for-feature equivalence. This notice does **not** retire Microsoft Purview data security or compliance capabilities.


Costa Rica

[![Microsoft Purview](https://img.shields.io/badge/Microsoft-Purview-blue)](https://learn.microsoft.com/en-us/azure/purview/) [![Azure Cache for Redis](https://img.shields.io/badge/Azure-Redis-blue)](https://learn.microsoft.com/en-us/azure/redis/)

Last updated: 2026-12-06

---

## Plan data governance

For an existing Purview data governance account, review the connector and its
prerequisites before connecting this source. New data governance accounts cannot
be created. For new solutions and transitions, evaluate Microsoft Fabric and the
transition guidance above against your specific requirements.

- [Data Map source and capability matrix](https://learn.microsoft.com/en-us/purview/data-map-data-sources)

Azure Cache for Redis is not listed as a built-in source in Microsoft's Data Map support matrix. Do not assume a native connector exists; confirm the current options with Microsoft for your specific deployment.

The matrix distinguishes metadata scanning, automatic classification, sensitivity
labels, policies, and lineage. A scan or catalog entry does not automatically grant
the other capabilities. Confirm supported versions, authentication, networking,
integration runtime, and permissions in the relevant connector documentation.
Microsoft Purview **Unified Catalog** is not Azure Databricks **Unity Catalog**.

## Protect data and prevent loss

Use the database's supported identity, access-control, encryption, and auditing
features to protect database data. Microsoft Purview DLP applies to
[supported DLP locations](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp),
such as supported Microsoft 365 services, devices, and Fabric or Power BI
workspaces. Do not assume a Purview DLP policy can directly target or mask
database tables, rows, or columns merely because the database is cataloged.
Evaluate DLP for supported destinations where data is used or shared.

## Operate and estimate costs

- Assign owners for the database, data governance, security, and incident response.
- Apply least privilege and review connectivity, credentials, logs, and access regularly.
- Test coverage and transition plans in a nonproduction environment.
- Check current product pricing, eligibility, and consumption in the
  [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
  and relevant Microsoft documentation; costs depend on the chosen services and usage.

<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1282-limegreen" alt="Total views">
  <p>Refresh Date: 2025-07-17</p>
</div>
<!-- END BADGE -->
