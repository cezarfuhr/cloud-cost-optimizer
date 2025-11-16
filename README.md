# Cloud Cost Optimizer

> 🚧 **Project Under Development** | Intelligent cloud cost optimization and FinOps automation platform

## Overview

Enterprise-grade cloud cost optimization platform that analyzes spending across AWS, GCP, and Azure to identify savings opportunities, automate resource rightsizing, and provide actionable FinOps insights. Features automated recommendations, budget alerts, and comprehensive cost allocation with forecasting capabilities.

## Features

### 💰 Cost Analysis & Optimization

- **Multi-Cloud Support** - AWS, Google Cloud, Microsoft Azure
- **Real-time Cost Tracking** - Live monitoring of cloud spending
- **Cost Breakdown** - By service, region, project, tag, and department
- **Trend Analysis** - Historical spending patterns and forecasting
- **Budget Management** - Set budgets and receive proactive alerts
- **Cost Allocation** - Chargeback and showback reporting

### 🎯 Automated Recommendations

- **Idle Resource Detection** - Identify unused EC2, RDS, and storage resources
- **Rightsizing Suggestions** - Optimize instance types based on utilization
- **Reserved Instance Analysis** - RI coverage and purchase recommendations
- **Savings Plans** - Automated savings plan suggestions
- **Storage Optimization** - Identify EBS volumes, S3 lifecycle policies
- **Spot Instance Opportunities** - Find workloads suitable for spot instances

### 📊 Resource Intelligence

- **EC2 Instance Analysis** - CPU, memory, network utilization patterns
- **Database Optimization** - RDS and Aurora rightsizing recommendations
- **Container Cost Analysis** - ECS, EKS, GKE cost breakdown
- **Serverless Optimization** - Lambda, Cloud Functions cost analysis
- **Network Traffic Analysis** - Data transfer cost optimization
- **Storage Efficiency** - S3, GCS, Blob storage optimization

### 🤖 Automation & Actions

- **Auto-Scaling Rules** - Automated instance scheduling (start/stop)
- **Snapshot Cleanup** - Remove old EBS and disk snapshots
- **Elastic IP Management** - Release unused Elastic IPs
- **Load Balancer Optimization** - Identify idle load balancers
- **Tag Enforcement** - Ensure proper cost allocation tagging
- **Policy-Based Actions** - Custom automation rules

### 📈 Forecasting & Planning

- **ML-Based Forecasting** - Predict future costs with machine learning
- **Budget vs Actual** - Compare planned vs actual spending
- **Anomaly Detection** - Alert on unusual spending patterns
- **What-If Analysis** - Scenario planning for infrastructure changes
- **Commitment Analysis** - Optimize RI and Savings Plan commitments

### 🔔 Alerts & Notifications

- **Budget Alerts** - Threshold-based notifications
- **Anomaly Alerts** - Unusual spending pattern detection
- **Slack Integration** - Real-time cost alerts to channels
- **Email Notifications** - Daily/weekly cost reports
- **Webhook Support** - Custom integrations
- **PagerDuty Integration** - Critical cost incident alerting

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Web Dashboard (React)                      │
│  • Cost Analytics  • Recommendations  • Reports             │
└─────────────────┬───────────────────────────────────────────┘
                  │ REST API
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              FastAPI Backend Server                          │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │   Auth     │  │ Cost       │  │Recommendation│           │
│  │  Service   │  │ Analysis   │  │   Engine    │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────┬───────────────────────────────────────────┘
                  │
        ┌─────────┼─────────┐
        │         │         │
        ▼         ▼         ▼
┌───────────┐ ┌──────────┐ ┌──────────┐
│   AWS     │ │   GCP    │ │  Azure   │
│   APIs    │ │   APIs   │ │   APIs   │
│ (Cost     │ │(Billing  │ │(Cost Mgmt│
│ Explorer) │ │   API)   │ │   API)   │
└─────┬─────┘ └────┬─────┘ └────┬─────┘
      │            │            │
      └────────────┼────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                    Data Processing                           │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐            │
│  │  Celery    │  │   Redis    │  │ PostgreSQL │            │
│  │  Workers   │  │   Queue    │  │   (TSDB)   │            │
│  └────────────┘  └────────────┘  └────────────┘            │
└─────────────────────────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│               ML & Analytics Engine                          │
│  ┌────────────┐  ┌────────────┐                             │
│  │  Forecast  │  │  Anomaly   │                             │
│  │   Model    │  │ Detection  │                             │
│  └────────────┘  └────────────┘                             │
└─────────────────────────────────────────────────────────────┘
```

## Repository Structure

```
cloud-cost-optimizer/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── CostDashboard.tsx
│   │   │   ├── RecommendationsList.tsx
│   │   │   ├── ResourceExplorer.tsx
│   │   │   └── BudgetManager.tsx
│   │   ├── pages/
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Analytics.tsx
│   │   │   ├── Recommendations.tsx
│   │   │   └── Settings.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   └── utils/
│   ├── package.json
│   └── vite.config.ts
├── backend/
│   ├── app/
│   │   ├── main.py                    # FastAPI application
│   │   ├── api/
│   │   │   ├── v1/
│   │   │   │   ├── costs.py
│   │   │   │   ├── recommendations.py
│   │   │   │   ├── budgets.py
│   │   │   │   └── reports.py
│   │   │   └── dependencies.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── database.py
│   │   ├── services/
│   │   │   ├── aws/
│   │   │   │   ├── cost_explorer.py
│   │   │   │   ├── ec2_analyzer.py
│   │   │   │   └── s3_analyzer.py
│   │   │   ├── gcp/
│   │   │   │   └── billing_api.py
│   │   │   └── azure/
│   │   │       └── cost_management.py
│   │   ├── ml/
│   │   │   ├── forecasting.py
│   │   │   └── anomaly_detection.py
│   │   ├── workers/
│   │   │   ├── celery_app.py
│   │   │   └── tasks.py
│   │   └── schemas/
│   │       ├── cost.py
│   │       └── recommendation.py
│   └── requirements.txt
├── infrastructure/
│   ├── terraform/
│   │   ├── main.tf
│   │   └── variables.tf
│   └── kubernetes/
│       ├── deployment.yaml
│       └── service.yaml
├── docker/
│   ├── Dockerfile.backend
│   ├── Dockerfile.frontend
│   └── docker-compose.yml
├── scripts/
│   ├── sync_costs.py
│   ├── generate_report.py
│   └── cleanup_old_data.py
└── docs/
    ├── api-reference.md
    ├── cloud-setup.md
    └── deployment-guide.md
```

## Quick Start

### Prerequisites

- Python 3.11+
- Node.js 18+
- Docker & Docker Compose
- AWS/GCP/Azure credentials with billing access

### Local Development

```bash
# Clone repository
git clone https://github.com/cezarfuhr/cloud-cost-optimizer.git
cd cloud-cost-optimizer

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Configure cloud credentials
cp .env.example .env
# Edit .env with your AWS, GCP, Azure credentials

# Start backend services
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Frontend setup (new terminal)
cd frontend
npm install
npm run dev

# Start Celery workers (new terminal)
cd backend
celery -A app.workers.celery_app worker -l info

# Access dashboard
# Frontend: http://localhost:5173
# API docs: http://localhost:8000/docs
```

### Docker Deployment

```bash
# Build and run all services
docker-compose up -d

# View logs
docker-compose logs -f

# Access services
# Frontend: http://localhost:3000
# Backend:  http://localhost:8000
```

## Cloud Provider Setup

### AWS Configuration

```bash
# Create IAM user with cost explorer permissions
aws iam create-user --user-name cost-optimizer

# Attach billing policies
aws iam attach-user-policy \
  --user-name cost-optimizer \
  --policy-arn arn:aws:iam::aws:policy/ViewOnlyAccess

aws iam attach-user-policy \
  --user-name cost-optimizer \
  --policy-arn arn:aws:iam::aws:policy/AWSSavingsPlansReadOnlyAccess

# Create access keys
aws iam create-access-key --user-name cost-optimizer
```

Required AWS permissions:
- `ce:GetCostAndUsage`
- `ce:GetReservationUtilization`
- `ce:GetSavingsPlansCoverage`
- `ec2:Describe*`
- `rds:Describe*`
- `s3:ListBucket`

### GCP Configuration

```bash
# Enable required APIs
gcloud services enable cloudbilling.googleapis.com
gcloud services enable compute.googleapis.com

# Create service account
gcloud iam service-accounts create cost-optimizer \
  --display-name="Cost Optimizer Service Account"

# Grant billing viewer role
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:cost-optimizer@PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/billing.viewer"

# Download credentials
gcloud iam service-accounts keys create gcp-credentials.json \
  --iam-account=cost-optimizer@PROJECT_ID.iam.gserviceaccount.com
```

### Azure Configuration

```bash
# Login to Azure
az login

# Create service principal
az ad sp create-for-rbac --name cost-optimizer \
  --role "Cost Management Reader" \
  --scopes /subscriptions/SUBSCRIPTION_ID

# Note the output credentials for .env file
```

## API Examples

### Get Cost Summary

```bash
curl -X GET "http://localhost:8000/api/v1/costs/summary" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "cloud_provider": "aws",
    "start_date": "2024-01-01",
    "end_date": "2024-01-31",
    "granularity": "DAILY"
  }'

# Response
{
  "total_cost": 12543.67,
  "currency": "USD",
  "period": {
    "start": "2024-01-01",
    "end": "2024-01-31"
  },
  "by_service": {
    "EC2": 6789.23,
    "RDS": 3456.12,
    "S3": 1234.56,
    "Lambda": 543.21
  },
  "daily_breakdown": [...]
}
```

### Get Recommendations

```bash
curl -X GET "http://localhost:8000/api/v1/recommendations" \
  -H "Authorization: Bearer YOUR_TOKEN"

# Response
{
  "recommendations": [
    {
      "id": "rec-001",
      "type": "IDLE_RESOURCE",
      "resource": "i-0123456789abcdef",
      "service": "EC2",
      "description": "Instance running with <5% CPU utilization for 30 days",
      "estimated_monthly_savings": 147.50,
      "action": "Stop or terminate instance",
      "priority": "HIGH"
    },
    {
      "id": "rec-002",
      "type": "RIGHTSIZING",
      "resource": "i-abcdef0123456789",
      "service": "EC2",
      "description": "t3.2xlarge can be downsized to t3.xlarge",
      "estimated_monthly_savings": 89.30,
      "action": "Resize to t3.xlarge",
      "priority": "MEDIUM"
    }
  ],
  "total_potential_savings": 5432.10
}
```

### Create Budget Alert

```bash
curl -X POST "http://localhost:8000/api/v1/budgets" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Monthly AWS Budget",
    "amount": 10000,
    "period": "MONTHLY",
    "threshold_percentages": [80, 90, 100],
    "notification_emails": ["team@company.com"],
    "slack_webhook": "https://hooks.slack.com/services/..."
  }'
```

### Get Cost Forecast

```bash
curl -X GET "http://localhost:8000/api/v1/costs/forecast" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "cloud_provider": "aws",
    "forecast_days": 30
  }'

# Response
{
  "forecast": [
    {"date": "2024-02-01", "predicted_cost": 423.45, "confidence_upper": 456.12, "confidence_lower": 390.78},
    {"date": "2024-02-02", "predicted_cost": 419.87, "confidence_upper": 452.65, "confidence_lower": 387.09}
  ],
  "total_predicted_cost": 12856.34,
  "model_accuracy": 0.94
}
```

## Python SDK Example

```python
from cloud_cost_optimizer import CostOptimizerClient

# Initialize client
client = CostOptimizerClient(
    api_url="http://localhost:8000",
    api_key="YOUR_API_KEY"
)

# Get cost summary
costs = client.get_cost_summary(
    cloud_provider="aws",
    start_date="2024-01-01",
    end_date="2024-01-31"
)
print(f"Total cost: ${costs.total_cost}")

# Get recommendations
recommendations = client.get_recommendations(
    min_savings=50,  # Only show recommendations with >$50/month savings
    priority=["HIGH", "MEDIUM"]
)

for rec in recommendations:
    print(f"{rec.type}: Save ${rec.estimated_monthly_savings}/month")
    print(f"Action: {rec.action}\n")

# Apply automated actions
client.apply_recommendation("rec-001", auto_approve=True)

# Create budget
budget = client.create_budget(
    name="Production Budget",
    amount=15000,
    period="MONTHLY",
    alerts=[80, 90, 100]
)
```

## Cost Optimization Strategies

### EC2 Instances

- **Idle Detection**: Flag instances with <10% CPU for 7+ days
- **Rightsizing**: Analyze CloudWatch metrics for downsize opportunities
- **Spot Instances**: Identify non-critical workloads suitable for spot
- **Scheduling**: Auto-stop dev/test instances during off-hours
- **Reserved Instances**: Calculate optimal RI purchases based on usage

### Storage

- **EBS Volumes**: Identify unattached volumes and old snapshots
- **S3 Optimization**: Suggest lifecycle policies for infrequent access
- **Glacier Migration**: Move cold data to cheaper storage tiers
- **Volume Type**: Recommend gp3 over gp2 for better cost/performance

### Databases

- **RDS Rightsizing**: Analyze database metrics for instance optimization
- **Aurora Serverless**: Suggest Aurora Serverless for variable workloads
- **Multi-AZ Review**: Evaluate if Multi-AZ is needed for all databases
- **Backup Optimization**: Adjust backup retention policies

### Networking

- **NAT Gateway**: Identify underutilized NAT gateways
- **Data Transfer**: Optimize inter-region and internet data transfer
- **Load Balancers**: Detect idle application/network load balancers
- **VPC Endpoints**: Suggest VPC endpoints to reduce data transfer costs

## Technology Stack

### Frontend

- **React**: 18+
- **TypeScript**: 5+
- **Vite**: Build tool
- **Recharts**: Data visualization
- **TanStack Query**: Data fetching
- **Tailwind CSS**: Styling
- **Zustand**: State management

### Backend

- **Python**: 3.11+
- **FastAPI**: High-performance async API
- **SQLAlchemy**: ORM with TimescaleDB
- **Celery**: Distributed task queue
- **Redis**: Cache and message broker
- **Pydantic**: Data validation

### Cloud SDKs

- **Boto3**: AWS SDK for Python
- **google-cloud-billing**: GCP Billing API
- **azure-mgmt-costmanagement**: Azure Cost Management
- **AWS Cost Explorer API**: Detailed cost data
- **CloudWatch**: Metrics collection

### Machine Learning

- **scikit-learn**: Forecasting models
- **Prophet**: Time series forecasting
- **pandas**: Data analysis
- **numpy**: Numerical computations

### Infrastructure

- **PostgreSQL** with **TimescaleDB**: Time-series cost data
- **Redis**: Queue and caching
- **Docker**: Containerization
- **Kubernetes**: Production orchestration
- **Terraform**: Infrastructure as code

## Best Practices

### Cost Optimization

- Review recommendations weekly
- Implement tagging strategy for all resources
- Set up budget alerts at 70%, 90%, and 100%
- Enable AWS Cost Anomaly Detection
- Regular rightsizing reviews (monthly)

### Data Collection

- Sync cost data daily
- Retain detailed cost data for 90 days
- Archive monthly summaries for compliance
- Enable detailed billing reports

### Security

- Use IAM roles with least privilege
- Rotate API credentials regularly
- Encrypt cost data at rest
- Enable audit logging
- Implement RBAC for multi-tenant access

### Performance

- Cache frequent queries (cost summaries)
- Use database indexes on time-based queries
- Implement pagination for large datasets
- Pre-aggregate daily/monthly totals

## Development Roadmap

### Phase 1: Core Features (Q2 2024)

- [x] Multi-cloud cost data ingestion
- [ ] Basic cost dashboards
- [ ] Idle resource detection
- [ ] Budget alerts
- [ ] Email notifications

### Phase 2: Advanced Analytics (Q3 2024)

- [ ] ML-based cost forecasting
- [ ] Anomaly detection
- [ ] Rightsizing recommendations
- [ ] Reserved Instance optimization
- [ ] Custom tagging rules

### Phase 3: Automation (Q4 2024)

- [ ] Automated resource scheduling
- [ ] One-click recommendation application
- [ ] Slack/Teams integration
- [ ] Custom automation policies
- [ ] Cost allocation by team/project

### Phase 4: Enterprise Features (2025)

- [ ] Multi-tenancy support
- [ ] Role-based access control
- [ ] Advanced compliance reporting
- [ ] Custom integrations API
- [ ] Kubernetes cost optimization
- [ ] Carbon footprint tracking

## Monitoring & Alerts

### Budget Alerts

- **Threshold Alerts**: 70%, 90%, 100% of budget
- **Anomaly Alerts**: Unusual spending patterns
- **Forecast Alerts**: Projected overspend warnings

### Optimization Metrics

- Total monthly savings identified
- Recommendations applied vs pending
- Cost reduction percentage
- Resource utilization trends

## Contributing

Contributions welcome! Please see CONTRIBUTING.md for guidelines.

### Areas for Contribution

- Additional cloud provider integrations (Oracle Cloud, Alibaba Cloud)
- Machine learning model improvements
- Custom recommendation types
- Dashboard enhancements
- Documentation and tutorials

## Resources

- [AWS Cost Optimization](https://aws.amazon.com/pricing/cost-optimization/)
- [GCP Cost Management](https://cloud.google.com/cost-management)
- [Azure Cost Management](https://azure.microsoft.com/en-us/services/cost-management/)
- [FinOps Foundation](https://www.finops.org/)
- [Cloud Cost Optimization Whitepaper](https://d1.awsstatic.com/whitepapers/cost-optimization-right-sizing.pdf)

## License

MIT License - See LICENSE file for details

## Contact

**Cezar Fuhr**
- Portfolio: [primoia.dev](https://www.primoia.dev)
- GitHub: [@cezarfuhr](https://github.com/cezarfuhr)
- Email: primoia.dev@gmail.com

---

⭐ Star this repo if you find it useful for cloud cost optimization!
