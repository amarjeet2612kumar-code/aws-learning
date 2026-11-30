# **Phase 1 — AWS Cloud Fundamentals**

Complete recap · Concepts + practical examples + scenario questions and answers

The objective of Phase 1 was to understand the AWS infrastructure foundation required to build Data Engineering systems.

Before learning S3, Glue, Athena, EMR, and other Data Engineering services, you need to understand how AWS compute, storage, networking, security, monitoring, and cost management work together.

## **1. AWS Global Infrastructure**

AWS infrastructure is organized into Regions and Availability Zones.

[AWS PPT.pptx](https://images.openai.com/static-rsc-4/-WysyyKM3VinZlvPjYMwq1TdDxLtHxigov4ZlrE24-Nfw7J2u9iX3cI8qwlMKzPq-Wj3cHEEtsoDggc1OADZaP0rZpJ-XmBdL5s4b-zj4DBvw7MN5qUGNk2QNK5xc3fyGCR24fQi8dCa9q5bMuRN32EabHwcQIlGx_I67PvXfa4?purpose=inline)

[REL10-BP01 Deploy the workload to multiple locations - AWS Well-Architected Framework](https://images.openai.com/static-rsc-4/nIq1LLVzqNcDSXuRJyahgx3jFwqoWl8BDS6Si2ShVXFdQAa9NX1uuM54Uc0NJTkRKDBKmTCB1MAVORJbYfv2_6ru-QcdTaP9F1d9oZSgxwMGDIZlXxE5YDTGZ2wgdDBvT4yMvPF9o6-2lPYbL2xa5PjF2329tGxqVg0oMWrzGLQ?purpose=inline)

[Leverage AWS Resilience Lifecycle Framework to assess and improve the resilience of application using AWS Resilience Hub | AWS Cloud Operations Blog](https://images.openai.com/static-rsc-4/ZJIGzThVZU4saqC95huPXbZu7yb0iWJJVbY8-JAPseREwR7gEB7r9xWjnoVHApCpnKyPVGghrO-YSAtPBNRYxrAKjmLiV1o9dnaOO-9D_gESKKHHIJvzvhhA0s-Hl_nEBx4kvY7oWxxfRSGDB-8SWiG-wM5jkSD_lxP4fsWRRz8?purpose=inline)

6

| Concept                | Meaning                                                       |
| ---------------------- | ------------------------------------------------------------- |
| Region                 | Geographical area where AWS has infrastructure                |
| Availability Zone (AZ) | Isolated infrastructure location within a Region              |
| Data Center            | Physical facility containing servers, storage, and networking |

Example: Mumbai Region is `ap-south-1`.

A Region contains multiple AZs. Each AZ has independent infrastructure, helping reduce the impact of failures.

### **How it is used**

Suppose you deploy an application in Mumbai.

If all EC2 instances are deployed in one AZ and that AZ experiences a failure, your application may become unavailable.

Instead, deploy instances across multiple AZs and use an Application Load Balancer (ALB) to distribute traffic.

### **Scenario**

Your application must remain available even if one AZ fails. How would you design it?

**Answer:**

- Deploy EC2 instances across multiple AZs.
- Use an ALB to distribute traffic.
- Use an Auto Scaling Group to maintain instances across AZs.

**Remember:** Region = geographical area. AZ = isolated location within a Region.

## **2. IAM — Identity and Access Management**

IAM controls who can access AWS resources and what actions they can perform.

| Component  | Purpose                                                      |
| ---------- | ------------------------------------------------------------ |
| IAM User   | Identity for a person or application                         |
| IAM Group  | Collection of IAM users                                      |
| IAM Policy | Defines permissions                                          |
| IAM Role   | Identity that can be assumed to obtain temporary credentials |

### **Authentication vs Authorization**

- Authentication: Who are you?
- Authorization: What are you allowed to do?

For example, logging into AWS is authentication. Having permission to read an S3 object is authorization.

### **IAM Policy**

A policy defines which actions are allowed or denied on which resources.

Example: A Glue job needs permission to read data from a particular S3 bucket.

The policy may allow:

```
s3:GetObject
```

on the required bucket or prefix.

### **IAM Role**

Instead of storing AWS access keys inside application code, attach an IAM Role to the AWS service or compute resource.

```
Glue Job
   |
   v
IAM Role
   |
   v
Permission to read S3
```

The service obtains temporary credentials through the role.

### **Policy evaluation**

- Explicit Deny overrides Allow.
- Explicit Allow grants permission unless another restriction blocks it.
- If no policy allows the action, it is implicitly denied.

### **Scenario**

A Glue job needs to read data from S3. How would you provide access securely?

**Answer:**\
Create an IAM Role for the Glue job and attach a policy allowing only the required S3 actions. Avoid storing AWS access keys in the job code.

**Remember:** IAM Role = secure way to provide AWS permissions to applications and services.

## **3. EC2 — Elastic Compute Cloud**

EC2 provides virtual servers in AWS.

You can use EC2 to run applications, scripts, and self-managed processing services.

[Amazon Elastic Compute Cloud | AWS](https://images.openai.com/static-rsc-4/QxYelu6WyqZAjWMOOjPeQWU7MVjiPnFYE40jQuhl8EdvDroSzWKDNFUK-6gvhAF4h628WUGYe7nuhZ5T_nN5bBQSu4YDo0-DRd_Iy_m6A8pRQWIer1Kr8to2Oe697F128qng395p_PNQHvD8TIgELzP0cB4GNOV6lgHxcMhP0Us?purpose=inline)

[Understanding the lifecycle of Amazon EC2 Dedicated Hosts | AWS Compute Blog](https://images.openai.com/static-rsc-4/OaYfHQCSDUCXB3mugaA_-JwTljVf6MJ1pRrZSg6LpL1McGG-IG6wmwRuSc4qAN2vqrBKuZE5glU4XdFNGOi6zt6lZqpx_bI9ncrlotool0akFW4fYdkiHu3hSSXHYlzsaZ-GaroAb0-7KzXkU6XTmwEVTV3AbiYOJFZsMNzLoxQ?purpose=inline)

### **Important concepts**

| Concept        | Meaning                             |
| -------------- | ----------------------------------- |
| Instance       | Virtual server                      |
| AMI            | Template used to launch an instance |
| Instance Type  | Defines CPU, memory, and capacity   |
| Key Pair       | Used for SSH authentication         |
| IAM Role       | Provides AWS permissions            |
| Security Group | Controls network traffic            |

### **Instance families**

| Family | Typical workload  |
| ------ | ----------------- |
| T / M  | General-purpose   |
| C      | Compute-intensive |
| R / X  | Memory-intensive  |
| I / D  | Storage-intensive |

### **EC2 lifecycle**

```
Pending → Running → Stopping → Stopped
                     |
                     v
                 Terminated
```

Stopping an instance generally preserves its EBS volumes. Terminating an instance may delete its root EBS volume depending on its configuration.

### **Pricing models**

- On-Demand: Pay for usage without a long-term commitment.
- Spot: Use spare AWS capacity at a discount, but instances can be interrupted.
- Savings Plans: Commit to a certain amount of usage for discounted pricing.
- Reserved Instances: Reservation-based pricing commitment for eligible usage.

### **Scenario**

A running EC2 instance needs permission to access a new S3 bucket. Do you need to restart the instance?

**Answer:**\
No. Update the IAM Role's policy attached to the instance. Permission changes generally take effect without restarting the instance.

**Remember:** EC2 = compute. It runs your application or processing workload.

## **4. EBS — Elastic Block Store**

EBS provides persistent block storage for EC2 instances.

Think of EBS as a virtual hard disk attached to an EC2 instance.

[AWS EC2 Hands-on](https://images.openai.com/static-rsc-4/OXs54St-ke7R-gvecUVgw4Kd4NyTeqsqFDIxhpH0WAfYMYOiB7gN8n--aM3a08vACB5OM3vYz1nLZ-wgR5WY9wjTqP4C19DI4tdsmqkrcMaYn9spXA0Z_hhz97pmnhLJUkjSrW1tMKoP9mZWEUm57A4DshyB5va9ebme-H-NcIE?purpose=inline)

[Amazon EBS: The Disk That Makes Cloud Servers Feel Real | by Yaswanth Reddy Arumulla | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/5fmLaQzBkbXyJPWCAC0Ph1ByCgtK8ugCVf9QgqFzXxMFSJ6Bj8jcMknMEqDp0t2dy57ZhnfHoaBF7FfNilYBosVXjUaGpAnc_OlpR18vsefUxgMHO3ohoNC7oV-gbJOXw38kGEIVNbp1lvpMaMDmK3mA3KJM6e3ww2HF37XD9bw?purpose=inline)

7

### **Important concepts**

- EBS Volume: Block storage attached to EC2.
- EBS Snapshot: Point-in-time backup of a volume.
- EBS volume is associated with a specific AZ.
- A snapshot can be used to create a volume in another AZ.
- EBS volume size can generally be increased while the instance is running.

After increasing the volume size, you may need to extend the partition and filesystem inside Linux.

### **EBS volume types**

| Type      | Typical use                         |
| --------- | ----------------------------------- |
| gp3 / gp2 | General-purpose SSD                 |
| io2       | High-performance, provisioned IOPS  |
| st1       | Throughput-oriented HDD             |
| sc1       | Low-cost, infrequently accessed HDD |

### **EBS vs S3**

| EBS                | S3                                |
| ------------------ | --------------------------------- |
| Block storage      | Object storage                    |
| Attached to EC2    | Accessed through APIs             |
| Used as a disk     | Used for files, datasets, backups |
| AZ-specific volume | Regional service                  |

### **Scenario**

Your EC2 instance is running out of disk space. Can you increase the EBS volume without stopping the instance?

**Answer:**\
Yes. Increase the volume size using Elastic Volumes. Then extend the partition and filesystem inside the operating system if required.

**Remember:** EBS = disk for EC2. S3 = object storage for data.

## **5. VPC — Virtual Private Cloud**

VPC is your logically isolated network in AWS.

You define IP address ranges, subnets, routing, and network security.

[AWS Networking Essentials](https://images.openai.com/static-rsc-4/-ciJo3vYUmKHaGUyLaZM8wm4Pf7yagF5Jkgzv25ikV44UbDKQffVC-V5m5YBV11S9cVMUhDSHJjF3GbRv2JMRy75U-T4AH1qSc9UllWdFbVZHXXBg_nVwVczi7gRXEnH8dbJLniZf8y_1rGRr_M6_QsTZMP_TwhjiqUyd072Cds?purpose=inline)

[AWS Cloud VPC Multi Subnet and App Servers | by Pich.K | Medium](https://images.openai.com/static-rsc-4/E5-QkXkB_qruWA6nmnJVeWrekRYQ8MJyih_dfhRf3Q35pZj_OqYGvE_dx02ZEdno5c8TgiY2zKCu_gImC_2NwxGEifpQOsrQVgY_nzKHFHuU4b4e0pm2jgKZmQGf2v6Ixl_BfYwRNZkL8EqfyyXAgmUM92Ota4yRQEDJEcfc8Wc?purpose=inline)

[AWS Cloud Networking y Security journey](https://images.openai.com/static-rsc-4/xpC4AFq_65lkfKUBQtXlZcHlfcXN5yQo6QwRfZ3sz450TXrJJzkQvq_wnRtJNKKlYgy-qZDwFSp23jIsI8qgE0xiPjf5um8aVTPAg2lnHKXwyNArrjXLgowp44Bbsrvo12wpt-afFhj1EHH3ZxgxVnAoI89wZwecCeI-TMT1Fgc?purpose=inline)

6

### **Important concepts**

| Concept        | Meaning                                             |
| -------------- | --------------------------------------------------- |
| VPC            | Your AWS network                                    |
| CIDR           | Defines the IP address range                        |
| Subnet         | Smaller network inside a VPC                        |
| Route Table    | Defines where network traffic goes                  |
| Public Subnet  | Has a route to an Internet Gateway                  |
| Private Subnet | Does not have a direct route to an Internet Gateway |

Example:

```
VPC: 10.0.0.0/16

Public Subnet:  10.0.1.0/24
Private Subnet: 10.0.2.0/24
```

A subnet belongs to one AZ. For high availability, create subnets across multiple AZs.

### **Scenario**

You need a public entry point and private backend services. How would you design the network?

**Answer:**

- Place the ALB in public subnets.
- Place application EC2 instances in private subnets.
- Use Security Groups to control traffic between the ALB and EC2.
- Use a NAT Gateway if private instances require outbound internet access.

**Remember:** VPC = network boundary. Subnet = smaller network inside the VPC.

## **6. Internet Gateway and NAT Gateway**

These services provide different types of internet connectivity.

[If AWS Networking Confuses You — This Guide Is Your Missing Map | by Muhammad Shahbaj | Medium](https://images.openai.com/static-rsc-4/yuF0NBA9405e4do5FU7fAW3dvBFHDQ69ZK3P0FaDT_mD886EmJVuvT1Tvi4b4HWen_ipZ1Lba_1bybEvkmxft6WtVGvXE5FG-TKhqPwpAxmz1givpPPALHOYzzII9uVJ0fHCok7uqmHPxhpQ524MnLq0Wb4p_96dlKYM5s9QiKA?purpose=inline)

[AWS — Difference between Internet Gateway and NAT Gateway | by Ashish Patel | Awesome Cloud | Medium](https://images.openai.com/static-rsc-4/ywo8oGuQeOpEKiUNHNT_SPAkqxWJsBxs6LEywzAxI26UJgTKZN0bngUyuQtXSAa-ZwafAgdqcQ_u45gskjo8cghEpm7gtXlDCv3cH_MilQULiHZQ1TYuQV3HPSKzYmyFjFGahujCoDHK-cT5ogvetU4j77N82jsH2ywsnk0THWM?purpose=inline)

[Connect Amazon ECS applications to the internet - Amazon Elastic Container Service](https://images.openai.com/static-rsc-4/16losx65UVrf_haZAXPD_iUSJGBd5DWqRw-an5szz7XhaI8smMn8lZHQ9gqYSPUtGoh_oTds-JrO-HH7yr-3-xPZ22w55tJNuPLmyPUZ0_EI0R98zgDZFJI4CWc39MS5yRc9Zcs8j84msC20AUmqJOI5DuqO2SGidi2DFaqnjZw?purpose=inline)

6

### **Internet Gateway (IGW)**

An IGW allows communication between a VPC and the internet.

A public subnet typically has a route:

```
0.0.0.0/0 → Internet Gateway
```

A resource also needs appropriate public IP addressing and Security Group rules to be reachable from the internet.

### **NAT Gateway**

A NAT Gateway allows resources in a private subnet to initiate outbound internet connections without being directly reachable from the internet.

```
Private EC2
    |
    v
NAT Gateway
    |
    v
Internet Gateway
    |
    v
Internet
```

Example: A private EC2 instance downloads software updates.

### **S3 VPC Endpoint**

A VPC Endpoint allows private resources to access S3 without routing that traffic through a NAT Gateway.

### **Scenario**

Your private EC2 instance needs to download software updates but should not be directly accessible from the internet. What would you use?

**Answer:**\
Use a NAT Gateway in a public subnet and configure the private subnet's route table to send internet-bound traffic through it.

**Remember:**

- IGW = internet connectivity for public resources.
- NAT Gateway = outbound internet access for private resources.
- S3 VPC Endpoint = private connectivity to S3.

## **7. Security Groups and Network ACLs**

These are network security controls that determine which traffic can enter or leave resources and subnets.

| Security Group                         | Network ACL                               |
| -------------------------------------- | ----------------------------------------- |
| Applied to resource network interfaces | Applied at subnet level                   |
| Stateful                               | Stateless                                 |
| Allow rules only                       | Allow and deny rules                      |
| Return traffic automatically allowed   | Return traffic must be allowed separately |

### **Security Group example**

An ALB receives HTTPS traffic from the internet.

The EC2 instance should receive HTTPS traffic only from the ALB.

```
Internet
   |
   | HTTPS 443
   v
ALB Security Group
   |
   | HTTPS 443
   v
EC2 Security Group
```

The EC2 Security Group's inbound rule should use the ALB Security Group as its source, not `0.0.0.0/0`.

### **Scenario**

An EC2 instance is in a private subnet. It should receive HTTPS traffic from an ALB but must not accept HTTPS connections directly from the internet. How would you configure the Security Groups?

**Answer:**

- ALB Security Group: Allow inbound HTTPS from the internet.
- EC2 Security Group: Allow inbound HTTPS only from the ALB Security Group.
- Do not allow inbound HTTPS from `0.0.0.0/0` on the EC2 Security Group.

**Remember:** Security Group = resource-level firewall. NACL = subnet-level firewall.

## **8. CloudWatch — Monitoring and Observability**

CloudWatch helps monitor AWS resources and applications.

| Component  | Purpose                                           |
| ---------- | ------------------------------------------------- |
| Metrics    | Numeric measurements                              |
| Logs       | Application and service events                    |
| Alarms     | Trigger actions when monitored conditions are met |
| Dashboards | Visualize metrics and alarms                      |

### **Metrics**

Metrics show resource utilization and performance.

Examples:

- CPU utilization
- Network traffic
- Disk I/O
- Lambda errors

Memory utilization on EC2 generally requires the CloudWatch Agent; it is not automatically included in standard EC2 metrics.

### **Logs**

Logs capture application events.

For a Spark application, logs may contain:

- S3 input path
- Transformation steps
- Records processed
- Error messages and stack traces

Logs help troubleshoot failures and identify root causes.

### **Alarms**

Alarms monitor metrics against thresholds.

Example:

```
CPU Utilization > 80%
          |
          v
    CloudWatch Alarm
          |
          v
      SNS Alert
```

CloudWatch Alarms are primarily metric-based. For job success/failure notifications, you can use EventBridge with SNS or another target.

### **Scenario**

A Spark job is running slowly and eventually fails. Which CloudWatch components would you use?

**Answer:**

- Metrics: Check CPU, memory if configured, and other resource utilization.
- Logs: Inspect application steps and error messages.
- Alarms: Alert when monitored metrics exceed defined thresholds.

**Remember:**

- Metrics = how much or how well a resource is performing.
- Logs = what happened inside the application.
- Alarms = when a monitored condition requires attention.

## **9. CloudTrail — AWS API Auditing**

CloudTrail records AWS API activity.

It helps answer:

- Who performed the action?
- What action was performed?
- When did it happen?
- Which resource was affected?

### **Event types**

| Event type       | Example                                |
| ---------------- | -------------------------------------- |
| Management event | Creating an EC2 instance               |
| Data event       | Reading an S3 object using `GetObject` |

S3 object-level data events must be enabled to record activities such as `GetObject`, `PutObject`, and `DeleteObject`.

### **CloudWatch vs CloudTrail**

| CloudWatch                  | CloudTrail                   |
| --------------------------- | ---------------------------- |
| Monitors operational health | Audits AWS API activity      |
| CPU, metrics, logs, alarms  | User, action, time, resource |
| Why is my job failing?      | Who changed the IAM policy?  |

### **Scenario**

An S3 object was deleted, and you need to find out who deleted it. Which service and event would you investigate?

**Answer:**\
Use CloudTrail and look for the S3 `DeleteObject` data event. S3 object-level data events must be enabled.

**Remember:** CloudTrail = who did what in AWS.

## **10. AWS Billing and Cost Management**

AWS charges based on resource usage and service-specific pricing models.

### **Important services**

| Service            | Purpose                          |
| ------------------ | -------------------------------- |
| Billing            | View charges                     |
| Cost Explorer      | Analyze spending and cost trends |
| AWS Budgets        | Set spending or usage thresholds |
| Pricing Calculator | Estimate costs before deployment |

### **Cost Explorer**

Use Cost Explorer to identify which services are consuming the most budget.

Example:

| Service     | Monthly cost |
| ----------- | ------------ |
| EC2         | $20          |
| S3          | $5           |
| NAT Gateway | $35          |
| Glue        | $10          |

This helps identify which service is contributing most to the bill.

### **AWS Budgets**

You can create a monthly budget and configure alerts.

Example:

- Budget: $20
- Alert at 80%
- Alert at 100%

A budget alert does not automatically stop resources. Automated actions can be configured separately.

### **Scenario**

Your AWS bill suddenly increases. How would you investigate and prevent further unexpected spending?

**Answer:**

- Use Cost Explorer to identify which services increased spending.
- Configure AWS Budgets for spending alerts.
- Stop or terminate unused resources.
- Review expensive services such as NAT Gateway, MSK, MWAA, and Redshift.

### **Cost optimization**

- Stop unused EC2 instances.
- Terminate resources after completing labs.
- Use S3 lifecycle policies.
- Avoid over-provisioning Glue workers.
- Monitor data transfer and storage costs.
- Configure budgets before creating resources.

**Remember:** Cost Explorer = analyze spending. Budgets = alert when spending reaches a threshold.

# **Final Phase 1 Architecture**

All these concepts work together in a basic AWS application architecture.

[Building an End-to-End Web Solution Architecture with AWS | Austin Corso](https://images.openai.com/static-rsc-4/DnybwBBc5taS0x2kCdqn0Jed7Ts96ld-i-yf_J0Ly_9Lc5J7Q3fgSydhdesHnNxJwpu35p-0vhByT_4pyPMpapGU9Ul1Z2iFJ_GW1utCHskkdIBxPzAWnIFGcKqSOwDplI0O9q9MygHr_fxux0b7oVEGMjplMifvU-ofP7Xth5M?purpose=inline)

[austincorso.com](https://austincorso.com/2017/01/18/building-end-to-end-web-solution-architecture-amazon-web-services.html?utm_source=chatgpt.com)

```
                         Internet
                            |
                            v
                    Internet Gateway
                            |
                    Public Subnets
                            |
                       ALB + SG
                            |
                    Private Subnets
                            |
                        EC2 + SG
                            |
                       EBS Volumes

VPC:
  ├── Subnets
  ├── Route Tables
  ├── Internet Gateway
  └── NAT Gateway

Monitoring:
  ├── CloudWatch → Metrics, Logs, Alarms
  └── CloudTrail → AWS API Auditing

Cost:
  ├── Cost Explorer
  └── AWS Budgets
```

## **Phase 1 — Final understanding**

You should now be able to explain:

1. How Regions and AZs support high availability.
2. How IAM Roles provide secure AWS access.
3. How EC2, EBS, and VPC work together.
4. How public and private subnets differ.
5. How IGW and NAT Gateway provide internet connectivity.
6. How Security Groups restrict traffic.
7. How CloudWatch monitors operational health.
8. How CloudTrail audits AWS activity.
9. How AWS Budgets and Cost Explorer help manage costs.

**Phase 1 is complete.** These concepts form the foundation for Phase 2: Amazon S3 and Data Lake Fundamentals.