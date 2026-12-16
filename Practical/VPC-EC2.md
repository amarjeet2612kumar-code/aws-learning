# AWS Learning – VPC Networking Practical Notes

## 1. Practical Summary

**Goal:** Build one VPC with a public and a private subnet, then test how each EC2 instance communicates with the internet and with the other instance.

**Result:**

- The public EC2 connected to the internet through the Internet Gateway.
- The private EC2 was reachable through the public EC2 using its private IP.
- The private EC2 could not reach the internet directly because its subnet had no route to an Internet Gateway or NAT Gateway.

## 2. Network Design

```text
Your computer
     │ SSH to public IP
     ▼
Internet
     │
Internet Gateway
     │
Public route table: 0.0.0.0/0 → Internet Gateway
     │
Public subnet: 10.0.1.0/24
Public EC2: private IP 10.0.1.124
     │
     │ VPC local route + Security Group permission
     ▼
Private subnet: 10.0.2.0/24
Private EC2: 10.0.2.126
     │
     └── No direct internet route; no NAT Gateway
```

## 3. Configuration Used

| Resource or setting | Value |
|---|---|
| AWS Region | Asia Pacific (Mumbai), `ap-south-1` |
| VPC name | `vpc-learning-lab` |
| VPC IPv4 CIDR | `10.0.0.0/16` |
| Public subnet | `public-subnet`, `10.0.1.0/24`, `ap-south-1a` |
| Private subnet | `private-subnet`, `10.0.2.0/24`, `ap-south-1a` |
| Internet Gateway | `igw-learning-lab`, attached to the VPC |
| Public route table | `rtb-public-learning` |
| Public route | `0.0.0.0/0 → Internet Gateway` |
| VPC local route | `10.0.0.0/16 → local` |
| Public EC2 | `public-ec2-lab`, Ubuntu, `t3.micro`, public IP enabled |
| Public Security Group | `public-lab`, inbound SSH from **My IP** |
| Private EC2 | `private-ec2-lab`, Ubuntu, `t3.micro`, no public IP |
| Private Security Group | `private-lab`, inbound SSH from `public-lab` |
| NAT Gateway | Not created |

The VPC and subnet CIDR ranges don’t overlap. A `/24` contains 256 IPv4 addresses; AWS reserves five in each subnet, leaving 251 assignable addresses. [AWS subnet sizing guide](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)

## 4. What We Built

### Step 1: Create the VPC

Created `vpc-learning-lab` with the CIDR `10.0.0.0/16`.

The VPC is the overall private network. The CIDR reserves an address range for the network and its subnets.

### Step 2: Create Two Subnets

Created:

- `public-subnet`: `10.0.1.0/24`
- `private-subnet`: `10.0.2.0/24`

A subnet is a smaller IP range inside a VPC. The subnet names are labels; the names themselves don’t make a subnet public or private.

### Step 3: Attach an Internet Gateway

Created `igw-learning-lab` and attached it to `vpc-learning-lab`.

An Internet Gateway provides a VPC connection to the internet. Attaching one alone does not give every subnet internet access; routes must direct traffic to it. AWS does not charge for the Internet Gateway itself, though internet data transfer charges may apply. [AWS Internet Gateway guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)

### Step 4: Configure the Public Route Table

Created `rtb-public-learning` with these routes:

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | `local` | Keep traffic within the VPC |
| `0.0.0.0/0` | `igw-learning-lab` | Send other IPv4 traffic to the Internet Gateway |

Associated this route table with **only** `public-subnet`.

The private subnet used the main route table, which had the local VPC route but no internet route.

### Step 5: Create Security Groups

**`public-lab`**

- Inbound: SSH (TCP port 22) from **My IP**.
- Outbound: default all-traffic rule.

**`private-lab`**

- Inbound: SSH (TCP port 22) from the `public-lab` Security Group.
- Outbound: default all-traffic rule.

A Security Group controls which connections reach an instance. The outbound rule by itself does not create a route to the internet.

### Step 6: Launch the Public EC2

Launched `public-ec2-lab` in `public-subnet` with:

- Ubuntu AMI
- Instance type `t3.micro`
- Key pair `aws-learning-key`
- Auto-assign public IP enabled
- Security Group `public-lab`

### Step 7: Launch the Private EC2

Launched `private-ec2-lab` in `private-subnet` with:

- Same Ubuntu AMI and instance type
- Key pair `aws-learning-key`
- Auto-assign public IP disabled
- Security Group `private-lab`

The private instance received private IP `10.0.2.126`, with no public IP.

## 5. Tests Performed

### Test A: Public EC2 to Internet

Connected to the public EC2 and ran:

```bash
curl -4 https://checkip.amazonaws.com
```

**Observed result:** `35.154.129.51`, matching the public EC2’s public IP.

**What it demonstrated:** The public EC2 had a public IP, its subnet used a route to the Internet Gateway, and its Security Group allowed the connection path.

### Test B: Reach the Private EC2 Through the Public EC2

From local Windows PowerShell, used SSH to reach the private instance through the public instance:

```powershell
ssh -i "C:\Users\Hp\Downloads\aws-learning-key.pem" `
  -o "IdentitiesOnly=yes" `
  -o "ProxyCommand=ssh -i C:\Users\Hp\Downloads\aws-learning-key.pem -o IdentitiesOnly=yes -W %h:%p ubuntu@35.154.129.51" `
  ubuntu@10.0.2.126
```

**Observed result:** The terminal opened a session on `ubuntu@ip-10-0-2-126`.

**What it demonstrated:** The public EC2 could reach the private EC2 over the VPC’s local route, and the private Security Group allowed SSH from `public-lab`.

The first `-J` ProxyJump command failed because the key wasn’t used successfully for the jump connection. The working `ProxyCommand` explicitly supplied the key for both SSH connections.

### Test C: Private EC2 to Internet

While logged into the private EC2, ran:

```bash
curl --connect-timeout 5 -4 https://checkip.amazonaws.com
```

**Observed result:** Connection timed out after about five seconds.

**What it demonstrated:** The private subnet had no direct route to the internet. The private instance could use the VPC local route to reach the public EC2, but that did not make the public EC2 an internet gateway or NAT device.

## 6. Important Concepts

- **VPC:** The private network boundary in AWS.
- **Subnet:** A smaller IP range inside the VPC, placed in one Availability Zone.
- **CIDR:** Notation for an IP range. `/16` is a larger range than `/24`.
- **Route table:** Directions for network traffic.
- **Local route:** Allows communication between IPs in the VPC CIDR.
- **Internet Gateway:** Connects a VPC to the internet when routes and public IP addressing are configured.
- **Public subnet:** A subnet whose associated route table sends internet-bound traffic to an Internet Gateway. An instance also needs a public IP for direct IPv4 internet communication.
- **Private subnet:** A subnet without a direct route to an Internet Gateway.
- **Security Group:** Instance-level traffic rules. Security Groups are stateful.
- **Bastion / jump host:** A public server used as a controlled path to reach a private server.
- **NAT Gateway:** Lets private subnet resources initiate outbound internet connections without giving them public IPs. It was not part of this practical.

An Internet Gateway route doesn’t alone guarantee that an instance is publicly reachable. Public IP addressing and Security Group and network rules also matter. [AWS Internet Gateway guide](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)

## 7. Questions Asked During the Practical

**What are we trying to achieve?**  
Build and test a network path: public EC2 to the internet, and public EC2 to private EC2 over the VPC network.

**Does attaching an Internet Gateway make a subnet public?**  
No. The subnet’s route table must direct internet-bound traffic to the gateway. For direct IPv4 internet access, an EC2 instance also needs a public IP.

**Can the private EC2 connect to the internet through the public EC2?**  
Not automatically. The public EC2 is not a NAT device. A NAT Gateway or a configured NAT instance is needed for private subnet outbound internet access.

**Why could the private EC2 be reached from the public EC2?**  
Both instances were in the same VPC. The VPC local route allowed internal traffic, and `private-lab` allowed SSH from `public-lab`.

**Why did the private EC2’s curl command time out when its outbound rule allowed all traffic?**  
Security Group rules allow or block traffic, but they don’t create a network path. The private subnet’s route table had no internet route.

**What is the difference between “VPC only” and “VPC and more”?**  
“VPC only” creates the VPC. You add and configure subnets and routes yourself. “VPC and more” can create several networking components automatically.

**Can the same VPC concepts be used with other AWS services?**  
Yes. VPCs, subnets, routes, and Security Groups are common networking concepts, but each service has its own way of joining or connecting to a VPC.

## 8. Scenario-Based Interview Questions and Answers

**Scenario 1: An EC2 instance has a public IP, but it cannot reach the internet. What would you check?**  
Check that its subnet’s route table has `0.0.0.0/0` pointing to an attached Internet Gateway. Then check the Security Group, network ACL, and instance firewall.

**Scenario 2: Two EC2 instances are in different subnets in the same VPC, but SSH fails. Is a new VPC route always needed?**  
Usually no. The VPC local route covers traffic within the VPC CIDR. Check whether the destination Security Group allows SSH from the source instance or its Security Group, and review network ACLs and OS firewalls.

**Scenario 3: A private EC2 needs to download software updates but must not accept direct inbound internet connections. What would you use?**  
Use a NAT Gateway in a public subnet and add a default route in the private subnet’s route table to the NAT Gateway. Private resources can initiate outbound connections; unsolicited inbound internet connections are not directly enabled.

**Scenario 4: Why use different CIDRs for public and private subnets?**  
Each subnet needs its own non-overlapping address range inside the VPC CIDR. Non-overlapping ranges let AWS identify which subnet owns an IP address.

**Scenario 5: Why is an EC2 instance in a “public” subnet still unreachable from the internet?**  
The instance may lack a public IP, the route table may lack a route to an Internet Gateway, or the Security Group / network ACL / OS firewall may block the connection.

## 9. Cost Notes

- The VPC, subnets, route tables, Security Groups, and Internet Gateway have no separate hourly charge. Internet data transfer and public IPv4 addresses can still incur charges. [VPC pricing](https://aws.amazon.com/vpc/pricing/), [Security Group documentation](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- The EC2 launch screen showed `t3.micro` Linux pricing of **$0.0112 per hour** at the time of the practical. Instance prices can change; check the launch screen and current regional pricing.
- AWS lists a charge for public IPv4 addresses. The pricing page currently shows **$0.005 per hour** for in-use and idle public IPv4 addresses in commercial regions. [AWS VPC pricing](https://aws.amazon.com/vpc/pricing/)
- A NAT Gateway was not created. NAT Gateways incur hourly and per-gigabyte processing charges. [NAT Gateway pricing guidance](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-pricing.html)
- EC2 compute charges stop after an instance enters `shutting-down` or `terminated`. Preserved EBS volumes and snapshots may continue to incur storage charges. [EC2 termination guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html), [EBS volume preservation guidance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/preserving-volumes-on-termination.html)

## 10. Cleanup Status

The two lab instances, `public-ec2-lab` and `private-ec2-lab`, were terminated.

The EC2 console screenshot also showed `aws-learning-ec2` as **Terminated**, although it was outside the lab cleanup target. Check **EC2 → Volumes** and **Snapshots** for any data you intend to retain before deleting storage.

The following lab cleanup steps were still pending at the last confirmed point:

1. Delete `private-lab`, then `public-lab`.
2. Delete `public-subnet` and `private-subnet`.
3. Delete `rtb-public-learning`.
4. Detach and delete `igw-learning-lab`.
5. Delete `vpc-learning-lab`.
6. Check for any remaining lab EBS volumes, snapshots, or allocated Elastic IPs.

## 11. Completion Checklist

- [x] Create a custom VPC with a planned CIDR.
- [x] Create public and private subnets with non-overlapping CIDRs.
- [x] Attach an Internet Gateway.
- [x] Create a public route table and associate only the public subnet.
- [x] Add the default IPv4 route through the Internet Gateway.
- [x] Configure separate Security Groups for public and private EC2 instances.
- [x] Launch a public EC2 with a public IP.
- [x] Verify public EC2 internet access using `curl`.
- [x] Launch a private EC2 without a public IP.
- [x] Connect to the private EC2 through the public EC2.
- [x] Verify that the private EC2 has no direct internet access.
- [x] Terminate the two lab EC2 instances.
- [ ] Remove remaining lab VPC resources and verify no billable storage or addresses remain.

