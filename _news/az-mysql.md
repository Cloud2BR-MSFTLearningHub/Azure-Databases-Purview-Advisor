# Azure Database for MySQL – News & Updates

Costa Rica

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

> This page highlights selected announcements, not a complete release history.
> Check the [2026 release notes](https://learn.microsoft.com/en-us/azure/mysql/whats-new/whats-new-2026)
> and [version policy](https://learn.microsoft.com/en-us/azure/mysql/concepts-version-policy)
> for current availability, supported regions, and lifecycle dates.

## Latest Announcements

### November 2026

- **Premium SSD v2 storage (public preview):** Independently scale storage,
  IOPS, and throughput on supported compute sizes and regions.
- **Server rename:** Rename an existing server; plan for the resulting hostname
  change and verify the current prerequisites.
- **MySQL 8.0 to 8.4 pre-upgrade validation (preview):** Use the validation
  option and also perform the additional checks and application regression tests
  recommended by Microsoft.

See the [2026 release notes](https://learn.microsoft.com/en-us/azure/mysql/whats-new/whats-new-2026)
for details and links.

### Version support

Standard support for MySQL 5.7 ended September 30, 2026. Standard support for
MySQL 8.0 ends January 31, 2027. Running servers incur extended-support charges
after their standard support ends. Review the
[version policy](https://learn.microsoft.com/en-us/azure/mysql/concepts-version-policy)
and plan and test upgrades to a supported version.

### Earlier announcements

Microsoft's [Build 2025 announcement](https://techcommunity.microsoft.com/blog/adformysql/build-2025-announcing-key-improvements-in-azure-database-for-mysql/4414405)
covered maintenance, high availability, MySQL version support, and Azure
Functions bindings. Historical preview status or version defaults in an
announcement should not be assumed to remain current.

## Feature Highlights

- **Availability and recovery:** Evaluate same-zone or zone-redundant HA,
  backup redundancy, point-in-time restore, and geo-restore requirements.
  Cross-region read replicas are asynchronous and require an explicit recovery
  action; they are not automatic cross-region HA.
- **Security:** Evaluate Microsoft Entra authentication, encryption, and
  networking options for the selected configuration.
- **Compute and cost:** Choose from the documented Burstable, General Purpose,
  and Memory-Optimized service tiers. Server stop/start can help with scheduled
  idle periods. Azure Functions is a separate serverless application service;
  its MySQL bindings do not make MySQL Flexible Server a serverless tier.

## Best Practices

- Test backups and recovery, including application reconnection and recovery objectives.
- Choose network access and identity controls appropriate to the workload.
- Monitor performance and costs; check current regional availability and pricing.
- Test upgrades and maintenance procedures before production rollout.

### References

- [Flexible Server overview](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/overview)
- [Service tiers](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-service-tiers-storage)
- [High availability](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-high-availability)
- [Read replicas](https://learn.microsoft.com/en-us/azure/mysql/flexible-server/concepts-read-replicas)
- [Azure MySQL pricing](https://azure.microsoft.com/en-us/pricing/details/mysql/)


<!-- START BADGE -->
<div align="center">
  <img src="https://img.shields.io/badge/Total%20views-1282-limegreen" alt="Total views">
  <p>Refresh Date: 2025-07-17</p>
</div>
<!-- END BADGE -->
