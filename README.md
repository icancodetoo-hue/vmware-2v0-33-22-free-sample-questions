# VMware Cloud Professional (2V0-33.22) Free Sample Questions

Prepare for the **VMware Cloud Professional** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/vmware/2v0-33-22/).*

## Sample Questions

### Question 1

As per company policy, all administrator level accounts need to have their password changed on a regular basis. The cloudadmin@vmc.local account password is changed by an administrator from the vSphere Client.
Another administrator is using the credentials in the VMware Cloud console and gets an ‘access denied’ error.
What could be the problem?

- A) The password change email confirmation has NOT been approved by the organization owner
- B) The password should only be changed through the VMware Cloud console
- C) The new password is NOT synchronized with the password that is displayed for the Default vCenter user account
- D) The password should be changed by escalation of privileges

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The new password is NOT synchronized with the password that is displayed for the Default vCenter user account**
</details>

---

### Question 2

A cloud administrator is in the process of troubleshooting a non-compliant object.
How can the administrator change a VM storage policy for an ISO image?

- A) Modify the default VM storage policy and recreate the ISO image
- B) Modify the default VM storage policy
- C) Apply a new VM storage policy
- D) Attach the ISO image to a virtual machine

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Modify the default VM storage policy and recreate the ISO image**
</details>

---

### Question 3

A cloud administrator is deploying a new private cloud in Google Cloud VMware Engine and wants to allow for maximum growth.

What are two valid subnet sizes that meet the requirement for the VMware vSphere/vSAN subnet? (Choose two.)

- A) /23
- B) /20
- C) /24
- D) /21
- E) /22

<details>
<summary>Click to reveal answer</summary>

**Answer: D) /21 and E) /22**
</details>

---

### Question 4

A cloud administrator is managing a VMware Cloud environment consisting of a single cluster with two hosts.

The administrator is trying to create a new virtual machine and is getting the following error message:

Cannot complete file creation operation. There are currently 2 usable fault domains. The operation requires 3 more usable fault domains. Failed to create object.

What could be causing this issue?

- A) There is insufficient CPU and memory based on the current virtual machine resource reservation settings
- B) vSphere Distributed Resource Scheduler (DRS) is enabled
- C) The VM storage policy is configured incorrectly for the cluster
- D) One of the hosts is in maintenance mode

<details>
<summary>Click to reveal answer</summary>

**Answer: D) One of the hosts is in maintenance mode**
</details>

---

### Question 5

Which two components are required in order to deploy a Tanzu Kubernetes Grid cluster in a VMware Cloud environment? (Choose two.)

- A) Supervisor namespace
- B) vSphere resource pool
- C) vSphere VM folder
- D) Tanzu CLI
- E) YAML manifest file

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Supervisor namespace and D) Tanzu CLI**
</details>

---

### Question 6

When configuring Hybrid Linked Mode, what is the maximum supported latency between an on-premises environment and a VMware Cloud on AWS software-defined data center (SDDC)?

- A) 200 milliseconds round trip
- B) 250 milliseconds round trip
- C) 150 milliseconds round trip
- D) 100 milliseconds round trip

<details>
<summary>Click to reveal answer</summary>

**Answer: D) 100 milliseconds round trip**
</details>

---

### Question 7

The VMware Cloud on Dell EMC subscription entitles companies to services and support in addition to the server and rack hardware and SDDC software.
Which two services are included in the subscription? (Choose two.)

- A) Onsite support for hardware break-fix within four hours
- B) Remote lifecycle management of the SDDC software
- C) Automated capacity forecasting and expansion
- D) Remote lifecycle management of virtual machine operating system software
- E) Professional services assistance with application migration

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Onsite support for hardware break-fix within four hours and B) Remote lifecycle management of the SDDC software**
</details>

---

### Question 8

An organization is running multiple applications that span different public clouds. The cloud administrator is asked to perform budget management, cost reporting and cost forecasting from a single platform.
Which VMware Cloud service can the cloud administrator use to meet this requirement?

- A) VMware vRealize Operations Cloud
- B) VMware vRealize Network Insight Cloud
- C) VMware vRealize Log Insight Cloud
- D) CloudHealth by VMware

<details>
<summary>Click to reveal answer</summary>

**Answer: D) CloudHealth by VMware**
</details>

---

### Question 9

A cloud administrator successfully configures a policy-based VPN between an on-premises data center and an instance of VMware Cloud software-defined data center (SDDC). Although the workloads are reachable from both locations over the IP network, the cloud virtual machines cannot access an on-premises web service.

What should the cloud administrator check first to resolve this issue?

- A) On-premises gateway settings
- B) On-premises DNS settings
- C) VMware Cloud gateway settings
- D) VMware Cloud DNS settings

<details>
<summary>Click to reveal answer</summary>

**Answer: C) VMware Cloud gateway settings**
</details>

---

### Question 10

Which three organizational aspects need to be considered to successfully transition to a cloud operating model? (Choose three.)

- A) People
- B) Technology
- C) Process
- D) Branding
- E) Budget
- F) Facilities

<details>
<summary>Click to reveal answer</summary>

**Answer: A) People and B) Technology and C) Process**
</details>

---

### Question 11

A cloud administrator is managing a Google Cloud VMware Engine environment with a single cluster consisting of 28 hosts. The administrator needs to scale the environment and, based on estimates from the application team, requires seven additional hosts.

What should the administrator do?

- A) Provision a new cluster
- B) Add seven hosts to the existing cluster
- C) Provision a new private cloud
- D) Nothing; the cluster will scale automatically

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Provision a new cluster**
</details>

---

### Question 12

When configuring VMware Cloud Disaster Recovery (VCDR), with what can protection groups and disaster recovery plans be associated?

- A) Only a single vCenter instance in the on-premises data center or VMware Cloud software-defined data center (SDDC)
- B) Multiple vCenter instances in the same VMware Cloud software-defined data center (SDDC) or on-premises data center
- C) Multiple vCenter instances in the same VMware Cloud software-defined data center (SDDC) or only a single vCenter in the on-premises data center
- D) Only a single vCenter instance in the VMware Cloud software-defined data center (SDDC) or multiple vCenter instances in the on-premises data center

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Only a single vCenter instance in the on-premises data center or VMware Cloud software-defined data center (SDDC)**
</details>

---

### Question 13

A cloud administrator is tasked with deploying two virtual machines (APP01 and APP02) to a software-defined data center (SDDC) with multiple clusters hosted in VMware Cloud on AWS based on the following requirements:
APP01 and APP02 should NOT run on the same host.
Only three hosts in the SDDC are entitled to run the software installed on these servers.
All entitled hosts are in cluster 1.
Which two actions should the administrator take to meet these requirements? (Choose two.)

- A) Create a Disable DRS vMotion policy
- B) Create a VM-VM anti-affinity policy
- C) Deploy APP01 to Cluster 1 and APP02 to cluster 2
- D) Create a VM-Host anti-affinity policy
- E) Create a VM-Host affinity policy

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Create a VM-VM anti-affinity policy and E) Create a VM-Host affinity policy**
</details>

---

### Question 14

Which four steps must a cloud administrator take to deploy a new private cloud in Azure VMware Solution? (Choose four.)

- A) Identify the maximum number of hosts needed for future capacity
- B) Identify the desired availability zone
- C) Identify a management CIDR of size /22
- D) Open a support request with Microsoft Azure requesting capacity
- E) Identify a management CIDR of size /20
- F) Identify the desired region
- G) Identify the current number of hosts needed

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Identify a management CIDR of size /22 and D) Open a support request with Microsoft Azure requesting capacity and F) Identify the desired region and G) Identify the current number of hosts needed**
</details>

---

### Question 15

A cloud administrator is looking to migrate several dozen workloads from their on-premises location to a VMware public cloud using the vMotion feature of VMware HCX. A total of three networks will need to be stretched for the migration. They will also be utilizing the capabilities of the WAN appliance to optimize migration traffic.
Based on this scenario, how many IP addresses would need to be reserved for the on-premises deployment of VMware HCX?

- A) four
- B) five
- C) three
- D) six

<details>
<summary>Click to reveal answer</summary>

**Answer: A) four**
</details>

---

### Question 16

A cloud administrator is asked to validate a proposed internetworking design that will provide connectivity to a VMware Cloud on AWS environment from multiple company locations.
The following requirements must be met:
Connectivity to the VMware Cloud on AWS environment must support high-throughput data transfer.
Connectivity to the VMware Cloud on AWS environment must NOT have a single point of failure.
Any network traffic between on-premises company locations must be sent over a private IP address space.
Which design decisions should be made to meet these network connectivity requirements?

- A) Configure a Direct Connect from headquarters to VMware Cloud on AWS.
Use a private VIF for this connection.
Configure a secondary, standby Direct Connect from headquarters using a public VIF.
Configure dual, redundant, policy-based IPsec VPN connections from each regional office to VMware Cloud on AWS
- B) Configure a Direct Connect from headquarters to VMware Cloud on AWS.
Use a public VIF for this connection.
Configure a route-based IPsec VPN tunnel as a secondary method of connectivity from headquarters to VMware Cloud on AWS.
Configure dual, redundant, route-based IPsec VPN connections from each regional office to VMware Cloud on AWS
- C) Configure a Direct Connect from headquarters to VMware Cloud on AWS.
Use a private VIF for this connection.
Configure a route-based IPsec VPN tunnel as a secondary method of connectivity from headquarters to VMware Cloud on AWS, taking care to enable the “Use VPN as Backup to Direct Connect” option.
Configure dual, redundant, route-based IPsec VPN connections from each regional office to VMware Cloud on AWS
- D) Configure a Direct Connect from headquarters to VMware Cloud on AWS.
Use a private VIF for this connection.
Configure a policy-based IPsec VPN tunnel as a secondary method of connectivity from headquarters to VMware Cloud on AWS, taking care to enable the “Use VPN as Backup to Direct Connect” option.
Configure dual, redundant, policy-based IPsec VPN connections from each regional office to VMware Cloud on AWS

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Configure a Direct Connect from headquarters to VMware Cloud on AWS.
Use a private VIF for this connection.
Configure a route-based IPsec VPN tunnel as a secondary method of connectivity from headquarters to VMware Cloud on AWS, taking care to enable the “Use VPN as Backup to Direct Connect” option.
Configure dual, redundant, route-based IPsec VPN connections from each regional office to VMware Cloud on AWS**
</details>

---

### Question 17

A cloud administrator is asked to evaluate a number of disaster recovery solutions for the business. The current on-premises environment is built around the latest version of VMware vSphere 7.0.
The following requirements must be met:
Follow an on-demand cloud consumption model

Must be a managed offering -
Deliver a recovery point objective (RPO) of no more than 30 minutes
Rapid power-on of recovered virtual machines, assuming cloud capacity availability
Must accommodate for single region failure
Which solution would meet these requirements?

- A) VMware Cloud Disaster Recovery
- B) VMware Cloud on AWS Stretched Cluster
- C) VMware vSphere Replication
- D) VMware Site Recovery Manager

<details>
<summary>Click to reveal answer</summary>

**Answer: A) VMware Cloud Disaster Recovery**
</details>

---

### Question 18

A cloud administrator is looking to migrate several dozen workloads from their on-premises location to a VMware public cloud using VMware HCX. A total of nine networks will need to be stretched for the migration. They will also be utilizing the capabilities of the WAN appliance for the migration.
HCX appliance requirements are as follows:

• HCX Manager: 4 vCPU, 12GB Memory
• HCX-IX Interconnect: 8 vCPU, 3GB Memory
• HCX Network Extension: 8 vCPU, 3GB Memory
• HCX WAN Optimization: 8 vCPU, 14GB Memory

What are the on-premises vCPU and memory component requirements for this VMware HCX deployment?

- A) 36 vCPUs, 35GB of memory
- B) 30 vCPUs, 36GB of memory
- C) 28 vCPUs, 32GB of memory
- D) 32 vCPUs, 40GB of memory

<details>
<summary>Click to reveal answer</summary>

**Answer: A) 36 vCPUs, 35GB of memory**
</details>

---

### Question 19

A customer needs to set up a self-managed VDI solution that can be deployed to any VMware Cloud.
Which two VMware solutions can meet this requirement? (Choose two.)

- A) VMware Dynamic Environment Manager (DEM)
- B) VMware ThinApp
- C) VMware Workspace ONE Unified Endpoint Management (UEM)
- D) VMware Horizon
- E) VMware Workspace ONE Access

<details>
<summary>Click to reveal answer</summary>

**Answer: D) VMware Horizon and E) VMware Workspace ONE Access**
</details>

---

### Question 20

In VMware Cloud Disaster Recovery (VCDR), a protection group consists of which two components? (Choose two.)

- A) Members
- B) Policies for snapshots
- C) Virtual Machine File System (VMFS) datastores
- D) VM customizations
- E) Clusters

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Members and B) Policies for snapshots**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 2V0-33.22 Practice Simulator**](https://mockingowl.com/exams/vmware/2v0-33-22/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 2V0-33.22 Exam**](https://mockingowl.com/exams/vmware/2v0-33-22/)

---

*2V0-33.22 practice test, VMware Cloud Professional exam, 2V0-33.22, VMware cloud certification, cloud professional cert*
