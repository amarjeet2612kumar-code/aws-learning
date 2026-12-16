# AWS Learning – EC2 and EBS Practical Notes

## 1. EC2 – Elastic Compute Cloud

### 1.1 Objective

Launch an EC2 instance, configure secure access, inspect the instance and understand how EC2 integrates with other AWS services.

### 1.2 EC2 Instance Configuration

We launched the following instance:

| Configuration | Value |
|---|---|
| Instance Name | aws-learning-ec2 |
| AMI | Ubuntu Server 24.04 LTS |
| Instance Type | t3.micro |
| vCPU | 2 |
| Memory | Approximately 1 GiB |
| Region | Asia Pacific (Mumbai) |
| Region Code | ap-south-1 |
| Availability Zone | ap-south-1b |
| Root EBS Volume | 8 GiB gp3 |
| Private IP | 172.31.7.215 |
| Initial Public IP | 3.7.68.91 |

### 1.3 Important EC2 Concepts

- **EC2:** Virtual server provided by AWS.
- **AMI:** Template containing the operating system and configuration used to launch an EC2 instance.
- **Instance Type:** Defines CPU, memory, networking and other hardware capabilities.
- **Region:** Geographic location where AWS resources are deployed.
- **Availability Zone:** Isolated location within an AWS Region.
- **Key Pair:** Used to authenticate SSH connections to an EC2 instance.
- **EBS:** Persistent block storage that can be attached to an EC2 instance.

---

## 2. EC2 Practical Exercises

### Practical 1: Launch an EC2 Instance

**Steps:**

1. Open AWS Console.
2. Navigate to EC2.
3. Select Launch Instance.
4. Provide an instance name.
5. Select Ubuntu Server 24.04 LTS.
6. Choose instance type `t3.micro`.
7. Create or select a key pair.
8. Configure network settings.
9. Configure the root EBS volume.
10. Launch the instance.

**Expected result:** An EC2 instance is created and becomes available.

### Practical 2: Connect to EC2

We practised two connection methods.

**Method 1 – EC2 Instance Connect**

1. Open EC2 Console.
2. Select the instance.
3. Click Connect.
4. Select EC2 Instance Connect.
5. Connect using the browser terminal.

**Method 2 – SSH using Windows PowerShell**

Command:

```bash
ssh -i "aws-learning-key.pem" ubuntu@<PUBLIC-IP>
```

Important:
- SSH uses TCP port 22.
- The `.pem` file contains the private key.
- The Security Group must allow SSH traffic.
- Never share the private key.

### Practical 3: Inspect EC2 Instance

We executed the following Linux commands after connecting.

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Check operating system |
| `lscpu` | Check CPU details |
| `free -h` | Check memory usage |
| `df -h` | Check filesystem disk usage |
| `lsblk` | List block devices and partitions |
| `hostname -I` | Display private IP addresses |
| `curl -4 ifconfig.me` | Check public IP address |

**Important distinction:**

- `lsblk` displays block devices and partitions.
- `df -h` displays mounted filesystem capacity and usage.

### Practical 4: Configure Security Group

**Objective:** Control network traffic reaching the EC2 instance.

We configured these inbound SSH rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP |
| SSH | TCP | 22 | EC2 Instance Connect managed prefix list |

Important concepts:

- Security Groups act as virtual firewalls.
- They are associated with EC2 network interfaces.
- Security Groups are stateful.
- They support allow rules, not explicit deny rules.
- Avoid opening SSH to `0.0.0.0/0`.

### Practical 5: Create and Attach IAM Role

**Objective:** Allow EC2 to access AWS services without hardcoding credentials.

We created:

Role name: `EC2-S3-Learning-Role`

Attached policies:

- `AmazonSSMManagedInstanceCore`
- `CloudWatchAgentServerPolicy`

Then we attached the role to our running EC2 instance.

Important concepts:

- IAM roles provide temporary credentials.
- Applications running on EC2 can obtain credentials through instance metadata.
- Avoid storing AWS access keys and secret keys directly in application code.
- Follow the principle of least privilege.

**Note:** We have not yet configured S3-specific permissions. We will do that during the S3 practical.

---

# 3. EBS – Elastic Block Store

## 3.1 Objective

Understand how to create, attach, format, mount, resize, back up and restore EBS volumes.

## 3.2 Root Volume vs Additional Volume

Our EC2 instance initially had an 8 GiB root volume.

We created an additional EBS volume for data storage.

| Volume | Initial Size | Purpose |
|---|---:|---|
| Root volume | 8 GiB | Operating system |
| Additional volume | 1 GiB | Application/data storage |

Important concepts:

- Root volume contains the operating system.
- Additional volumes can store application data.
- EBS provides persistent block storage.
- EBS volumes are associated with a specific Availability Zone.

---

# 4. EBS Practical Exercises

## Practical 1: Create an Additional EBS Volume

Steps:

1. Open EC2 Console.
2. Navigate to Elastic Block Store → Volumes.
3. Select Create volume.
4. Choose General Purpose SSD (gp3).
5. Configure size as 1 GiB.
6. Select the same Availability Zone as EC2.
7. Create the volume.
8. Select the volume and choose Attach volume.
9. Select the EC2 instance.

**Important:** An EBS volume must be in the same Availability Zone as the EC2 instance for direct attachment.

## Practical 2: Identify the Attached Disk

Command:

```bash
lsblk
```

Our additional disk appeared inside Ubuntu as:

```text
/dev/nvme1n1
```

Important:

The device name displayed inside Linux may differ from the device name specified in the AWS Console.

## Practical 3: Format the EBS Volume

Command:

```bash
sudo mkfs -t ext4 /dev/nvme1n1
```

Explanation:

- `mkfs`: Creates a filesystem.
- `ext4`: Filesystem type.
- `/dev/nvme1n1`: Target block device.

**Warning:** Formatting an existing volume can destroy its previous filesystem data.

## Practical 4: Create a Mount Directory

Command:

```bash
sudo mkdir -p /data
```

Purpose:

Creates a directory that will act as the mount point.

## Practical 5: Mount the EBS Volume

Command:

```bash
sudo mount /dev/nvme1n1 /data
```

Verify:

```bash
df -hT /data
```

Purpose:

Makes the EBS filesystem accessible through the `/data` directory.

## Practical 6: Configure Persistent Mounting

**Problem:** A normal mount command does not automatically mount the volume after a reboot.

To solve this, we configured `/etc/fstab`.

First, retrieve the UUID:

```bash
sudo blkid /dev/nvme1n1
```

Example UUID from our practical:

```text
de7f8ce6-eaec-4228-a40d-600e9bfc0452
```

Add the following entry to `/etc/fstab`:

```text
UUID=de7f8ce6-eaec-4228-a40d-600e9bfc0452 /data ext4 defaults,nofail 0 2
```

Verify:

```bash
sudo mount -a
findmnt /data
df -hT /data
```

Important concepts:

- UUID uniquely identifies a filesystem.
- `/etc/fstab` defines filesystems to mount automatically.
- `nofail` allows the system to boot even if the volume is unavailable.
- UUID is more reliable than depending on device names.

We verified automatic mounting after stopping and starting the EC2 instance.

## Practical 7: Create an EBS Snapshot

**Objective:** Create a point-in-time backup of an EBS volume.

We created a test file:

```bash
sudo nano /data/backup-test.txt
```

Content:

```text
AWS EBS Snapshot Backup and Recovery Test
```

Then:

1. Open EC2 Console.
2. Navigate to Volumes.
3. Select the additional EBS volume.
4. Choose Actions → Create snapshot.
5. Provide a description.

Snapshot description:

```text
aws-learning-ebs-backup
```

Important concepts:

- A snapshot is a point-in-time backup of an EBS volume.
- Snapshots are managed by AWS.
- EBS snapshots are incremental after the initial snapshot.
- A snapshot can be used to create a new EBS volume.

## Practical 8: Restore a Volume from a Snapshot

Steps:

1. Open EC2 Console.
2. Navigate to Snapshots.
3. Select the snapshot.
4. Choose Create volume from snapshot.
5. Select the required Availability Zone.
6. Create the volume.
7. Attach it to an EC2 instance.

**Important:** Select the same Availability Zone as the EC2 instance if you want to attach the restored volume directly.

We initially created a restored volume in the wrong AZ. It could not be attached to our EC2 instance. We deleted it and recreated it in the correct AZ.

## Practical 9: Mount and Recover Snapshot Data

We identified the restored volume:

```bash
lsblk
```

The restored disk appeared as:

```text
/dev/nvme2n1
```

Create a mount directory:

```bash
sudo mkdir -p /restore
```

Mount:

```bash
sudo mount /dev/nvme2n1 /restore
```

Verify:

```bash
ls -l /restore
cat /restore/backup-test.txt
```

**Result:** We successfully recovered the original file from the snapshot.

## Practical 10: Incremental Snapshot

We modified the original volume by creating another file:

```bash
sudo nano /data/incremental-test.txt
```

Content:

```text
Second backup - incremental snapshot test
```

We created another snapshot.

Description:

```text
aws-learning-ebs-incremental-backup
```

Then we restored this snapshot into another EBS volume.

The restored disk appeared as:

```text
/dev/nvme3n1
```

Created a mount directory:

```bash
sudo mkdir -p /restore2
```

Mounted:

```bash
sudo mount /dev/nvme3n1 /restore2
```

Verified:

```bash
ls -l /restore2
```

Both files were available:

- `backup-test.txt`
- `incremental-test.txt`

**Result:** We verified that the latest snapshot could recover the data available at that point in time.

## Practical 11: Resize an EBS Volume

**Objective:** Increase the storage capacity of an existing EBS volume.

We resized the original additional volume:

```text
1 GiB → 2 GiB
```

Steps:

1. Open EC2 Console.
2. Navigate to Volumes.
3. Select the additional volume.
4. Choose Modify volume.
5. Change the size to 2 GiB.
6. Apply the modification.
7. Verify the disk size inside EC2.

Command:

```bash
lsblk
```

Initially, the block device showed 2 GiB, but the filesystem still showed its previous capacity.

We expanded the ext4 filesystem:

```bash
sudo resize2fs /dev/nvme1n1
```

Verify:

```bash
df -hT /data
```

Important distinction:

| Operation | Purpose |
|---|---|
| Modify EBS volume | Increases block device capacity |
| `resize2fs` | Expands the ext4 filesystem |

Increasing EBS volume capacity does not automatically expand the filesystem.

---

# 5. Important EBS Concepts and Questions

## 5.1 EBS Volume vs Snapshot

| EBS Volume | EBS Snapshot |
|---|---|
| Provides block storage | Provides point-in-time backup |
| Can be attached to EC2 | Cannot be attached directly |
| Can be formatted and mounted | Must first be restored into a volume |
| Exists in a specific AZ | Can create volumes in different AZs |
| Used for active storage | Used for backup and recovery |

## 5.2 What is an Incremental Snapshot?

An incremental snapshot stores the data blocks that have changed since the previous snapshot.

Example:

- Snapshot 1: Initial backup.
- Snapshot 2: Only newly changed blocks are added to the backup storage.
- Snapshot 3: Further changed blocks are added.

AWS manages the snapshot chain. Deleting an earlier snapshot does not make later snapshots unusable.

## 5.3 Can We Restore a Snapshot into Another AZ?

Yes.

Example:

Original EC2:

```text
Region: ap-south-1
AZ: ap-south-1b
```

We can create a snapshot and restore it into a new volume in:

```text
Region: ap-south-1
AZ: ap-south-1a
```

The new volume can then be attached to an EC2 instance in `ap-south-1a`.

However, a volume created in `ap-south-1a` cannot be directly attached to an instance in `ap-south-1b`.

## 5.4 Can We Restore a Snapshot into Another Region?

Yes.

Steps:

1. Create a snapshot in the source Region.
2. Copy the snapshot to the target Region.
3. Create an EBS volume from the copied snapshot.
4. Select the required Availability Zone.
5. Attach it to an EC2 instance in that AZ.

## 5.5 Can We Restore a Snapshot to the Same EC2 Instance?

Yes.

We can create a new volume from the snapshot and attach it to the original EC2 instance, provided both are in the same AZ.

We can also restore a snapshot into a new volume and attach it to another EC2 instance.

## 5.6 Does a Snapshot Depend on the Original Volume?

No.

A snapshot is an independent backup managed by AWS.

Deleting the original additional EBS volume does not automatically delete its snapshots.

Similarly, deleting a snapshot does not delete the original EBS volume.

## 5.7 Can We Automate EBS Snapshots?

Yes. AWS provides two relevant options:

**Amazon Data Lifecycle Manager (DLM)**

- Automates EBS snapshot creation.
- Defines backup schedules.
- Configures retention policies.
- Supports snapshot lifecycle management.

**AWS Backup**

- Centralized backup management.
- Supports multiple AWS services, including EBS, EC2, RDS and EFS.
- Provides backup plans and retention policies.

We discussed these services conceptually but did not perform the automation practical.

---

# 6. Scenario-Based Questions and Answers

## Scenario 1: EC2 Instance Is Running but SSH Is Not Working

**Question:**

You launched an EC2 instance successfully, but you cannot connect using SSH. How would you troubleshoot?

**Answer:**

I would check:

1. Whether the instance is running.
2. Whether it has a reachable public IP.
3. Whether the Security Group allows inbound TCP port 22 from my IP.
4. Whether the correct private key is being used.
5. Whether the network ACL and route table permit connectivity.
6. Whether the SSH service is running inside the instance.

I would also verify that I am using the correct username for the selected AMI.

For Ubuntu, the default username is generally `ubuntu`.

## Scenario 2: Public IP Changes After Restart

**Question:**

Your EC2 public IP changes after stopping and starting the instance. Why?

**Answer:**

The default public IPv4 address is generally released when an EC2 instance is stopped.

When the instance starts again, AWS may assign a different public IP.

If a static public IP is required, we can allocate and associate an Elastic IP.

## Scenario 3: EC2 Needs Access to S3

**Question:**

An application running on EC2 needs to read and write files in an S3 bucket. How would you provide access securely?

**Answer:**

I would:

1. Create an IAM role for EC2.
2. Attach an appropriate S3 permissions policy.
3. Scope permissions to the required bucket and objects.
4. Attach the role to the EC2 instance.
5. Allow the application to obtain temporary credentials through the instance role.

I would avoid hardcoding access keys and secret keys in application code.

## Scenario 4: EC2 Disk Is Full

**Question:**

A Spark application running on EC2 fails because the disk is full. How would you resolve it?

**Answer:**

First, I would identify the disk usage:

```bash
df -h
```

Then identify the block devices:

```bash
lsblk
```

I would inspect large directories and logs to understand the reason for disk consumption.

If additional capacity is required:

1. Increase the EBS volume size through AWS Console.
2. Wait for the modification to become available.
3. Expand the partition if required.
4. Expand the filesystem using the appropriate filesystem utility.
5. Verify the new capacity using `df -h`.

For ext4, the filesystem expansion command is:

```bash
sudo resize2fs <device>
```

## Scenario 5: EBS Volume Is Not Visible Inside Linux

**Question:**

You attached an EBS volume through AWS Console, but it is not visible in your expected mount directory. What would you check?

**Answer:**

I would troubleshoot in this order:

1. Verify the volume state in AWS Console.
2. Confirm that the volume is attached to the correct EC2 instance.
3. Check that both resources are in the same AZ.
4. Run `lsblk` to identify the disk.
5. Check whether the filesystem exists using `sudo blkid`.
6. Mount the filesystem if it is already formatted.

I would not format the disk immediately because it might contain existing data.

## Scenario 6: EBS Volume Cannot Be Attached to EC2

**Question:**

You created an EBS volume in `ap-south-1a`, but your EC2 instance is in `ap-south-1b`. Why can't you attach it?

**Answer:**

EBS volumes are Availability Zone-specific.

The volume and EC2 instance must be in the same AZ for direct attachment.

To resolve this:

1. Create a snapshot of the existing volume.
2. Select Create volume from snapshot.
3. Choose `ap-south-1b`.
4. Create the new volume.
5. Attach it to the EC2 instance.

## Scenario 7: Application Data Is Accidentally Deleted

**Question:**

A developer accidentally deletes important files from an EBS volume. How would you recover them?

**Answer:**

If a suitable snapshot exists:

1. Identify the latest snapshot taken before the deletion.
2. Create a new EBS volume from that snapshot.
3. Select the same AZ as the EC2 instance.
4. Attach the restored volume.
5. Mount it at a separate directory.
6. Verify the recovered files.
7. Copy the required files back to the original volume.

I would avoid immediately replacing the original volume. First, I would verify the recovered data.

## Scenario 8: EBS Volume Was Deleted

**Question:**

An EBS volume was accidentally deleted. Can we recover its data?

**Answer:**

If a snapshot was created before deletion, we can restore the snapshot into a new EBS volume.

If no snapshot or other backup exists, recovery may not be possible through the normal EBS restore process.

This is why regular backups and retention policies are important.

## Scenario 9: EC2 Instance Is Accidentally Terminated

**Question:**

An EC2 instance is terminated accidentally. What happens to its EBS volumes?

**Answer:**

It depends on the volume's DeleteOnTermination setting.

- If enabled, the associated volume is deleted when the instance is terminated.
- If disabled, the volume is retained.

For important data volumes, we should configure lifecycle settings appropriately and maintain backups.

## Scenario 10: EBS Volume Size Increased but Linux Still Shows Old Capacity

**Question:**

You increased an EBS volume from 1 GiB to 2 GiB through AWS Console, but Linux still shows approximately 1 GiB. Why?

**Answer:**

There are two separate operations:

1. Increasing the EBS block device capacity.
2. Expanding the partition/filesystem to use the additional capacity.

For an ext4 filesystem, after ensuring the partition is correctly expanded if applicable, we use:

```bash
sudo resize2fs <device>
```

Then verify:

```bash
df -hT
```

## Scenario 11: EC2 Instance Is Stopped. Will EBS Data Be Lost?

**Question:**

If we stop an EC2 instance, will the attached EBS data be deleted?

**Answer:**

No.

EBS is persistent storage. Data remains available when the instance is stopped.

When the instance starts again, the EBS volume can be used as before.

However, EBS storage charges continue while the volume exists.

## Scenario 12: Need Disaster Recovery in Another Region

**Question:**

A banking application runs in Mumbai. The business requires recovery if the Mumbai Region becomes unavailable. How can EBS help?

**Answer:**

I would implement a cross-Region backup strategy.

1. Create regular EBS snapshots.
2. Copy snapshots to another AWS Region.
3. Define appropriate retention policies.
4. During disaster recovery, create volumes from the copied snapshots.
5. Launch or use EC2 instances in the recovery Region.
6. Attach the restored volumes.
7. Recover the application and validate the data.

For a complete DR solution, we also need networking, application deployment, database recovery, DNS/failover and RTO/RPO planning.

## Scenario 13: Need Automatic EBS Backups

**Question:**

The organization wants automatic EBS snapshots every day and wants to retain backups for 30 days. How would you implement this?

**Answer:**

I can use Amazon Data Lifecycle Manager.

I would:

1. Create a lifecycle policy.
2. Define the target volumes using tags.
3. Configure the snapshot schedule.
4. Set the retention period to 30 days.
5. Enable the policy.

For centralized backup management across multiple AWS services, I would consider AWS Backup.

## Scenario 14: Multiple EC2 Instances Need Shared Storage

**Question:**

Two EC2 instances need to access the same shared filesystem. Would you use EBS?

**Answer:**

For a shared file-based storage requirement, I would generally consider Amazon EFS.

EBS is primarily block storage and is normally attached to an individual EC2 instance.

EFS provides a managed shared network filesystem that multiple supported EC2 instances can access.

## Scenario 15: How Would You Store Spark Application Data?

**Question:**

You are running Spark applications on EC2. Where would you store application data?

**Answer:**

It depends on the workload:

- EBS: Local persistent block storage, temporary processing data or application-specific storage.
- EFS: Shared filesystem accessed by multiple instances.
- S3: Durable object storage for data lakes, raw data, curated data and long-term storage.

For a production data lake, S3 is generally preferred for durable analytical storage, while EBS can support local processing requirements.

---

# 7. Questions Discussed During Our Practical

These are additional questions raised while performing the hands-on exercises.

### Q1. Why can't an EBS volume be attached to an EC2 instance in another AZ?

Because EBS volumes are AZ-specific. Direct attachment requires the volume and EC2 instance to be in the same AZ.

### Q2. Can we restore a snapshot to another EC2 instance?

Yes. Create a new EBS volume from the snapshot, select the AZ of the target EC2 instance and attach it.

### Q3. Can we restore a snapshot to the same EC2 instance?

Yes. Create a new volume from the snapshot and attach it to the original EC2 instance, provided both are in the same AZ.

### Q4. Is a snapshot a recovery point?

Yes. A snapshot represents the point-in-time state of the EBS volume when the snapshot was taken.

It can be used to create a new EBS volume and recover data.

### Q5. Does an incremental snapshot contain only changed data?

AWS stores incremental snapshots by retaining only the blocks that have changed since the previous snapshot, while managing the snapshot data required for restoration.

### Q6. If we delete the original volume, will the snapshot also be deleted?

No. Snapshots are independent of the original volume.

Deleting the volume does not automatically delete its snapshots.

### Q7. Can we delete snapshots before deleting the EBS volume?

Yes. Snapshots and EBS volumes have independent lifecycles.

Deleting a snapshot does not affect the original volume. However, make sure you no longer need that recovery point.

### Q8. Why did we use UUID in `/etc/fstab` instead of `/dev/nvme1n1`?

Device names can change depending on attachment order and device enumeration.

UUID identifies the filesystem and provides more reliable persistent mounting.

### Q9. Why did we use `nofail` in `/etc/fstab`?

It allows the operating system to continue booting even if the specified volume is unavailable.

This is useful for additional data volumes that are not essential for booting.

### Q10. Why did `lsblk` show 2 GiB but `df -h` still show the old capacity?

Because the block device was resized, but the filesystem had not yet been expanded.

We used `resize2fs` to expand the ext4 filesystem.

### Q11. Will stopping EC2 stop EBS charges?

No. Stopping an EC2 instance generally stops its compute charges, but attached EBS storage continues to incur charges.

### Q12. Can we automate snapshot creation?

Yes. Amazon Data Lifecycle Manager and AWS Backup support automated backup workflows.

We covered these conceptually and skipped the automation practical.

---

# 8. EC2 and EBS Cost Management

During our practical, we also discussed AWS costs.

Important points:

| Resource | Cost consideration |
|---|---|
| Running EC2 | Compute charges |
| Stopped EC2 | Normally no instance compute charges |
| Root EBS volume | Storage charges continue |
| Additional EBS volume | Storage charges continue while it exists |
| EBS snapshots | Snapshot storage charges |
| Elastic IP | Charges may apply depending on usage and association |
| Data transfer | Charges may apply depending on traffic and destination |

### Cleanup Performed

After completing the practical, we:

- Unmounted `/restore2`, `/restore` and `/data`.
- Removed the additional volume entry from `/etc/fstab`.
- Detached the three additional EBS volumes.
- Deleted the three additional volumes.
- Deleted the two learning snapshots.
- Retained the EC2 instance.
- Retained its original 8 GiB root EBS volume.

**Important:** Stopping EC2 does not remove EBS storage charges.

Always verify unused resources after completing AWS practicals.

---

# 9. Quick Command Reference

| Command | Purpose |
|---|---|
| `cat /etc/os-release` | Check OS |
| `lscpu` | Check CPU |
| `free -h` | Check memory |
| `df -h` | Check filesystem usage |
| `df -hT` | Check filesystem type and usage |
| `lsblk` | List block devices |
| `sudo blkid` | Identify filesystem UUID |
| `sudo mkfs -t ext4 <device>` | Create ext4 filesystem |
| `sudo mkdir -p /data` | Create mount directory |
| `sudo mount <device> /data` | Mount filesystem |
| `sudo umount /data` | Unmount filesystem |
| `findmnt /data` | Verify mount |
| `sudo mount -a` | Mount filesystems defined in fstab |
| `sudo resize2fs <device>` | Expand ext4 filesystem |
| `cat /etc/fstab` | View persistent mount configuration |

---

# 10. Practical Completion Checklist

## EC2

- [x] Launch EC2 instance.
- [x] Understand AMI and instance types.
- [x] Create key pair.
- [x] Connect using EC2 Instance Connect.
- [x] Connect using SSH.
- [x] Inspect OS, CPU, RAM and disk.
- [x] Understand public and private IP.
- [x] Configure Security Group.
- [x] Create IAM role.
- [x] Attach IAM role to EC2.

## EBS

- [x] Understand root and additional volumes.
- [x] Create additional EBS volume.
- [x] Attach EBS volume.
- [x] Identify disk using `lsblk`.
- [x] Format using ext4.
- [x] Create mount directory.
- [x] Mount EBS volume.
- [x] Configure `/etc/fstab`.
- [x] Verify persistent mounting.
- [x] Create EBS snapshot.
- [x] Restore volume from snapshot.
- [x] Recover files from snapshot.
- [x] Understand incremental snapshots.
- [x] Resize EBS volume.
- [x] Expand filesystem using `resize2fs`.
- [x] Understand cross-AZ recovery.
- [x] Understand cross-Region recovery.
- [x] Understand DLM and AWS Backup.
- [x] Clean up additional volumes and snapshots.

---

# 11. Final Learning Summary

| Topic | Coverage |
|---|---|
| EC2 instance lifecycle | Practical |
| AMI and instance types | Theory + Practical |
| SSH and EC2 Instance Connect | Practical |
| Security Groups | Practical |
| IAM roles | Practical |
| EBS volume management | Practical |
| Linux filesystem management | Practical |
| Persistent mounting | Practical |
| EBS snapshots | Practical |
| Snapshot recovery | Practical |
| Incremental snapshots | Practical + Theory |
| EBS resizing | Practical |
| Cross-AZ recovery | Theory + Practical experience |
| Cross-Region recovery | Theory |
| Snapshot automation | Theory |
| AWS cost management | Practical discussion |

**EC2 and EBS modules are complete.**