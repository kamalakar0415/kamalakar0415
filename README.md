## Hi, I'm Kamalakar Reddy 👋

**DevOps Engineer** · AWS & Serverless · CI/CD · Kubernetes · Observability  
📍 Dallas–Fort Worth, TX · [LinkedIn](https://linkedin.com/in/kamalakar0415)

I've spent 9+ years in IT. I started in Unix/Linux administration and network engineering, then moved into cloud and DevOps. Today I build release pipelines, serverless integrations and the monitoring that keeps them healthy. My network and Linux background helps me troubleshoot from the packet all the way up to the application.

### What I've delivered

| | |
|---|---|
| **2 hrs → 15 min** | deployment time, after automating releases with Harness and AWS SAM |
| **~60%** | fewer deployment errors |
| **~80%** | fewer production incidents, after Dynatrace alerting cut detection time from hours to minutes |
| **8 integrations** | moved to AWS Lambda + EventBridge; I now maintain 12 functions across 4 pipelines |

### What I work on

- **Release automation:** tag-based releases that promote through dev, int and test, with production gated on approved change requests
- **Serverless integrations:** Lambda and EventBridge workflows moving data from Snowflake to Salesforce, SFTP partners and vendor APIs, with webhook alerts on 4xx/5xx errors
- **Infrastructure as code:** Terraform with S3 remote state, AWS SAM, CloudFormation and Ansible
- **Containers:** Docker and Kubernetes (manifests, ConfigMaps, Secrets, Helm), images in Docker Hub and ACR
- **Observability:** Dynatrace, Prometheus, Grafana, CloudWatch and Splunk dashboards and alerting

### Tech stack

- **Cloud:** AWS (Lambda, EventBridge, EC2, S3, IAM, VPC, EKS, ECS, CloudWatch, Secrets Manager) · Azure
- **CI/CD:** Harness · GitHub Actions · Jenkins · Azure DevOps · SonarQube · Maven
- **IaC & config:** Terraform · AWS SAM · CloudFormation · Ansible
- **Containers:** Docker · Kubernetes · Helm · OpenShift
- **Monitoring:** Dynatrace · Prometheus · Grafana · Splunk · CloudWatch
- **Scripting:** Bash · Python · PowerShell · YAML
- **Foundations:** RHEL/CentOS/Ubuntu administration · TCP/IP, DNS, routing, firewalls, VPN

### Featured projects

| Project | What it shows |
|---|---|
| **[serverless-integration-pipeline](https://github.com/kamalakar0415/serverless-integration-pipeline)** | EventBridge-scheduled Lambda that syncs data to a vendor API with webhook alerts on 4xx/5xx errors. Tag-based promotion from dev to int to test to prod with an approval gate, GitHub OIDC (no stored AWS keys) and Terraform for the deploy role. |
| **[k8s-helm-deploy](https://github.com/kamalakar0415/k8s-helm-deploy)** | Python service on Kubernetes with a production-style Helm chart: probes, zero-downtime rollouts, HPA, PDB and a non-root image. CI installs the chart on a live kind cluster and runs a rolling upgrade on every push. |
| **[observability-stack](https://github.com/kamalakar0415/observability-stack)** | Prometheus, Alertmanager and Grafana with alert rules, rule unit tests, severity routing to Slack/Teams webhooks and a provisioned dashboard. CI injects failures and checks that the alert reaches the webhook. |
| **[terraform-aws-platform](https://github.com/kamalakar0415/terraform-aws-platform)** | Terraform modules for a production VPC and EKS cluster (KMS-encrypted secrets, IRSA, flow logs, managed node groups), composed into dev and prod environments with S3 remote state. CI runs fmt, validate, tflint and a Checkov security scan. |
| **[ansible-server-hardening](https://github.com/kamalakar0415/ansible-server-hardening)** | Ansible role that hardens Ubuntu servers: key-only SSH, ufw, fail2ban, kernel settings, auditd and automatic security updates. CI applies it to real Ubuntu 22.04 and 24.04 machines, checks a second run changes nothing, and verifies the live settings. |

### Education

M.S. Information Technology, Trine University
