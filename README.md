# FinOps Cost Aggregator

**Multi-Cloud Cost Management Platform with Anomaly Detection**

Aggregate, analyze, and alert on cloud costs across AWS, Azure, and GCP. Detect spending anomalies, enforce budgets, and generate executive-ready reports.

## Features

- **Multi-Cloud Aggregation**: Unified cost view across AWS Cost Explorer, Azure Cost Management, and GCP Cloud Billing
- **Anomaly Detection**: Statistical analysis to detect unusual spending patterns
- **Budget Monitoring**: Configurable budget thresholds with multi-channel alerts
- **Chargeback Reports**: HTML, CSV, and JSON reports for cost allocation
- **Zero Stored Credentials**: Uses OIDC federation, Managed Identity, and Workload Identity

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    FinOps Cost Aggregator                        │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │ AWS Cost     │  │ Azure Cost   │  │ GCP Cloud    │          │
│  │ Explorer     │  │ Management   │  │ Billing      │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│  ┌──────┴───────┐  ┌──────┴───────┐  ┌──────┴───────┐          │
│  │ OIDC/SSO     │  │ Managed ID   │  │ Workload     │          │
│  │ Federation   │  │              │  │ Identity     │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│         └────────────────┴────────────────┘                    │
│                          │                                      │
│                    ┌─────┴─────┐                                │
│                    │ Aggregator │                               │
│                    │   Engine   │                               │
│                    └─────┬─────┘                                │
│                          │                                      │
│         ┌────────────────┼────────────────┐                    │
│         │                │                │                    │
│  ┌──────┴──────┐  ┌──────┴──────┐  ┌──────┴──────┐            │
│  │  Anomaly    │  │   Budget    │  │  Reporter   │            │
│  │  Detection  │  │   Monitor   │  │ (HTML/CSV)  │            │
│  └──────┬──────┘  └──────┬──────┘  └─────────────┘            │
│         │                │                                      │
│         └────────┬───────┘                                      │
│                  │                                              │
│  ┌───────────────┴───────────────┐                             │
│  │         Alerting              │                             │
│  │  Slack │ Email │ PagerDuty   │                             │
│  └───────────────────────────────┘                             │
└─────────────────────────────────────────────────────────────────┘
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/lvonguyen/finops-aggregator.git
cd finops-aggregator

# Build
go build -o bin/aggregator ./cmd/aggregator

# Configure
cp configs/config.yaml.example configs/config.yaml
# Edit with your account details

# Run dry-run
./bin/aggregator --dry-run --cloud all

# Generate HTML report
./bin/aggregator --format html --start 2024-01-01 --end 2024-01-31
```

## Configuration

```yaml
# configs/config.yaml
aws:
  enabled: true
  role_arn: arn:aws:iam::123456789012:role/finops-reader
  region: us-east-1

azure:
  enabled: true
  tenant_id: ${AZURE_TENANT_ID}
  use_msi: true

gcp:
  enabled: true
  billing_account: 01ABC2-DEF345-GH6789

budgets:
  - name: "Total Monthly"
    provider: all
    monthly_limit: 25000
    alert_at: [75, 90, 100]

anomaly:
  enabled: true
  deviation_threshold: 25  # Alert if 25% above average
```

## Authentication

### AWS (OIDC Federation)
```bash
# Uses OIDC token exchange - no stored keys
export AWS_ROLE_ARN=arn:aws:iam::123456789012:role/finops-reader
```

### Azure (Managed Identity)
```bash
# Uses system-assigned managed identity
export AZURE_TENANT_ID=your-tenant-id
```

### GCP (Workload Identity Federation)
```bash
# Uses WIF for credential-less access
export GCP_WIF_CONFIG_PATH=/path/to/wif-config.json
```

## Anomaly Detection

The aggregator uses statistical analysis to detect unusual spending:

1. **Historical Analysis**: Calculates mean and standard deviation over lookback period
2. **Threshold Detection**: Alerts when current spend exceeds threshold
3. **Z-Score Analysis**: Identifies statistically significant deviations
4. **Minimum Cost Filter**: Ignores noise from low-cost services

## Reports

### HTML Report
Beautiful, executive-ready reports with charts and tables:
- Total cost summary
- Cost breakdown by provider/service/region
- Anomaly highlights
- Budget status

### CSV Export
Raw data for further analysis in Excel/Tableau:
- All cost entries with full dimensions
- Suitable for pivot tables

### JSON Output
Machine-readable for integration with other tools:
- Full structured data
- API-friendly format

## Project Structure

```
finops-aggregator/
├── cmd/aggregator/main.go      # CLI entrypoint
├── internal/
│   ├── aggregator/             # Core aggregation logic
│   ├── config/                 # Configuration management
│   ├── providers/
│   │   ├── aws/                # AWS Cost Explorer
│   │   ├── azure/              # Azure Cost Management
│   │   └── gcp/                # GCP Cloud Billing
│   └── reporter/               # Report generation
├── configs/
│   └── config.yaml             # Configuration file
└── README.md
```

## Interview STAR Story

**Situation**: Organization had no visibility into cross-cloud spend, leading to budget overruns and surprise bills.

**Task**: Build unified cost visibility with proactive alerting before budget thresholds are exceeded.

**Action**:
- Designed multi-cloud aggregator using native billing APIs
- Implemented statistical anomaly detection for early warning
- Built budget monitoring with Slack/email integration
- Used credential-less auth (OIDC/MSI/WIF) for security

**Result**:
- 15% cost reduction through visibility into unused resources
- Zero surprise budget overruns after implementation
- Executive dashboard reduced monthly reporting from 4 hours to 15 minutes

## Contact

**Author:** Liem Vo-Nguyen  
**Email:** liem@vonguyen.io  
**LinkedIn:** linkedin.com/in/liemvn

