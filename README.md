# System Table Audit Dashboard

A Databricks Asset Bundle that deploys a Lakeview dashboard for security auditing and anomaly detection using `system.access.audit` logs.

> **[Korean version (한국어)](README_ko.md)**

## Overview

This dashboard provides comprehensive security monitoring by analyzing Databricks audit logs (`system.access.audit`). It detects unauthorized access attempts, suspicious activity patterns, and configuration changes across your workspaces over the last 90 days.

![System Table Audit Dashboard](docs/images/dashboard_screenshot.png)

The dashboard is organized into two main pages:

### UC & Data Access

| Widget | Description |
|--------|-------------|
| Repeated Unauthorized UC Data Requests | Detects repeated failed data access attempts within 60-minute windows |
| Repeated Unauthorized UC Requests | Failed Unity Catalog requests aggregated by time window |
| High Number of Read/Writes | Anomalous read/write patterns detected in time windows |
| Unauthorized UC Requests (90 days) | Daily trend of failed UC requests |
| Unauthorized UC Data Requests (90 days) | Daily trend of failed data access attempts |

### Account & Workspace

| Widget | Description |
|--------|-------------|
| Account Settings Changes | Account-level configuration modifications |
| Changes to Admin Users | Admin privilege grants/revocations |
| Changes to Workspace Configuration | Workspace setting edits |
| Data Downloads from Control Plane | File download events from the control plane |
| Databricks Access to Customer Workspaces | Databricks support access events |
| Failed Login Attempts (90 days) | Daily failed login trend |
| Repeated Failed Login Attempts | Burst detection of failed logins in time windows |
| IP Access List Failures (90 days) | IP-based access control violations |
| Potential Privilege Escalation (90 days) | Permission-related changes that may indicate escalation |

## Data Sources

All queries are based on the `system.access.audit` table with timestamps converted to KST (Asia/Seoul). The dashboard joins audit data with workspace metadata for workspace name resolution.

## Project Structure

```
System_Table_Audit_Dashboard/
├── databricks.yml                                      # DAB bundle config (dev/prod targets)
├── resources/
│   └── system_table_audit_dashboard.yml                # Lakeview dashboard resource
└── src/
    └── system_table_audit_dashboard.lvdash.json        # Lakeview dashboard definition
```

## Getting Started

### Prerequisites

- [Databricks CLI](https://docs.databricks.com/dev-tools/cli/databricks-cli.html) v0.18+
- A Databricks Workspace with Unity Catalog enabled
- Read access to `system.access.audit`
- A SQL Warehouse for dashboard queries

### Configuration

1. Set up Databricks CLI authentication:
   ```bash
   databricks configure
   ```

2. Update the workspace host in `databricks.yml`:
   ```yaml
   workspace:
     host: https://<your-workspace>.cloud.databricks.com
   ```

3. Update the `warehouse_id` in `resources/system_table_audit_dashboard.yml` to match your SQL Warehouse.

### Deploy & Run

```bash
# Deploy to development
databricks bundle deploy --target dev

# Deploy to production
databricks bundle deploy --target prod
```

After deployment, open the dashboard in your Databricks workspace under **Lakeview Dashboards**.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Notes

- All timestamps are converted from UTC to KST (Asia/Seoul) for display
- The dashboard covers the last 90 days of audit log data
- Tested on Databricks Serverless SQL Warehouses
