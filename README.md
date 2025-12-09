# WingsCafe AWS Cloud Deployment Guide

**Budget:** USD $100 | **Stack:** PHP + MySQL | **Platform:** AWS Academy Learner Lab

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Team Roles & Budget](#2-team-roles--budget)
3. [Architecture Diagram](#3-architecture-diagram)
4. [Phase 1: VPC & Network Setup](#4-phase-1-vpc--network-setup)
5. [Phase 2: Security Groups](#5-phase-2-security-groups)
6. [Phase 3: RDS Database Setup](#6-phase-3-rds-database-setup)
7. [Phase 4: Parameter Store Configuration](#7-phase-4-parameter-store-configuration)
8. [Phase 5: IAM Role for EC2](#8-phase-5-iam-role-for-ec2)
9. [Phase 6: EC2 Instance Setup](#9-phase-6-ec2-instance-setup)
10. [Phase 7: Application Deployment](#10-phase-7-application-deployment)
11. [Phase 8: Application Load Balancer](#11-phase-8-application-load-balancer)
12. [Phase 9: Auto Scaling](#12-phase-9-auto-scaling)
13. [Phase 10: CloudWatch Dashboard](#13-phase-10-cloudwatch-dashboard)
14. [Phase 11: WAF Configuration](#14-phase-11-waf-configuration)
15. [Phase 12: Serverless Architecture (Task 4)](#15-phase-12-serverless-architecture-task-4)
16. [PHP Connection Configuration](#16-php-connection-configuration)
17. [Testing Checklist](#17-testing-checklist)
18. [Troubleshooting](#18-troubleshooting)
19. [Resource Cleanup](#19-resource-cleanup)
20. [AWS Services Checklist](#20-aws-services-checklist)

---

## 1. Project Overview

### Client Requirements
- Host PHP cafe ordering website on AWS
- MySQL database with secure credential storage
- High availability with load balancing
- Auto-scaling for peak traffic (July & December)
- Budget: $100 maximum

### Application Details
```
Database Name: wings
SQL File: Located in DATABASE folder

Test User Login:
- Email: harryden@ourmail.com
- Password: harry

Admin Panel:
- Username: admin
- Password: admin
```

### Parameter Store Keys (Case-Sensitive)
```
/example/endpoint
/example/username
/example/password
/example/database
```

---

## 2. Team Roles & Budget

### Team Distribution (5 Members)

| Role | Responsibilities |
|------|------------------|
| Database Admin | RDS, Parameter Store, DB import (Phases 3-4, 7) |
| Infrastructure Lead | VPC, EC2, ALB, Auto Scaling (Phases 1, 6, 8-9) |
| Security Architect | Security Groups, IAM, NACLs, WAF (Phases 2, 5, 11) |
| Serverless Developer | Lambda, API Gateway, DynamoDB (Phase 12) |
| Project Manager | Integration, testing, documentation |

### Budget Breakdown

| Service | Est. Cost | Notes |
|---------|-----------|-------|
| EC2 (t2.small) | $15-20 | Stop when not in use |
| RDS (db.t3.micro) | $12-15 | Free tier eligible |
| ALB | $16-20 | Hourly + data |
| CloudWatch | $3-5 | Basic monitoring |
| Other | $5-10 | S3, data transfer |
| **Total** | **$50-70** | Buffer: $30-50 |

### Critical Cost-Saving Rules
1. **STOP EC2 when not working**
2. **Avoid NAT Gateway** - saves $30+/month
3. **Use db.t3.micro** for RDS
4. **Delete all resources after demo**

---

## 3. Architecture Diagram

```
                                 INTERNET
                                     │
                                     ▼
                          ┌─────────────────────┐
                          │   Internet Gateway  │
                          └──────────┬──────────┘
                                     │
┌────────────────────────────────────┴────────────────────────────────────────┐
│                            VPC: 10.0.0.0/16                                 │
│                                                                              │
│   ┌────────────────────────────────────────────────────────────────────┐    │
│   │                    APPLICATION LOAD BALANCER                        │    │
│   │                      (wingscafe-alb-sg)                            │    │
│   └───────────────────────────┬────────────────────────────────────────┘    │
│                               │                                              │
│   ┌───────────────────────────┴───────────────────────────┐                 │
│   │                                                        │                 │
│   ▼                                                        ▼                 │
│ ┌─────────────────────────┐            ┌─────────────────────────┐          │
│ │  PUBLIC SUBNET 1        │            │  PUBLIC SUBNET 2        │          │
│ │  10.0.1.0/24 (AZ-1a)    │            │  10.0.2.0/24 (AZ-1b)    │          │
│ │                         │            │                         │          │
│ │  ┌───────────────────┐  │            │  ┌───────────────────┐  │          │
│ │  │       EC2         │  │            │  │       EC2         │  │          │
│ │  │   Apache/PHP      │  │            │  │   (Auto Scaled)   │  │          │
│ │  │ (wingscafe-ec2-sg)│  │            │  │                   │  │          │
│ │  └─────────┬─────────┘  │            │  └─────────┬─────────┘  │          │
│ └────────────┼─────────────┘            └────────────┼────────────┘          │
│              │                                       │                       │
│              └───────────────────┬───────────────────┘                       │
│                                  │                                           │
│ ┌────────────────────────────────┴────────────────────────────────┐         │
│ │                                                                  │         │
│ │  ┌─────────────────────────┐        ┌─────────────────────────┐ │         │
│ │  │  PRIVATE SUBNET 1       │        │  PRIVATE SUBNET 2       │ │         │
│ │  │  10.0.3.0/24 (AZ-1a)    │        │  10.0.4.0/24 (AZ-1b)    │ │         │
│ │  │                         │        │                         │ │         │
│ │  │  ┌───────────────────┐  │        │  ┌───────────────────┐  │ │         │
│ │  │  │    RDS MySQL      │  │        │  │    RDS Standby    │  │ │         │
│ │  │  │ (wingscafe-rds-sg)│  │        │  │    (Multi-AZ)     │  │ │         │
│ │  │  └───────────────────┘  │        │  └───────────────────┘  │ │         │
│ │  └─────────────────────────┘        └─────────────────────────┘ │         │
│ └──────────────────────────────────────────────────────────────────┘         │
│                                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │  CloudWatch  │  │  Parameter   │  │     IAM      │  │  AWS WAF     │     │
│  │  Dashboard   │  │    Store     │  │    Roles     │  │  (Optional)  │     │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘     │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Phase 1: VPC & Network Setup

### Step 1.1: Create VPC with Subnets

1. Go to **VPC** → **Create VPC**
2. Select **VPC and more**
3. Configure:

```
Name tag auto-generation: wingscafe
IPv4 CIDR: 10.0.0.0/16
IPv6 CIDR: No
Tenancy: Default

Number of Availability Zones: 2
Number of public subnets: 2
Number of private subnets: 2

NAT gateways: None  ← IMPORTANT (saves $30+)
VPC endpoints: None

DNS options:
☑ Enable DNS hostnames
☑ Enable DNS resolution
```

4. Click **Create VPC**

### Resources Created Automatically

| Resource | Name | Details |
|----------|------|---------|
| VPC | wingscafe-vpc | 10.0.0.0/16 |
| Public Subnet 1 | wingscafe-subnet-public1-us-east-1a | 10.0.1.0/24 |
| Public Subnet 2 | wingscafe-subnet-public2-us-east-1b | 10.0.2.0/24 |
| Private Subnet 1 | wingscafe-subnet-private1-us-east-1a | 10.0.3.0/24 |
| Private Subnet 2 | wingscafe-subnet-private2-us-east-1b | 10.0.4.0/24 |
| Internet Gateway | wingscafe-igw | Attached to VPC |
| Route Tables | wingscafe-rtb-public/private | Configured |

### Step 1.2: Verify Route Tables

**Public Route Table** (should have):
| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxxx |

**Private Route Table** (should have):
| Destination | Target |
|-------------|--------|
| 10.0.0.0/16 | local |

---

## 5. Phase 2: Security Groups

### Step 2.1: Create ALB Security Group

1. Go to **VPC** → **Security Groups** → **Create security group**

```
Name: wingscafe-alb-sg
Description: Security group for WingsCafe ALB
VPC: wingscafe-vpc
```

**Inbound Rules:**
| Type | Port | Source | Description |
|------|------|--------|-------------|
| HTTP | 80 | 0.0.0.0/0 | HTTP from internet |
| HTTPS | 443 | 0.0.0.0/0 | HTTPS from internet |

**Outbound Rules:**
| Type | Port | Destination |
|------|------|-------------|
| All traffic | All | 0.0.0.0/0 |

### Step 2.2: Create EC2 Security Group

```
Name: wingscafe-ec2-sg
Description: Security group for WingsCafe EC2
VPC: wingscafe-vpc
```

**Inbound Rules:**
| Type | Port | Source | Description |
|------|------|--------|-------------|
| SSH | 22 | My IP | SSH admin access |
| HTTP | 80 | wingscafe-alb-sg | HTTP from ALB only |

**Outbound Rules:**
| Type | Port | Destination |
|------|------|-------------|
| All traffic | All | 0.0.0.0/0 |

### Step 2.3: Create RDS Security Group

```
Name: wingscafe-rds-sg
Description: Security group for WingsCafe RDS
VPC: wingscafe-vpc
```

**Inbound Rules:**
| Type | Port | Source | Description |
|------|------|--------|-------------|
| MySQL/Aurora | 3306 | wingscafe-ec2-sg | MySQL from EC2 only |

**Outbound Rules:**
| Type | Port | Destination |
|------|------|-------------|
| All traffic | All | 0.0.0.0/0 |

---

## 6. Phase 3: RDS Database Setup

### Step 3.1: Create DB Subnet Group

1. Go to **RDS** → **Subnet groups** → **Create DB subnet group**

```
Name: wingscafe-db-subnet-group
Description: Subnet group for WingsCafe RDS
VPC: wingscafe-vpc

Add subnets:
- us-east-1a: wingscafe-subnet-private1-us-east-1a (10.0.3.0/24)
- us-east-1b: wingscafe-subnet-private2-us-east-1b (10.0.4.0/24)
```

### Step 3.2: Create RDS Instance

1. Go to **RDS** → **Create database**

```
Creation method: Standard create
Engine: MySQL
Version: MySQL 8.0.x (latest)
Templates: Free tier  ← IMPORTANT

Settings:
  DB instance identifier: wingscafe-db
  Master username: admin
  Master password: WingsCafe2024!  ← SAVE THIS!

Instance configuration:
  DB instance class: db.t3.micro

Storage:
  Storage type: gp2
  Allocated storage: 20 GB
  Enable autoscaling: NO

Connectivity:
  VPC: wingscafe-vpc
  DB subnet group: wingscafe-db-subnet-group
  Public access: No  ← IMPORTANT
  Security group: wingscafe-rds-sg

Additional configuration:
  Initial database name: wings
  Enable automated backups: Yes
  Backup retention: 7 days
  Enable auto minor version upgrade: Yes
  Deletion protection: No
```

2. Click **Create database**
3. Wait 5-10 minutes for creation

### Step 3.3: Note RDS Endpoint

After creation, go to **RDS** → **Databases** → **wingscafe-db**

Copy the **Endpoint**:
```
wingscafe-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
```

---

## 7. Phase 4: Parameter Store Configuration

### Step 4.1: Create Parameters

Go to **Systems Manager** → **Parameter Store** → **Create parameter**

**Parameter 1:**
```
Name: /example/endpoint
Type: String
Value: wingscafe-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
```

**Parameter 2:**
```
Name: /example/username
Type: String
Value: admin
```

**Parameter 3:**
```
Name: /example/password
Type: SecureString  ← IMPORTANT
KMS Key: alias/aws/ssm
Value: WingsCafe2024!
```

**Parameter 4:**
```
Name: /example/database
Type: String
Value: wings
```

---

## 8. Phase 5: IAM Role for EC2

### Step 5.1: Create IAM Role

1. Go to **IAM** → **Roles** → **Create role**

```
Trusted entity type: AWS service
Use case: EC2
```

2. Add permissions:
   - `AmazonSSMReadOnlyAccess`
   - `CloudWatchAgentServerPolicy`

3. Role name: `wingscafe-ec2-role`

4. Click **Create role**

---

## 9. Phase 6: EC2 Instance Setup

### Step 6.1: Create Key Pair

1. Go to **EC2** → **Key Pairs** → **Create key pair**

```
Name: wingscafe-key
Type: RSA
Format: .pem
```

2. Download and save the key file securely

3. Set permissions (Linux/Mac):
```bash
chmod 400 wingscafe-key.pem
```

### Step 6.2: Launch EC2 Instance

1. Go to **EC2** → **Launch instance**

```
Name: wingscafe-web-server

AMI: Amazon Linux 2023 (Free tier eligible)
Architecture: 64-bit (x86)

Instance type: t2.small

Key pair: wingscafe-key

Network settings:
  VPC: wingscafe-vpc
  Subnet: wingscafe-subnet-public1-us-east-1a
  Auto-assign public IP: Enable
  Security group: wingscafe-ec2-sg

Storage: 8 GiB gp3

Advanced details:
  IAM instance profile: wingscafe-ec2-role
```

2. In **User data**, paste:

```bash
#!/bin/bash
yum update -y
yum install -y httpd php php-mysqli php-json php-gd php-mbstring
yum install -y mysql unzip

systemctl start httpd
systemctl enable httpd

usermod -a -G apache ec2-user
chown -R ec2-user:apache /var/www
chmod 2775 /var/www
find /var/www -type d -exec chmod 2775 {} \;
find /var/www -type f -exec chmod 0664 {} \;

echo "<?php phpinfo(); ?>" > /var/www/html/info.php
systemctl restart httpd
```

3. Click **Launch instance**

---

## 10. Phase 7: Application Deployment

### Step 7.1: Upload Application Files

From your local machine:
```bash
# Upload zip file to EC2
scp -i wingscafe-key.pem wingscafe.zip ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/
```

### Step 7.2: SSH and Deploy

```bash
# SSH into EC2
ssh -i wingscafe-key.pem ec2-user@<EC2-PUBLIC-IP>

# Extract files
cd /home/ec2-user
unzip wingscafe.zip

# Copy to web root
sudo cp -r wingscafe/* /var/www/html/
# OR if files are at root level:
# sudo cp -r * /var/www/html/

# Set permissions
sudo chown -R apache:apache /var/www/html
sudo chmod -R 755 /var/www/html

# Restart Apache
sudo systemctl restart httpd
```

### Step 7.3: Update connection.php

```bash
sudo nano /var/www/html/connection.php
```

Replace content with (see [PHP Connection Configuration](#16-php-connection-configuration) section).

### Step 7.4: Import Database

```bash
# Upload SQL file
scp -i wingscafe-key.pem DATABASE/wings.sql ec2-user@<EC2-PUBLIC-IP>:/home/ec2-user/

# SSH into EC2
ssh -i wingscafe-key.pem ec2-user@<EC2-PUBLIC-IP>

# Connect to RDS
mysql -h wingscafe-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com -u admin -p
# Enter password: WingsCafe2024!

# Import database
USE wings;
SOURCE /home/ec2-user/wings.sql;

# Verify
SHOW TABLES;
EXIT;
```

### Step 7.5: Test Application

Open browser: `http://<EC2-PUBLIC-IP>/`

---

## 11. Phase 8: Application Load Balancer

### Step 8.1: Create Target Group

1. Go to **EC2** → **Target Groups** → **Create target group**

```
Target type: Instances
Name: wingscafe-tg
Protocol: HTTP
Port: 80
VPC: wingscafe-vpc

Health checks:
  Protocol: HTTP
  Path: /index.php
  Healthy threshold: 2
  Unhealthy threshold: 3
  Timeout: 5
  Interval: 30
```

2. Click **Next**
3. Select your EC2 instance → **Include as pending below**
4. Click **Create target group**

### Step 8.2: Create Application Load Balancer

1. Go to **EC2** → **Load Balancers** → **Create Load Balancer**
2. Select **Application Load Balancer**

```
Name: wingscafe-alb
Scheme: Internet-facing
IP address type: IPv4

Network mapping:
  VPC: wingscafe-vpc
  Mappings:
    ☑ us-east-1a → wingscafe-subnet-public1-us-east-1a
    ☑ us-east-1b → wingscafe-subnet-public2-us-east-1b

Security groups: wingscafe-alb-sg

Listeners:
  Protocol: HTTP
  Port: 80
  Default action: Forward to wingscafe-tg
```

3. Click **Create load balancer**
4. Wait for ALB to become **Active**

### Step 8.3: Update EC2 Security Group

**IMPORTANT:** Update EC2 security group to accept HTTP only from ALB.

1. Go to **VPC** → **Security Groups** → **wingscafe-ec2-sg**
2. Edit inbound rules:

| Type | Port | Source | Description |
|------|------|--------|-------------|
| SSH | 22 | My IP | SSH admin access |
| HTTP | 80 | wingscafe-alb-sg | HTTP from ALB only |

### Step 8.4: Test via ALB

Get ALB DNS name from **Load Balancers** → **wingscafe-alb** → **DNS name**

Open browser: `http://wingscafe-alb-xxxxxxxxxx.us-east-1.elb.amazonaws.com/`

---

## 12. Phase 9: Auto Scaling

### Step 9.1: Create AMI

1. Go to **EC2** → **Instances** → Select **wingscafe-web-server**
2. **Actions** → **Image and templates** → **Create image**

```
Image name: wingscafe-ami-v1
Description: WingsCafe configured web server
No reboot: Unchecked
```

3. Wait for AMI to become **Available** (5-10 minutes)

### Step 9.2: Create Launch Template

1. Go to **EC2** → **Launch Templates** → **Create launch template**

```
Name: wingscafe-launch-template
Description: v1 - WingsCafe setup

AMI: wingscafe-ami-v1 (My AMIs → Owned by me)
Instance type: t2.small
Key pair: wingscafe-key

Network settings:
  Security groups: wingscafe-ec2-sg

Advanced details:
  IAM instance profile: wingscafe-ec2-role
```

### Step 9.3: Create Auto Scaling Group

1. Go to **EC2** → **Auto Scaling Groups** → **Create Auto Scaling group**

**Step 1:**
```
Name: wingscafe-asg
Launch template: wingscafe-launch-template
Version: Latest
```

**Step 2:**
```
VPC: wingscafe-vpc
Subnets:
  ☑ wingscafe-subnet-public1-us-east-1a
  ☑ wingscafe-subnet-public2-us-east-1b
```

**Step 3:**
```
Load balancing:
  ☑ Attach to an existing load balancer
  ☑ Choose from your load balancer target groups
  Target group: wingscafe-tg

Health checks:
  ☑ Turn on Elastic Load Balancing health checks
  Health check grace period: 300 seconds
```

**Step 4:**
```
Desired capacity: 1
Minimum capacity: 1
Maximum capacity: 3

Scaling policies:
  ☑ Target tracking scaling policy
  Metric type: Average CPU utilization
  Target value: 70
```

**Step 5:** Skip notifications

**Step 6:**
```
Tag:
  Key: Name
  Value: wingscafe-asg-instance
  ☑ Tag new instances
```

---

## 13. Phase 10: CloudWatch Dashboard

1. Go to **CloudWatch** → **Dashboards** → **Create dashboard**
2. Name: `WingsCafe-Dashboard`

### Add Widgets:

**Widget 1: EC2 CPU Utilization**
```
Type: Line
Metric: EC2 → Per-Instance Metrics → CPUUtilization
```

**Widget 2: ALB Request Count**
```
Type: Number
Metric: ApplicationELB → Per AppELB Metrics → RequestCount
Statistic: Sum
```

**Widget 3: Target Response Time**
```
Type: Line
Metric: ApplicationELB → Per AppELB Metrics → TargetResponseTime
```

**Widget 4: Healthy Host Count**
```
Type: Number
Metric: ApplicationELB → Per AppELB, per TG Metrics → HealthyHostCount
```

**Widget 5: RDS CPU Utilization**
```
Type: Line
Metric: RDS → Per-Database Metrics → CPUUtilization
```

---

## 14. Phase 11: WAF Configuration

> ⚠️ **Note:** AWS WAF may be limited in AWS Academy. Check availability first.

### Step 11.1: Create Web ACL

1. Go to **WAF & Shield** → **Web ACLs** → **Create web ACL**

```
Resource type: Regional resources
Region: US East (N. Virginia)
Name: wingscafe-waf
```

2. Associate with ALB:
   - Add AWS resources → Application Load Balancer → wingscafe-alb

3. Add managed rules:
   - AWS-AWSManagedRulesCommonRuleSet
   - AWS-AWSManagedRulesSQLiRuleSet

### AWS Shield Standard

AWS Shield Standard is **automatically enabled** for free. No configuration needed.

---

## 15. Phase 12: Serverless Architecture (Task 4)

This is an **alternative architecture** to demonstrate serverless capabilities.

### Step 12.1: Create DynamoDB Tables

Go to **DynamoDB** → **Create table**

**Table 1: Menu**
```
Table name: wingscafe-menu
Partition key: item_id (String)
Sort key: category (String)
Settings: Default
```

**Table 2: Orders**
```
Table name: wingscafe-orders
Partition key: order_id (String)
Sort key: created_at (String)
Settings: Default
```

**Table 3: Users**
```
Table name: wingscafe-users
Partition key: user_id (String)
Settings: Default
```

### Step 12.2: Add Sample Data

Go to **DynamoDB** → **Tables** → **wingscafe-menu** → **Explore items** → **Create item**

```json
{
    "item_id": "ITEM001",
    "category": "beverages",
    "name": "Cappuccino",
    "price": 4.50,
    "description": "Classic Italian coffee",
    "available": true
}
```

### Step 12.3: Create Lambda IAM Role

1. Go to **IAM** → **Roles** → **Create role**

```
Trusted entity: AWS service
Use case: Lambda

Permissions:
  - AWSLambdaBasicExecutionRole
  - AmazonDynamoDBFullAccess

Role name: wingscafe-lambda-role
```

### Step 12.4: Create Lambda Functions

#### Function 1: getMenuItems

1. Go to **Lambda** → **Create function**

```
Name: wingscafe-getMenuItems
Runtime: Python 3.11
Role: wingscafe-lambda-role
```

2. Code:

```python
import json
import boto3
from decimal import Decimal

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('wingscafe-menu')

class DecimalEncoder(json.JSONEncoder):
    def default(self, o):
        if isinstance(o, Decimal):
            return float(o)
        return super().default(o)

def lambda_handler(event, context):
    try:
        response = table.scan()
        items = response.get('Items', [])
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({
                'success': True,
                'data': items
            }, cls=DecimalEncoder)
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'success': False, 'error': str(e)})
        }
```

3. Click **Deploy**

#### Function 2: createOrder

```
Name: wingscafe-createOrder
Runtime: Python 3.11
Role: wingscafe-lambda-role
```

Code:

```python
import json
import boto3
import uuid
from datetime import datetime
from decimal import Decimal

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('wingscafe-orders')

def lambda_handler(event, context):
    try:
        body = json.loads(event.get('body', '{}'))
        
        order_id = str(uuid.uuid4())
        created_at = datetime.utcnow().isoformat() + 'Z'
        
        order = {
            'order_id': order_id,
            'created_at': created_at,
            'customer_name': body.get('customer_name', 'Guest'),
            'items': body.get('items', []),
            'total': Decimal(str(body.get('total', 0))),
            'status': 'pending'
        }
        
        table.put_item(Item=order)
        
        return {
            'statusCode': 201,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({
                'success': True,
                'order_id': order_id
            })
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'success': False, 'error': str(e)})
        }
```

#### Function 3: getOrders

```
Name: wingscafe-getOrders
Runtime: Python 3.11
Role: wingscafe-lambda-role
```

Code:

```python
import json
import boto3
from decimal import Decimal

dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('wingscafe-orders')

class DecimalEncoder(json.JSONEncoder):
    def default(self, o):
        if isinstance(o, Decimal):
            return float(o)
        return super().default(o)

def lambda_handler(event, context):
    try:
        response = table.scan()
        orders = response.get('Items', [])
        orders.sort(key=lambda x: x.get('created_at', ''), reverse=True)
        
        return {
            'statusCode': 200,
            'headers': {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            'body': json.dumps({
                'success': True,
                'data': orders
            }, cls=DecimalEncoder)
        }
    except Exception as e:
        return {
            'statusCode': 500,
            'headers': {'Access-Control-Allow-Origin': '*'},
            'body': json.dumps({'success': False, 'error': str(e)})
        }
```

### Step 12.5: Create API Gateway

1. Go to **API Gateway** → **Create API** → **REST API** → **Build**

```
API name: wingscafe-api
Endpoint Type: Regional
```

2. Create Resources and Methods:

**Resource: /menu**
- Create Resource: `menu`
- Create Method: GET → Lambda → wingscafe-getMenuItems
- Enable Lambda Proxy Integration

**Resource: /orders**
- Create Resource: `orders`
- Create Method: GET → Lambda → wingscafe-getOrders
- Create Method: POST → Lambda → wingscafe-createOrder
- Enable Lambda Proxy Integration

3. Enable CORS on each resource

4. Deploy API:
   - Actions → Deploy API
   - Stage: `prod`

5. Note the Invoke URL:
```
https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod
```

### Step 12.6: Test API

```bash
# Test GET /menu
curl https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod/menu

# Test POST /orders
curl -X POST https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod/orders \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"John","items":[{"id":"ITEM001","qty":2}],"total":9.00}'

# Test GET /orders
curl https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod/orders
```

---

## 16. PHP Connection Configuration

### Option 1: Parameter Store Version (Recommended)

Replace `/var/www/html/connection.php` with:

```php
<?php
/**
 * WingsCafe Database Connection
 * Reads credentials from AWS Parameter Store
 */

function getSSMParameter($paramName) {
    $command = "aws ssm get-parameter --name '$paramName' --with-decryption --query 'Parameter.Value' --output text 2>/dev/null";
    $value = trim(shell_exec($command));
    
    if (empty($value) || $value === 'None') {
        error_log("Failed to get parameter: $paramName");
        return null;
    }
    return $value;
}

$dbEndpoint = getSSMParameter('/example/endpoint');
$dbUsername = getSSMParameter('/example/username');
$dbPassword = getSSMParameter('/example/password');
$dbName = getSSMParameter('/example/database');

if (!$dbEndpoint || !$dbUsername || !$dbPassword || !$dbName) {
    die("Database configuration error. Check Parameter Store and IAM permissions.");
}

$con = mysqli_connect($dbEndpoint, $dbUsername, $dbPassword, $dbName);

if (!$con) {
    error_log("Database connection failed: " . mysqli_connect_error());
    die("Connection failed. Please try again later.");
}

mysqli_set_charset($con, "utf8mb4");
?>
```

### Option 2: Direct Connection (Testing Only)

```php
<?php
// WARNING: For testing only - never use in production!
$dbEndpoint = "wingscafe-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com";
$dbUsername = "admin";
$dbPassword = "WingsCafe2024!";
$dbName = "wings";

$con = mysqli_connect($dbEndpoint, $dbUsername, $dbPassword, $dbName);

if (!$con) {
    die("Connection failed: " . mysqli_connect_error());
}

mysqli_set_charset($con, "utf8mb4");
?>
```

### Test Database Connection

Create `/var/www/html/test_db.php`:

```php
<?php
require_once 'connection.php';

if ($con) {
    echo "<h1>✅ Database Connected!</h1>";
    $result = mysqli_query($con, "SHOW TABLES");
    echo "<h2>Tables:</h2><ul>";
    while ($row = mysqli_fetch_array($result)) {
        echo "<li>" . $row[0] . "</li>";
    }
    echo "</ul>";
} else {
    echo "<h1>❌ Connection Failed</h1>";
}
?>
```

Access: `http://<EC2-IP>/test_db.php`

**⚠️ Delete test_db.php after testing!**

---

## 17. Testing Checklist

### Network & Infrastructure
- [ ] VPC created with 4 subnets
- [ ] Internet Gateway attached
- [ ] Route tables configured correctly
- [ ] Security groups created (ALB, EC2, RDS)

### Database
- [ ] RDS instance running
- [ ] RDS endpoint noted
- [ ] Parameter Store entries created (all 4)
- [ ] Database imported successfully

### Application
- [ ] EC2 instance running
- [ ] Apache/PHP working
- [ ] Application files deployed
- [ ] connection.php updated
- [ ] Website accessible via EC2 IP
- [ ] Login works (test user & admin)

### Load Balancer & Scaling
- [ ] Target group healthy
- [ ] ALB active
- [ ] Website works via ALB DNS
- [ ] AMI created
- [ ] Launch template created
- [ ] Auto Scaling group working

### Monitoring & Security
- [ ] CloudWatch dashboard created
- [ ] WAF configured (if available)
- [ ] EC2 accepts HTTP only from ALB

### Serverless (Task 4)
- [ ] DynamoDB tables created
- [ ] Lambda functions deployed
- [ ] API Gateway working
- [ ] API endpoints tested

---

## 18. Troubleshooting

### Cannot SSH into EC2
```
Checks:
1. Security group allows SSH (22) from your IP
2. EC2 is in public subnet with public IP
3. Key pair permissions: chmod 400 key.pem
4. Correct username: ec2-user (not root)
```

### Database Connection Failed
```
Checks:
1. RDS security group allows 3306 from EC2 security group
2. RDS endpoint is correct in Parameter Store
3. EC2 has IAM role with SSM permissions
4. Test: mysql -h <endpoint> -u admin -p
```

### ALB Shows Unhealthy Targets
```
Checks:
1. EC2 security group allows HTTP from ALB security group
2. Health check path exists (/index.php)
3. Apache is running: sudo systemctl status httpd
4. Test locally: curl http://localhost/index.php
```

### Parameter Store Access Denied
```
Checks:
1. EC2 has IAM role attached
2. Role has AmazonSSMReadOnlyAccess policy
3. Parameter names match exactly (case-sensitive)
4. Restart EC2 after attaching role
```

### Website Shows Errors
```
Check Apache logs:
sudo tail -100 /var/log/httpd/error_log

Check PHP errors:
sudo nano /etc/php.ini
# Set: display_errors = On
sudo systemctl restart httpd
```

---

## 19. Resource Cleanup

**⚠️ IMPORTANT: Clean up to avoid charges!**

### Cleanup Order

```bash
1. Auto Scaling Group (set min/max/desired to 0, then delete)
2. Load Balancer
3. Target Group
4. EC2 Instances
5. AMIs (deregister) and Snapshots (delete)
6. RDS Instance (skip final snapshot)
7. Lambda Functions
8. API Gateway
9. DynamoDB Tables
10. NAT Gateway (if created)
11. Elastic IPs
12. VPC (this deletes subnets, route tables, IGW)
13. CloudWatch Log Groups
14. Parameter Store entries
15. IAM roles (custom ones only)
```

### Quick Cleanup Commands

```bash
# Delete Auto Scaling Group
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name wingscafe-asg --force-delete

# Terminate EC2
aws ec2 terminate-instances --instance-ids <INSTANCE-ID>

# Delete RDS
aws rds delete-db-instance \
  --db-instance-identifier wingscafe-db --skip-final-snapshot

# Delete Lambda
aws lambda delete-function --function-name wingscafe-getMenuItems
aws lambda delete-function --function-name wingscafe-createOrder
aws lambda delete-function --function-name wingscafe-getOrders

# Delete DynamoDB tables
aws dynamodb delete-table --table-name wingscafe-menu
aws dynamodb delete-table --table-name wingscafe-orders
aws dynamodb delete-table --table-name wingscafe-users
```

---

## 20. AWS Services Checklist

### Services Used

| # | Service | Purpose | Task |
|---|---------|---------|------|
| 1 | Amazon VPC | Network isolation | 2 |
| 2 | Internet Gateway | Internet access | 2 |
| 3 | Subnets | Network segmentation | 2 |
| 4 | Route Tables | Traffic routing | 2 |
| 5 | Security Groups | Instance firewall | 3 |
| 6 | Network ACLs | Subnet firewall | 3 |
| 7 | Amazon EC2 | Web server hosting | 2 |
| 8 | Amazon RDS | MySQL database | 1 |
| 9 | Parameter Store | Secure credentials | 1 |
| 10 | IAM Roles | Access management | 3 |
| 11 | Application Load Balancer | Traffic distribution | 2 |
| 12 | Auto Scaling Group | Scalability | 2 |
| 13 | Launch Template | EC2 configuration | 2 |
| 14 | Amazon CloudWatch | Monitoring | 2 |
| 15 | AWS WAF | Web firewall | 3 |
| 16 | AWS Shield Standard | DDoS protection | 3 |
| 17 | AWS Lambda | Serverless compute | 4 |
| 18 | Amazon API Gateway | API management | 4 |
| 19 | Amazon DynamoDB | NoSQL database | 4 |

---

## Quick Reference

### Important URLs

```
EC2 Public IP: http://<EC2-PUBLIC-IP>/
ALB DNS: http://wingscafe-alb-xxxxxxxxxx.us-east-1.elb.amazonaws.com/
API Gateway: https://xxxxxxxxxx.execute-api.us-east-1.amazonaws.com/prod/
```

### Credentials

```
RDS:
  Endpoint: wingscafe-db.xxxxxxxxxxxx.us-east-1.rds.amazonaws.com
  Username: admin
  Password: WingsCafe2024!
  Database: wings

Application:
  User: harryden@ourmail.com / harry
  Admin: admin / admin
```

### Key Files

```
Key Pair: wingscafe-key.pem
Connection File: /var/www/html/connection.php
Apache Logs: /var/log/httpd/error_log
Web Root: /var/www/html/
```

---

**End of Deployment Guide**
