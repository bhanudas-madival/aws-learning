# AWS SAA-C03 - Day 1

## Topics Covered

### AWS Fundamentals
- AWS = Amazon Web Services
- Cloud computing provides on-demand resources and easy scalability
- AWS services are used by organizations worldwide

### AWS Global Infrastructure
- Region = Geographic area containing multiple Availability Zones
- Availability Zone (AZ) = One or more isolated data centers within a Region
- AZs are connected using high-bandwidth, low-latency networking
- Region selection factors:
  - Compliance
  - Latency
  - Service Availability
  - Pricing

### Global vs Regional Services
- IAM = Global service
- EC2 = Regional service
- Resource visibility depends on selected Region for regional services

### IAM (Identity and Access Management)
- IAM is used to manage authentication and authorization
- Root User is created when the AWS account is created
- Best practice: use IAM Users for daily work
- IAM Groups help manage permissions for multiple users
- Users can belong to multiple groups
- Groups cannot contain other groups
- Permissions are defined using IAM Policies
- Follow the Principle of Least Privilege

### Hands-On Lab Completed
- Created AWS account
- Created IAM user: Bhanu
- Created Admin group
- Attached AdministratorAccess policy
- Added user to Admin group
- Created account alias: mbhanudas
- Logged in using IAM user
- Verified IAM user inherited permissions from Admin group

### Key Takeaways
- IAM is Global
- EC2 is Regional
- Root account should be used sparingly
- Groups simplify permission management
- AdministratorAccess provides full administrative permissions

📅 Day Commit – AWS IAM & CLI Fundamentals

Today I completed and practiced core AWS Identity and Access Management (IAM) concepts:

✅ IAM Users, Groups, and Policies
✅ Created and managed IAM users and groups
✅ Attached and tested IAM policies
✅ Understood AWS Console simultaneous sign-in behavior
✅ Learned IAM MFA concepts and configured MFA hands-on
✅ Learned AWS Access Keys and their use with CLI/SDK
✅ Installed and configured AWS CLI on Linux
✅ Practiced AWS CLI commands using configured credentials
✅ Explored AWS CloudShell and its regional availability

Key Takeaways:

* IAM controls authentication and authorization in AWS.
* Users inherit permissions through groups and attached policies.
* MFA adds an important security layer for AWS accounts.
* Access Keys enable programmatic access through AWS CLI and SDKs.
* AWS CLI allows managing AWS resources directly from the terminal.
* CloudShell provides a browser-based shell with AWS CLI preconfigured.

Hands-on Skills Gained:

* IAM user creation and permission management
* MFA configuration
* AWS CLI setup and credential configuration
* Basic AWS CLI operations
* CloudShell usage

# AWS SAA-C03 - IAM Reinforcement

## IAM Concepts

* Clarified AWS Account vs Root User vs IAM User
* Understood AWS Account contains:

  * Root User
  * IAM Users
  * Groups
  * Policies
  * Roles
  * AWS Resources

## Account Alias

* Confirmed Account Alias belongs to the AWS Account
* Verified Account Alias is not tied to a specific IAM User
* Understood IAM Users use the Account Alias login URL

## IAM Permissions

* Reviewed permission inheritance through IAM Groups
* Revisited AdministratorAccess policy behavior

## IAM Policy Structure

* Studied policy components:

  * Statement
  * Effect
  * Action
  * Resource
  * Condition
* Understood how IAM policies define permissions

## IAM & AWS CLI Revision

* Reviewed key IAM concepts from completed section
* Created concept and practical Anki cards for retention
* Identified high-value concepts for SAA-C03 preparation

# AWS SAA-C03 - EC2 Fundamentals

## AWS Budget Setup
- Learned AWS Budget for cost monitoring and alerts
- Understood importance of tracking AWS spending

## EC2 Basics
- EC2 (Elastic Compute Cloud) provides virtual servers in AWS
- EC2 instances can be launched on demand
- Learned basic EC2 launch workflow

## EC2 Instance Hands-On
- Launched an EC2 instance
- Selected AMI
- Selected Instance Type
- Configured Key Pair
- Configured Security Group
- Used User Data during instance launch

## EC2 User Data
- User Data runs automatically during instance startup
- Used User Data to automate website deployment
- Understood basic instance bootstrapping

## EC2 Instance Types
- Learned purpose of different instance families
- General Purpose
- Compute Optimized
- Memory Optimized
- Storage Optimized

## Security Groups
- Learned Security Groups act as instance-level firewalls
- Understood Inbound and Outbound Rules
- Security Groups contain Allow rules
- Learned common ports:
  - SSH (22)
  - HTTP (80)
  - HTTPS (443)
  - FTP (21)
  - RDP (3389)
## IAM & Region Review

### AWS Regions
- Latency
- Compliance / Data Residency
- Service Availability
- Cost

### Availability Zones
- Isolated data centers within a Region
- Connected by low-latency network
- Improve fault tolerance and availability

### IAM
- IAM Users
- IAM Groups
- IAM Policies
- IAM Roles
- Policy Inheritance
- MFA

### AWS CLI
- `aws configure`
- `aws --version`
- `aws sts get-caller-identity`

### IAM Roles
- Create Role
- Trusted Entity: EC2
- Attach permissions to EC2 without storing access keys

# AWS SAA-C03 - EC2 Fundamentals

## AWS Budget
- Learned how AWS Budgets help monitor costs and usage
- Understood budgets can be used to receive spending alerts

## Amazon EC2
- Learned EC2 (Elastic Compute Cloud) provides virtual servers in AWS
- Understood the basic EC2 instance launch workflow

## EC2 Instance Launch
- Launched EC2 instances through the AWS Console
- Selected AMI for the operating system
- Selected appropriate Instance Type
- Created and used a Key Pair
- Configured Security Groups
- Configured storage and networking options
- Added User Data during instance launch

## EC2 User Data
- Learned User Data executes automatically during the first instance boot
- Used User Data to automatically deploy a web server
- Verified the deployed website through the browser

## EC2 Instance Types
- Learned the EC2 naming convention
- Studied instance families:
  - General Purpose
  - Compute Optimized
  - Memory Optimized
  - Storage Optimized
- Understood when each family should be selected

## Security Groups
- Learned Security Groups act as stateful virtual firewalls
- Configured Inbound and Outbound Rules
- Understood Security Groups contain only Allow rules
- Practiced allowing HTTP and SSH access
- Reviewed common ports:
  - SSH (22)
  - FTP (21)
  - HTTP (80)
  - HTTPS (443)
  - RDP (3389)

## EC2 Connectivity
- Learned multiple methods to connect to EC2 instances:
  - SSH
  - OpenSSH (Windows 10/11)
  - PuTTY
  - EC2 Instance Connect
- Practiced SSH connectivity
- Learned common SSH troubleshooting steps

## IAM Roles for EC2
- Learned how IAM Roles provide temporary credentials to EC2 instances
- Understood why IAM Roles are preferred over Access Keys on EC2

## EC2 Purchasing Options
- Learned On-Demand Instances
- Learned Spot Instances
- Compared use cases and cost differences
- Performed hands-on with EC2 launch options

## Section Completion
- Completed Section 5: EC2 Fundamentals
- Created a minimal Anki deck covering important concepts and practical labs for long-term retention

# AWS SAA-C03 - EC2 Solutions Architect Associate Level

## Public IP vs Private IP vs Elastic IP
- Learned the differences between Private IP, Public IP and Elastic IP
- Understood when each IP type is assigned and used
- Practiced allocating and associating an Elastic IP with an EC2 instance
- Learned Elastic IPs are static public IPv4 addresses

## EC2 Placement Groups
- Learned the purpose of Placement Groups
- Studied the three placement strategies:
  - Cluster
  - Spread
  - Partition
- Understood the use cases and trade-offs of each strategy
- Performed hands-on creating and testing Placement Groups

## Elastic Network Interface (ENI)
- Learned what an ENI is and its purpose
- Understood primary and secondary private IP addresses
- Learned ENIs can be detached and attached to supported EC2 instances
- Performed hands-on working with ENIs

## EC2 Hibernate
- Learned the difference between Stop, Terminate and Hibernate
- Understood that Hibernate preserves the in-memory (RAM) state
- Learned Hibernate requirements and limitations
- Performed hands-on hibernating and resuming an EC2 instance

## Section Completion
- Completed Section 6: EC2 – Solutions Architect Associate Level
- Completed all hands-on labs and quiz

# AWS SAA-C03 - EC2 Instance Storage

## Amazon EBS (Elastic Block Store)
- Learned EBS provides persistent block storage for EC2 instances
- Understood EBS volumes are network-attached storage
- Learned EBS volumes are limited to a single Availability Zone
- Practiced creating, attaching, detaching and deleting EBS volumes
- Learned Delete-on-Termination behavior for root and additional volumes

## EBS Snapshots
- Learned snapshots provide point-in-time backups of EBS volumes
- Practiced creating and restoring EBS snapshots
- Learned snapshots can be copied across Availability Zones and Regions
- Studied Snapshot Archive, Recycle Bin and Fast Snapshot Restore (FSR)

## Amazon Machine Images (AMI)
- Learned an AMI is a customized template used to launch EC2 instances
- Practiced creating a custom AMI from an EC2 instance
- Launched a new EC2 instance from the custom AMI
- Learned AMIs are Region-specific and can be copied to other Regions

## EC2 Instance Store
- Learned the difference between Instance Store and EBS
- Understood Instance Store provides high-performance temporary local storage
- Learned Instance Store data is lost when the instance stops or hardware fails
- Identified suitable use cases such as cache, buffers and temporary data

## EBS Volume Types
- Studied General Purpose SSD (gp2, gp3)
- Studied Provisioned IOPS SSD (io1, io2)
- Studied Throughput Optimized HDD (st1)
- Studied Cold HDD (sc1)
- Learned appropriate workloads and performance characteristics for each volume type

## EBS Multi-Attach
- Learned io1/io2 volumes support Multi-Attach
- Understood a single EBS volume can be attached to multiple EC2 instances within the same Availability Zone
- Learned cluster-aware file systems are required

## EBS Encryption
- Learned EBS encryption uses AWS KMS
- Understood encryption protects data at rest, snapshots and data in transit between EC2 and EBS
- Learned how to encrypt an existing unencrypted volume using snapshots

## Amazon EFS (Elastic File System)
- Learned EFS is a managed NFS file system
- Understood EFS can be mounted by multiple EC2 instances across multiple Availability Zones
- Practiced creating and mounting an EFS file system
- Learned EFS uses Security Groups to control network access
- Compared EFS with EBS and identified appropriate use cases for each

## Section Completion
- Completed Section 7: EC2 Instance Storage
- Completed all hands-on labs, cleanup and quiz

Complete GitHub Pull Request workflow and collaboration practice

- Practiced feature branch workflow on GitHub
- Created and pushed a feature branch
- Opened a real Pull Request
- Reviewed Pull Request architecture and GitHub interface
- Explored Conversation, Commits, Files Changed, and Review workflow
- Merged a Pull Request into the main branch
- Practiced remote branch cleanup and synchronization
- Reinforced fork, origin/upstream, and GitHub collaboration concepts
AWS Fundamentals & IAM

**Date:** 27 July 2026

### Topics Covered

#### AWS Cloud Fundamentals
- AWS Cloud History
- AWS Cloud Facts
- AWS Cloud Use Cases

#### AWS Global Infrastructure
- AWS Regions
- Availability Zones (AZs)
- Edge Locations / Points of Presence
- Choosing the Right AWS Region
- Global vs Regional AWS Services

#### Identity & Access Management (IAM)
- IAM Users
- IAM Groups
- IAM Policies
- IAM Policy Structure
- IAM Policy Inheritance
- IAM Roles
- Password Policies
- Multi-Factor Authentication (MFA)
- MFA Device Options
- Access Keys
- AWS CLI
- AWS SDK
- IAM Security Tools
- IAM Best Practices

### Key Concepts Learned

- Difference between Regions, AZs, and Edge Locations
- Factors for selecting an AWS Region
- Global services vs Regional services
- IAM authentication and authorization
- Principle of Least Privilege
- IAM Users, Groups, Policies, and Roles
- Password policies and MFA for enhanced security
- Programmatic access using Access Keys
- Difference between AWS Management Console, CLI, and SDK
- IAM security recommendations and best practices

### Status

- ✅ Completed theory
- ⏳ Hands-on practice planned
EC2 Instance Storage

Today I studied AWS EC2 storage services and their use cases.

### Topics Covered

- Amazon EBS (Elastic Block Store)
- Delete on Termination
- EBS Snapshots
- Amazon Machine Image (AMI)
- EC2 Instance Store
- EBS Volume Types (gp3, gp2, io1, io2, st1, sc1)
- EBS Multi-Attach
- EBS Encryption
- Amazon EFS (Elastic File System)
- EFS Storage Classes
- EBS vs EFS vs Instance Store comparison

### Key Learnings

- Understood persistent vs ephemeral storage.
- Learned EBS snapshots, AMIs, and encryption.
- Explored EBS volume types and their use cases.
- Learned when to use EFS for shared storage.
- Compared EBS, EFS, and Instance Store for different workloads. :contentReference[oaicite:0]{index=0}
finish IAM & AWS CLI section

- Learned IAM users, groups, policies, and roles
- Practiced creating IAM users and groups
- Configured MFA for enhanced account security
- Learned AWS access keys, CLI, and SDK concepts
- Configured AWS CLI on Windows and Linux
- Practiced AWS CloudShell
- Explored IAM security tools and best practices
- Completed IAM summary and hands-on exercises
EC2 Fundamentals

- Practiced launching EC2 instances
- Configured User Data for web server setup
- Learned EC2 instance types
- Worked with Security Groups
- Practiced SSH connectivity and troubleshooting
- Explored EC2 Instance Connect
- Understood IAM Roles for EC2
- Learned EC2 purchasing options and Spot Instances
- Completed EC2 launch types hands-on and quiz
Topics Completed:
- Private IP vs Public IP vs Elastic IP
- Elastic IP Hands-on
- EC2 Placement Groups
- Placement Groups Hands-on
- Elastic Network Interfaces (ENI)
- ENI Hands-on
- ENI Extra Reading
- EC2 Hibernate
- EC2 Hibernate Hands-on

### Key Concepts Learned
- Difference between Private IP, Public IP, and Elastic IP
- Elastic IP allocation and association
- Cluster, Partition, and Spread Placement Groups
- ENI features, secondary private IPs, and multiple ENIs
- EC2 Hibernate requirements, limitations, and use cases
- Practical AWS Console experience through hands-on labs
AWS SAA-C03 – Section 8: High Availability and Scalability (ELB & ASG)

Completed topics:
- High Availability and Scalability concepts
- Elastic Load Balancer (ELB) Overview
- Application Load Balancer (ALB)
- ALB Hands-on
- Network Load Balancer (NLB)
- NLB Hands-on
- Gateway Load Balancer (GWLB)
- Sticky Sessions
- Cross-Zone Load Balancing
- SSL Certificates with ELB
- SSL Certificates Hands-on
- Connection Draining (Deregistration Delay)
- Auto Scaling Groups (ASG) Overview
- ASG Hands-on
- ASG Scaling Policies
- ASG Scaling Policies Hands-on
- Completed High Availability & Scalability Quiz

### Key Concepts Learned
- Difference between High Availability and Scalability
- Choosing the right AWS Load Balancer (ALB, NLB, GWLB)
- How ELB distributes traffic across multiple Availability Zones
- Session persistence using Sticky Sessions
- Cross-Zone Load Balancing behavior
- SSL/TLS termination with ELB
- Connection Draining (Deregistration Delay)
- Auto Scaling Groups for fault tolerance and automatic scaling
- Dynamic, Target Tracking, Step, and Scheduled Scaling Policies
Linux LVM (Logical Volume Manager)

### Topics Practiced
- Reviewed LVM architecture (PV → VG → LV)
- Created and managed Physical Volumes (PV)
- Created and extended Volume Groups (VG)
- Created Logical Volumes (LV)
- Formatted and mounted logical volumes
- Extended Logical Volumes and resized the filesystem
- Reviewed LVM management commands

### Commands Practiced
- pvcreate
- pvs
- vgcreate
- vgs
- lvcreate
- lvs
- lvextend
- resize2fs
- xfs_growfs (review)
- mkfs.ext4
- mount
- lsblk
- df -h

### Key Learning
- Understood how LVM provides flexible disk management.
- Learned the relationship between Physical Volumes, Volume Groups, and Logical Volumes.
- Practiced extending storage without recreating partitions.
## 26 September 2026

### AWS Support & Account Recovery Lab

#### Scenario

- Lost/unavailable root MFA/passkey

#### Practical Work

- Tried alternative MFA recovery
- Navigated AWS Support Center
- Created a support case without root login
- Provided account verification/contact details
- Await AWS Support response

#### Key Learning

- Understand the AWS Support account-recovery workflow
- Understand secure communication with AWS Support
## 27 September 2026

### EC2 Remote Administration Lab

#### EC2 Setup
- Launched an Amazon Linux 2023 EC2 instance
- Used a `t3.micro` instance
- Created and used an ED25519 key pair
- Enabled public IPv4 connectivity
- Configured a security group for SSH access

#### SSH Practical
- Located the EC2 private key from Windows Downloads using WSL
- Copied the key to `~/.ssh`
- Set secure permissions using `chmod 400`
- Connected to the EC2 instance using SSH
- Troubleshot SSH connectivity by checking the public IP and security-group rule

#### Key Learning
- EC2 SSH connection workflow
- SSH key-based authentication
- Security-group control of SSH access
- Difference between local WSL environment and remote EC2 environment
- Importance of terminating unused EC2 instances to avoid unnecessary charges

#### Practical Status
- SSH connection: Completed
- SCP upload/download: Not completed
- rsync synchronization: Not completed
- EC2 instance: Terminated after the practical
## 28 September 2026

### EC2 Remote Administration Lab

#### SSH
- Connected to an Amazon Linux 2023 EC2 instance using SSH
- Used an EC2 private key for authentication
- Secured the private key with `chmod 400`

#### File Transfer
- Uploaded a file from local WSL to EC2 using `scp`
- Downloaded a file from EC2 to local WSL using `scp`

#### Directory Synchronization
- Synchronized directories between local WSL and EC2 using `rsync`
- Used `rsync -avn` for a dry run before synchronization
- Used SSH key authentication with `rsync`

### Practical Status
- SSH connection: Completed
- SCP upload: Completed
- SCP download: Completed
- rsync synchronization: Completed
## AWS IAM — Users, Groups and Permissions

### Concepts Covered
- AWS Global and Regional services.
- IAM users, groups and policies.
- Root user vs IAM administrator.
- Principle of least privilege.
- Direct and inherited permissions.
- AWS account aliases and resource tagging.

### Hands-on Lab
- Created an IAM user with console access.
- Created an administrative IAM group.
- Attached the AWS-managed AdministratorAccess policy.
- Verified group-based permission inheritance.
- Configured an AWS account alias.
- Tested simultaneous console sign-in using separate browser sessions.
- Verified direct and group-based policy attachments.

### Security Best Practices
- Avoid using the root account for routine administration.
- Manage IAM user permissions through groups.
- Follow the principle of least privilege.
- Enable MFA for privileged identities.
- Prefer temporary credentials over long-term access keys.
## 2027-01-01 — AWS IAM: Identity Management and Security

### Identity and Access Management

- Understood IAM users, groups, roles and policies.
- Implemented group-based access management.
- Configured IAM users and administrator groups.
- Assigned managed policies to users and groups.
- Verified group-based permission inheritance.
- Configured an AWS account alias.
- Verified IAM user console access.
- Explored IAM resource tagging.
- Applied the principle of least privilege.

### IAM Policy Management

- Explored AWS-managed, customer-managed and inline policies.
- Studied IAM JSON policy structure and permission evaluation.
- Practiced policy creation using JSON and the visual editor.
- Understood direct and group-based policy attachments.
- Explored administrator and read-only permissions.
- Understood implicit deny and explicit deny.
- Reviewed AccessDenied troubleshooting scenarios.

Independent practical verification of policy management
is pending.

### AWS Console Session Management

- Explored simultaneous console sign-in.
- Understood switching between AWS identities and accounts.
- Used separate browser sessions for authentication verification.

### IAM Password Policy Implementation

Audited the default password policy and implemented a custom
account-level password policy based on simulated organizational
security requirements.

| Security Configuration | Implemented Setting |
|---|---|
| Minimum password length | 14 characters |
| Uppercase letters | Required |
| Lowercase letters | Required |
| Numbers | Required |
| Special characters | Required |
| Password expiration | 90 days |
| Password reuse prevention | Previous 5 passwords |
| Self-service password change | Enabled |
| Administrator reset | Not required after expiration |

Successfully saved and verified the custom password policy.

### Multi-Factor Authentication (MFA)

Audited existing root user MFA configuration:

- Virtual MFA authenticator application.
- Android passkey.
- Laptop passkey.

Verified MFA-protected authentication:

- Initiated a separate root user sign-in session.
- Confirmed that AWS enforced additional authentication.
- Successfully authenticated using a registered passkey.
- Verified access to the AWS Management Console.

Existing MFA devices were retained without unnecessary
reconfiguration.

### Security Best Practices

- Apply least privilege when assigning permissions.
- Prefer group-based permission management.
- Restrict root user access to essential administrative tasks.
- Use IAM administrator accounts for routine operations.
- Protect sensitive identities with MFA.
- Maintain alternative MFA methods to reduce account lockout risk.
- Understand the distinction between authentication and authorization.
- Remember that explicit deny overrides explicit allow.

### Practical Outcomes

- IAM user and group management verified.
- Custom account password policy implemented and verified.
- Root user MFA configuration audited.
- Passkey-based authentication successfully verified.
- No chargeable AWS resources provisioned during verified labs.
