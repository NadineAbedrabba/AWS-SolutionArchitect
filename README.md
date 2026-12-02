# Scalable Web Application with ALB and Auto Scaling on AWS

A production-grade, highly available web application on AWS. EC2 instances run in private subnets across two Availability Zones behind an Application Load Balancer, scale automatically with an Auto Scaling group, and store data in a Multi-AZ RDS database. CloudFront caches static assets, WAF protects the application layer, and Systems Manager Session Manager replaces the bastion host.

> Architecture type: **EC2-based** · Author: **Nadine Abd Rabah**

---

## Table of contents

1. [Overview](#1-overview)
2. [Solution architecture](#2-solution-architecture)
3. [AWS services used](#3-aws-services-used)
4. [Request flows](#4-request-flows)
5. [Network design](#5-network-design)
6. [Security design](#6-security-design)
7. [Compute and scaling](#7-compute-and-scaling)
8. [Load balancing and WAF](#8-load-balancing-and-waf)
9. [Static content delivery](#9-static-content-delivery)
10. [Database](#10-database)
11. [DNS and health checks](#11-dns-and-health-checks)
12. [Access management](#12-access-management)
13. [Monitoring and alerting](#13-monitoring-and-alerting)
14. [Deployment guide](#14-deployment-guide)
15. [Validation and test plan](#15-validation-and-test-plan)
16. [Cost considerations](#16-cost-considerations)
17. [Clean-up](#17-clean-up)
18. [Learning outcomes](#18-learning-outcomes)
19. [Repository structure](#19-repository-structure)
20. [Troubleshooting](#20-troubleshooting)

---

## 1. Overview

### Goals

| Goal | How it is achieved |
|---|---|
| High availability | Two Availability Zones, ALB spanning both, one NAT Gateway per AZ, RDS Multi-AZ with automatic failover |
| Scalability | Auto Scaling group with target tracking and step scaling policies |
| Security | Compute and data in private subnets, layered Security Groups and NACLs, WAF managed rules, no bastion and no SSH |
| Performance | CloudFront caches static assets close to users |
| Operability | CloudWatch dashboard and alarms, SNS notifications, Session Manager for access |

### Design principles

- **Nothing in the compute or data tiers is reachable from the internet.** Only the ALB and the NAT Gateways live in public subnets.
- **Each tier only accepts traffic from the tier in front of it** (Security Group references, not CIDR ranges).
- **Instances are disposable.** They are built from a Launch Template, hold no state, and are replaced automatically when unhealthy.
- **Every layer has an alarm** that notifies a human through SNS.

---

## 2. Solution architecture

![Solution architecture](aws%20archi.drawio.png)

> The image above is the draw.io diagram. It is exported as `.drawio.png`, so it can also be reopened and edited in [draw.io](https://app.diagrams.net/). The Mermaid diagram below is a text version that renders directly on GitHub.

```mermaid
flowchart TB
    U([Users]) --> R53[Route 53]
    R53 -- "www: dynamic" --> IGW
    R53 -- "static: assets" --> CF[CloudFront]
    CF --> S3[(S3 bucket)]

    subgraph REGION["AWS Region"]
        subgraph VPC["VPC 10.0.0.0/16"]
            IGW[Internet Gateway]
            subgraph PUB["Public subnets: AZ A and AZ B"]
                ALB["Application Load Balancer + WAF"]
                NATA[NAT Gateway A]
                NATB[NAT Gateway B]
            end
            subgraph APP["Private app subnets: AZ A and AZ B"]
                subgraph ASG["Auto Scaling group"]
                    EC2A[EC2 in AZ A]
                    EC2B[EC2 in AZ B]
                end
            end
            subgraph DATA["Private data subnets: AZ A and AZ B"]
                RDSP[("RDS primary: AZ A")]
                RDSS[("RDS standby: AZ B")]
            end
        end
    end

    IGW --> ALB
    ALB --> EC2A
    ALB --> EC2B
    EC2A --> RDSP
    EC2B --> RDSP
    RDSP <-. "synchronous replication" .-> RDSS
    EC2A -.-> NATA
    EC2B -.-> NATB
    NATA -.-> IGW
    NATB -.-> IGW

    SSM[Systems Manager: Session Manager] -.-> EC2A
    SSM -.-> EC2B
    CW[CloudWatch dashboards and alarms] --> SNS[SNS topic]
```

---

## 3. AWS services used

| Service | Role in the solution |
|---|---|
| **VPC** | Isolated network with public, private-app and private-data subnets in two AZs |
| **Internet Gateway / NAT Gateway** | Inbound internet path for the ALB, outbound-only path for private instances |
| **Security Groups / NACLs** | Stateful instance-level and stateless subnet-level traffic control |
| **EC2 + Launch Template** | Application servers built from a repeatable template |
| **Auto Scaling group** | One group across both AZs. Keeps the desired capacity and scales on demand |
| **Application Load Balancer** | Layer 7 routing, TLS termination, health checks |
| **AWS WAF** | Web ACL attached to the ALB, OWASP Top 10 protections through managed rules |
| **CloudFront + S3** | Edge caching for static assets, S3 bucket kept private through Origin Access Control |
| **RDS (MySQL) Multi-AZ** | Managed relational database with automatic failover |
| **Route 53** | Alias record pointing to the ALB, plus health checks |
| **Systems Manager** | Session Manager for shell access without SSH or a bastion |
| **CloudWatch + SNS** | Metrics, dashboard, alarms and email notifications |
| **ACM** | TLS certificates for the ALB and for CloudFront |
| **IAM** | Instance profile for SSM and the CloudWatch agent |
| **Secrets Manager** | Database master credentials |

---

## 4. Request flows

### Dynamic requests (application)

1. The user opens `www.<your-domain>`.
2. **Route 53** answers with the ALB through an alias record (it only does DNS resolution, it never carries traffic).
3. The request enters the VPC through the **Internet Gateway** and reaches the **ALB** in the public subnets.
4. **WAF** inspects the request. Blocked requests get a 403.
5. The ALB forwards allowed requests to a healthy **EC2** instance in a private subnet, in either AZ.
6. The instance queries **RDS**. The primary is in one AZ and the standby is kept in sync in the other.

### Static requests (assets)

1. The page references assets on `static.<your-domain>`.
2. **Route 53** resolves that name to the **CloudFront** distribution.
3. CloudFront serves the object from the edge cache. On a cache miss it fetches the object from the private **S3** bucket through Origin Access Control.

### Outbound traffic from private instances

EC2 instances reach the internet (package updates, SSM endpoints) through the **NAT Gateway in their own AZ**. Nothing from the internet can initiate a connection to them.

---

## 5. Network design

**Region:** `eu-west-3` (Paris), adjustable. **VPC CIDR:** `10.0.0.0/16`.

### Subnets

| Name | AZ | CIDR | Tier | Contents |
|---|---|---|---|---|
| `public-a` | AZ A | `10.0.0.0/24` | Public | ALB node, NAT Gateway A |
| `public-b` | AZ B | `10.0.1.0/24` | Public | ALB node, NAT Gateway B |
| `private-app-a` | AZ A | `10.0.10.0/24` | Private | EC2 instances |
| `private-app-b` | AZ B | `10.0.11.0/24` | Private | EC2 instances |
| `private-data-a` | AZ A | `10.0.20.0/24` | Private | RDS |
| `private-data-b` | AZ B | `10.0.21.0/24` | Private | RDS |

### Route tables

| Route table | Associated subnets | Routes |
|---|---|---|
| `rt-public` | `public-a`, `public-b` | `10.0.0.0/16 → local`, `0.0.0.0/0 → Internet Gateway` |
| `rt-private-a` | `private-app-a` | `10.0.0.0/16 → local`, `0.0.0.0/0 → NAT Gateway A` |
| `rt-private-b` | `private-app-b` | `10.0.0.0/16 → local`, `0.0.0.0/0 → NAT Gateway B` |
| `rt-data` | `private-data-a`, `private-data-b` | `10.0.0.0/16 → local` only (no internet route) |

**Why one NAT Gateway per AZ:** if a single NAT Gateway sat in one AZ, an outage there would cut outbound access for instances in the other AZ. One per AZ keeps each AZ independent, at a higher cost (see [Cost considerations](#16-cost-considerations)).

---

## 6. Security design

### Security Groups (stateful, referenced by group, not by CIDR)

| Security Group | Inbound | Outbound |
|---|---|---|
| `sg-alb` | TCP 80 and 443 from `0.0.0.0/0` | TCP 80 to `sg-app` |
| `sg-app` | TCP 80 from `sg-alb` | TCP 443 to `0.0.0.0/0` (via NAT), TCP 3306 to `sg-db` |
| `sg-db` | TCP 3306 from `sg-app` | None needed |

### Network ACLs (stateless, second layer of defence)

| NACL | Inbound | Outbound |
|---|---|---|
| Public subnets | TCP 80, 443 from anywhere. TCP 1024-65535 from anywhere (return traffic) | TCP 80 to app subnets. TCP 1024-65535 to anywhere. TCP 443 to anywhere (NAT outbound) |
| Private app subnets | TCP 80 from public subnet CIDRs. TCP 1024-65535 from anywhere (return traffic from NAT) | TCP 443 and 80 to anywhere. TCP 3306 to data subnet CIDRs. TCP 1024-65535 to public subnets |
| Private data subnets | TCP 3306 from app subnet CIDRs | TCP 1024-65535 to app subnet CIDRs |

> NACLs are stateless, so every allowed flow needs a rule in both directions (including ephemeral return ports). This is the most common cause of "it works with the default NACL but not with mine".

### Other controls

- No key pairs and no inbound port 22 on any instance.
- IMDSv2 is required on the Launch Template.
- RDS storage is encrypted with KMS, and the database is not publicly accessible.
- Master credentials are managed by Secrets Manager (no password in code or user data).
- The S3 bucket blocks all public access and only accepts requests from CloudFront.
- All user-facing endpoints use HTTPS. The ALB redirects HTTP to HTTPS.

---

## 7. Compute and scaling

### Launch Template

| Setting | Value |
|---|---|
| AMI | Amazon Linux 2023 |
| Instance type | `t3.micro` (adjust for real workloads) |
| IAM instance profile | `AmazonSSMManagedInstanceCore` + `CloudWatchAgentServerPolicy` |
| Security group | `sg-app` |
| Key pair | None |
| Metadata options | IMDSv2 required |
| User data | Installs the web server and the CloudWatch agent, and exposes a `/health` endpoint |

Minimal user data example:

```bash
#!/bin/bash
dnf update -y
dnf install -y nginx amazon-cloudwatch-agent
mkdir -p /usr/share/nginx/html
echo "OK" > /usr/share/nginx/html/health
echo "<h1>Hello from $(hostname -f)</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
```

### Auto Scaling group

| Setting | Value |
|---|---|
| Subnets | `private-app-a` and `private-app-b` (**one group spanning both AZs**) |
| Capacity | Min 2, desired 2, max 6 |
| Load balancer | Attached to the ALB target group |
| Health check type | ELB (replaces instances the ALB marks unhealthy), grace period 300 s |
| AZ balancing | Instances are spread evenly across the two AZs |

### Scaling policies

| Policy | Type | Configuration |
|---|---|---|
| CPU target | Target tracking | `ASGAverageCPUUtilization` target **50 %** |
| Request load | Target tracking | `ALBRequestCountPerTarget` target **500** requests per target |
| Burst protection | Step scaling (driven by a CloudWatch alarm) | CPU > 70 %: +1 instance. CPU > 85 %: +2 instances |

Target tracking handles normal variation and keeps the metric near its target. The step policy reacts faster to sharp spikes. Scale-in is left to target tracking so the group does not flap.

---

## 8. Load balancing and WAF

### Application Load Balancer

| Setting | Value |
|---|---|
| Scheme | Internet-facing, in `public-a` and `public-b` |
| Security group | `sg-alb` |
| TLS | ACM certificate in the same region |

**Listeners and rules**

| Listener | Rule | Action |
|---|---|---|
| HTTP :80 | Default | Redirect to HTTPS :443 (301) |
| HTTPS :443 | Default | Forward to `tg-web` |
| HTTPS :443 | Path `/api/*` (priority 10, optional) | Forward to `tg-api` |

**Target group `tg-web`**

| Setting | Value |
|---|---|
| Target type / protocol | Instance, HTTP :80 |
| Health check | Path `/health`, HTTP 200, interval 15 s, timeout 5 s, healthy threshold 3, unhealthy threshold 2 |
| Deregistration delay | 30 s |

### AWS WAF

A **regional Web ACL** is associated with the ALB.

| Rule | Protects against |
|---|---|
| `AWSManagedRulesCommonRuleSet` | Common OWASP-type attacks (XSS, bad inputs, path traversal) |
| `AWSManagedRulesSQLiRuleSet` | SQL injection |
| `AWSManagedRulesKnownBadInputsRuleSet` | Known exploit patterns |
| `AWSManagedRulesAmazonIpReputationList` | Known malicious IP addresses |
| Rate-based rule | More than 2000 requests per 5 minutes from one IP |

Start the managed rules in **Count** mode, review the logs, then switch them to **Block** to avoid blocking legitimate traffic.

---

## 9. Static content delivery

| Component | Configuration |
|---|---|
| S3 bucket | Private, Block Public Access on, holds `/static/*` assets |
| CloudFront origin | The S3 bucket, with **Origin Access Control** (OAC) |
| Bucket policy | Allows `s3:GetObject` only for the CloudFront distribution |
| Viewer protocol | Redirect HTTP to HTTPS |
| Cache policy | `CachingOptimized` |
| Alternate domain name | `static.<your-domain>` |
| Certificate | ACM certificate issued in **us-east-1** (required by CloudFront) |

Offloading assets to CloudFront reduces latency for users and reduces the load on the EC2 instances.

---

## 10. Database

| Setting | Value |
|---|---|
| Engine | MySQL 8.0 (PostgreSQL is a valid alternative) |
| Deployment | **Multi-AZ** DB instance (primary in AZ A, synchronous standby in AZ B) |
| Instance class | `db.t3.micro` (adjust for real workloads) |
| Storage | gp3, 20 GB, encrypted with KMS, storage autoscaling on |
| Subnet group | `private-data-a`, `private-data-b` |
| Security group | `sg-db` (TCP 3306 from `sg-app` only) |
| Public access | Disabled |
| Backups | Automated, 7-day retention |
| Credentials | Managed in Secrets Manager |

**Failover:** if the primary or its AZ fails, RDS promotes the standby and updates the endpoint DNS name. The application keeps using the same endpoint and reconnects. Typical failover takes 60 to 120 seconds, so the application should retry failed connections.

---

## 11. DNS and health checks

| Record | Type | Target |
|---|---|---|
| `www.<your-domain>` | A (alias) | The ALB, with **Evaluate target health** on |
| `static.<your-domain>` | A (alias) | The CloudFront distribution |

**Health check:** an HTTPS health check on `https://www.<your-domain>/health` (interval 30 s, failure threshold 3).

> Route 53 health check metrics are published in **us-east-1**, so the CloudWatch alarm and SNS topic for that health check must also be created in `us-east-1`.

---

## 12. Access management

Instances have **no SSH access and no bastion host**. Administrators use **Systems Manager Session Manager** through the console or the CLI:

```bash
aws ssm start-session --target <instance-id>
```

| Requirement | Detail |
|---|---|
| Instance role | `AmazonSSMManagedInstanceCore` |
| Network path | Outbound HTTPS to the SSM endpoints through the NAT Gateway. Optionally use VPC interface endpoints (`ssm`, `ssmmessages`, `ec2messages`) to keep this traffic private |
| Auditing | Session logs sent to CloudWatch Logs or S3, and every session recorded in CloudTrail |
| User permissions | IAM policy allowing `ssm:StartSession` on tagged instances only |

---

## 13. Monitoring and alerting

### CloudWatch dashboard

- ALB: request count, target response time, HTTP 4xx and 5xx counts, healthy and unhealthy host counts
- ASG: group size (in-service instances), average CPU
- RDS: CPU, free storage space, database connections, replica and failover events
- CloudFront: requests, cache hit rate, error rate

### Alarms (all notify the SNS topic)

| Alarm | Condition |
|---|---|
| ALB 5xx | `HTTPCode_ELB_5XX_Count` above threshold for 5 minutes |
| Unhealthy hosts | `UnHealthyHostCount` > 0 for 2 minutes |
| Slow responses | `TargetResponseTime` p95 above 1 second |
| ASG high CPU | Average CPU > 70 % for 5 minutes (also triggers the step policy) |
| RDS CPU | CPU > 80 % for 10 minutes |
| RDS storage | `FreeStorageSpace` below 2 GB |
| Route 53 health check | `HealthCheckStatus` < 1 (alarm in us-east-1) |

**SNS:** one topic `web-app-alerts` with an email subscription (confirm the subscription from the email you receive).

---

## 14. Deployment guide

This project can be built from the AWS Management Console, the AWS CLI, or Infrastructure as Code. The order below respects dependencies.

### Prerequisites

- An AWS account and an IAM user or role with administrative permissions for the services above
- A registered domain and a Route 53 hosted zone
- AWS CLI v2 configured (`aws configure`), optional

### Steps

1. **VPC** : create the VPC `10.0.0.0/16`, the six subnets, the Internet Gateway, two NAT Gateways (one per AZ, each with an Elastic IP), and the four route tables from [section 5](#5-network-design).
2. **Security Groups and NACLs** : create `sg-alb`, `sg-app`, `sg-db` and the NACLs from [section 6](#6-security-design).
3. **IAM** : create the instance role with `AmazonSSMManagedInstanceCore` and `CloudWatchAgentServerPolicy`, and its instance profile.
4. **Certificates (ACM)** : request one certificate for `www.<your-domain>` in your region (for the ALB) and one for `static.<your-domain>` in `us-east-1` (for CloudFront). Validate both through DNS.
5. **RDS** : create the DB subnet group, then the Multi-AZ MySQL instance with Secrets Manager credentials.
6. **ALB** : create the target group `tg-web` with the health check from [section 8](#8-load-balancing-and-waf), then the ALB, then the listeners and rules.
7. **Launch Template and ASG** : create the Launch Template, then the Auto Scaling group across the two private app subnets, attached to `tg-web`. Add the scaling policies from [section 7](#7-compute-and-scaling).
8. **WAF** : create the regional Web ACL with the managed rules, then associate it with the ALB.
9. **S3 and CloudFront** : create the private bucket, the distribution with OAC, and apply the generated bucket policy. Upload a few test assets.
10. **Route 53** : create the alias records and the health check from [section 11](#11-dns-and-health-checks).
11. **SNS and CloudWatch** : create the SNS topic and email subscription, then the alarms and the dashboard from [section 13](#13-monitoring-and-alerting).
12. **Verify** : run the checks in [section 15](#15-validation-and-test-plan).

### Example CLI snippets

```bash
# Create the VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=web-app-vpc}]'

# Target tracking policy on average CPU
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name web-asg \
  --policy-name cpu-target-50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {"PredefinedMetricType": "ASGAverageCPUUtilization"},
    "TargetValue": 50.0
  }'

# Open a shell on an instance without SSH
aws ssm start-session --target i-0123456789abcdef0
```

---

## 15. Validation and test plan

| # | Test | How | Expected result |
|---|---|---|---|
| 1 | Application reachable | Open `https://www.<your-domain>` | Page loads over HTTPS, HTTP redirects to HTTPS |
| 2 | Load balancing across AZs | Refresh repeatedly | The hostname on the page alternates between instances in both AZs |
| 3 | Instances not public | Check instances for public IPs and try to reach one directly | No public IP, no direct access |
| 4 | Self-healing | Terminate one instance | The ASG launches a replacement and the site stays available |
| 5 | AZ failure tolerance | Stop all instances in one AZ | Traffic continues through the other AZ, then the ASG rebalances |
| 6 | Scale-out | Generate load (for example `hey -z 5m -c 100 https://www.<your-domain>/`) | CPU rises, the ASG adds instances up to the maximum, and an alarm email arrives |
| 7 | Scale-in | Stop the load | The group shrinks back to the minimum after the cooldown |
| 8 | WAF blocking | Send `curl "https://www.<your-domain>/?q=<script>alert(1)</script>"` and a SQL injection string | HTTP 403 from WAF and the request appears in WAF logs |
| 9 | RDS failover | Reboot the DB instance with the failover option | The standby is promoted, the app reconnects within about 2 minutes |
| 10 | CloudFront caching | Request a static asset twice | Second response has `X-Cache: Hit from cloudfront` |
| 11 | Session Manager | `aws ssm start-session` to an instance | Shell opens with port 22 closed |
| 12 | Alerting | Stop all targets or trigger an alarm manually | SNS email received |

> Add screenshots or console captures for each test (for example in an `evidence/` folder) and link them here.

---

## 16. Cost considerations

The main cost drivers, from highest to lowest in a small deployment:

- **NAT Gateways:** billed per hour and per GB processed, and there are two of them. This is often the largest line item.
- **RDS Multi-AZ:** roughly double the price of a single-AZ instance.
- **ALB:** hourly charge plus load balancer capacity units.
- **EC2 instances:** the ASG minimum runs 24/7.
- **WAF:** per Web ACL, per rule and per million requests.
- **CloudFront, S3, Route 53, CloudWatch:** low at small scale.

To reduce cost in a learning environment, use a single NAT Gateway (loses AZ independence for outbound traffic), a smaller RDS class, and **delete everything when you finish** (see below). Use the AWS Pricing Calculator for an estimate with your own numbers.

---

## 17. Clean-up

Delete in reverse order to avoid dependency errors, and confirm nothing remains billing:

1. Route 53 records and health check
2. CloudFront distribution (disable first, then delete) and S3 bucket (empty it first)
3. WAF Web ACL (disassociate from the ALB first)
4. Auto Scaling group (set min/desired to 0), Launch Template
5. ALB, listeners, target groups
6. RDS instance (choose whether to keep a final snapshot) and DB subnet group
7. NAT Gateways, then release the Elastic IPs
8. Route table associations, subnets, Internet Gateway, VPC
9. CloudWatch alarms and dashboard, SNS topic, ACM certificates, IAM role

---

## 18. Learning outcomes

| Outcome | Where it is demonstrated |
|---|---|
| Design VPCs with correct subnets, route tables and NAT Gateways | [Section 5](#5-network-design) |
| Build highly available architectures across multiple AZs | Sections [2](#2-solution-architecture), [5](#5-network-design), [10](#10-database) |
| Configure ALB listener rules and target group health checks | [Section 8](#8-load-balancing-and-waf) |
| Implement Auto Scaling with target tracking and step scaling | [Section 7](#7-compute-and-scaling) |
| Secure applications with WAF, Security Groups and private subnets | Sections [6](#6-security-design) and [8](#8-load-balancing-and-waf) |
| Use Session Manager as a bastion-free access method | [Section 12](#12-access-management) |

---

## 19. Repository structure

```text
.
├── README.md                  # This document (architecture and full documentation)
└── aws archi.drawio.png       # Architecture diagram (editable in draw.io)
```

---

## 20. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| ALB returns 502 or 503 | No healthy targets | Check the target group health, the `/health` path, and that `sg-app` allows port 80 from `sg-alb` |
| Targets stay unhealthy | Web server not running, or NACL blocks return traffic | Check user data logs with Session Manager (`/var/log/cloud-init-output.log`), and check NACL ephemeral ports |
| Instances do not appear in Session Manager | No path to SSM endpoints, or missing role | Check the NAT route, outbound 443 in `sg-app`, and the instance profile |
| Instances cannot install packages | Private route table has no NAT route | Check `0.0.0.0/0 → NAT Gateway` in the private route table of that AZ |
| App cannot reach the database | Wrong security group rule or subnet group | `sg-db` must allow 3306 from `sg-app`, and RDS must be in the data subnets |
| CloudFront returns `AccessDenied` from S3 | Bucket policy or OAC misconfigured | Re-apply the bucket policy generated by CloudFront for the OAC |
| HTTPS certificate error on CloudFront | Certificate not in `us-east-1` | Request the certificate in `us-east-1` and attach it to the distribution |
| Route 53 health check alarm missing | Alarm created in the wrong region | Create it in `us-east-1` |
| Legitimate requests blocked by WAF | Managed rule false positive | Set the rule to Count, review the logs, and add an exclusion |

---

## Author

**Nadine Abd Rabah**

## License

Released under the MIT License. See `LICENSE` if included in the repository.
