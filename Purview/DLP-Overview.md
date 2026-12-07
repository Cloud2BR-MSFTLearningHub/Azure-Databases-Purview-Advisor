# Microsoft Purview Data Loss Prevention - Overview

Costa Rica

[![GitHub](https://badgen.net/badge/icon/github?icon=github&label)](https://github.com)
[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/) [Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-12-06

----------

## Microsoft Purview DLP

Microsoft Purview Data Loss Prevention (DLP) identifies and helps protect
sensitive information in [supported locations](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp),
including supported Microsoft 365 services, devices, and Fabric or Power BI
workspaces. Available conditions and actions vary by location and license.
Test policies in simulation before enforcing restrictions.

Microsoft Purview data security and compliance are not part of the announced
retirement of Purview data governance. Cataloging a database does not by itself
apply DLP to its tables or enforce database access controls.

## Power Platform data policies

Power Platform data policies are a separate control. Administrators classify
connectors as **Business**, **Non-Business**, or **Blocked** to govern which
connectors can be used together. These policies do not turn a custom connector
into a Purview content-inspection engine. Review
[connector classification](https://learn.microsoft.com/en-us/power-platform/admin/dlp-connector-classification)
and [custom connector rules](https://learn.microsoft.com/en-us/power-platform/admin/dlp-custom-connector-parity)
before configuring an environment.

## Design and operational checks

- Confirm supported locations, file types, actions, and applicable licensing.
- Review current [policy and rule limits](https://learn.microsoft.com/en-us/purview/dlp-policy-reference)
  instead of assuming limits are identical across locations.
- Use supported database-native identity, access, encryption, and auditing
  controls for database data; evaluate DLP where data is subsequently used or shared.
- Pilot policies, review alerts and false positives, and tune with business owners
  before enforcing them broadly.

