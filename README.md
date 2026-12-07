# AWS EC2 to Azure Migration with Azure Migrate

![AWS](https://img.shields.io/badge/Source-AWS%20EC2-FF9900?logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Target-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Tool](https://img.shields.io/badge/Tool-Azure%20Migrate-0078D4)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-yellow)
![Time](https://img.shields.io/badge/Time-4%E2%80%936%20hours-lightgrey)

## [🎬 Watch Me Build This Lab!](https://streamable.com/wlxcix)

---

## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [How the Migration Works](#3-how-the-migration-works)
4. [Cost Warning](#4-cost-warning)
5. [Prerequisites](#5-prerequisites)
6. [Lab Variables](#6-lab-variables)
7. [Step-by-Step Instructions](#7-step-by-step-instructions)
8. [Validation](#8-validation)
9. [Security Considerations](#9-security-considerations)
10. [Troubleshooting](#10-troubleshooting)
11. [Teardown](#11-teardown)
12. [Key Takeaways](#12-key-takeaways)

---

## 1. Overview

Companies move workloads between clouds for cost, compliance, consolidation, or because they acquired a business running on a different platform. This lab performs a complete **cloud-to-cloud migration** of a Windows Server running on **AWS EC2** into **Azure** using **Azure Migrate**.

The migration covers the full lifecycle:

**Discover > Assess > Replicate > Test > Cut over > Tear down**

Both cloud environments are built with **Terraform**, split into two independent roots (`aws-side` and `azure-side`) so each side can be destroyed on its own. Steps that Terraform cannot do (creating the Azure Migrate project, registering the appliances, enabling replication) are done in the Azure portal.

**What this lab demonstrates**

- Building a source environment in AWS and a staging/target environment in Azure with Infrastructure as Code
- Deploying and registering the Azure Migrate discovery appliance and the replication appliance
- Assessing Azure readiness, sizing, and cost before moving anything
- Continuous replication, a non-disruptive test migration, and a production-style cutover
- Cleaning up two clouds in the right order

**Tools used:** Terraform, AWS CLI, Azure CLI, Azure Migrate, Azure Site Recovery (under the hood), Recovery Services vault

---

## 2. Architecture

### 2.1 Cross-Cloud Environment

```mermaid
flowchart LR
    subgraph AWS["AWS Account"]
        subgraph VPC["VPC: vpc-migrate-yourname (10.0.0.0/16)"]
            subgraph SN["Public subnet (10.0.1.0/24)"]
                EC2["EC2 Windows Server 2022 (t3.medium)<br/>ec2-migrate-source-yourname<br/>SOURCE MACHINE"]
            end
            IGW["Internet gateway"]
        end
        IAMU["IAM user: svc-azure-migrate-yourname<br/>(access key for the appliance)"]
    end

    INET(("Internet<br/>no VPN between clouds"))

    subgraph AZ["Azure Subscription - East US"]
        subgraph RGS["Resource Group: rg-migrate-source-yourname"]
            subgraph VNET["VNet: vnet-migrate-yourname (10.1.0.0/16), snet-migrate (10.1.1.0/24)"]
                DISC["Discovery appliance VM<br/>vm-mig-appl-yourname"]
                REPL["Replication appliance VM<br/>vm-mig-repl-yourname"]
            end
            STG[("Replication cache storage<br/>stmigrateyourname")]
            RSV["Recovery Services vault<br/>rsv-migrate-yourname"]
            LAW["Log Analytics workspace<br/>law-migrate-yourname"]
        end
        PROJ["Azure Migrate project<br/>migrate-project-yourname<br/>(created manually in the portal)"]
        subgraph RGT["Resource Group: rg-migrate-target-yourname"]
            NSGT["NSG: nsg-migrate-target-yourname"]
            TVM["Migrated VM<br/>(created at cutover)"]
        end
    end

    EC2 --- IGW
    IGW --- INET
    DISC -- "1. Discovery (WinRM)" --> INET
    INET -. "reaches EC2 public IP" .-> EC2
    EC2 -- "2. Disk replication" --> REPL
    REPL -- "3. Writes to cache" --> STG
    REPL --- RSV
    DISC -- "inventory" --> PROJ
    PROJ --- LAW
    STG -- "4. Cutover builds disks" --> TVM
    NSGT -.-> TVM
    IAMU -. "keys entered in appliance" .-> DISC
```

### 2.2 Migration Lifecycle

```mermaid
flowchart TD
    A["Part 1: Terraform aws-side<br/>VPC, EC2 source, IAM"] --> B["Verify EC2 via RDP"]
    B --> C["Part 2: Terraform azure-side<br/>RGs, VNet, storage, vault, workspace"]
    C --> D["Part 3: Create Migrate project (portal)<br/>Deploy and register discovery appliance"]
    D --> E["Discovery: EC2 appears in project"]
    E --> F["Part 4: Assessment<br/>Readiness, sizing, cost"]
    F --> G["Part 5: Deploy and register replication appliance"]
    G --> H["Enable replication<br/>Initial sync 20-60 min"]
    H --> I{"Status: Protected?"}
    I -- "No" --> H
    I -- "Yes" --> J["Part 6: Test migration<br/>Verify, then clean up test VM"]
    J --> K["Cutover (Migrate)"]
    K --> L["Verify migrated VM via RDP"]
    L --> M["Teardown: stop replication,<br/>destroy both sides"]
```

### 2.3 What Terraform Builds vs. What Is Done by Hand

| Component | How it is created |
|-----------|-------------------|
| AWS VPC, subnet, internet gateway, route table, security group | Terraform (`aws-side`) |
| EC2 source VM, IAM role/policy/instance profile, IAM user and access key | Terraform (`aws-side`) |
| Azure resource groups, VNet, subnet, cache storage, Log Analytics, Recovery Services vault, target NSG | Terraform (`azure-side`) |
| Discovery appliance VM and replication appliance VM | Terraform (`azure-side`) |
| **Azure Migrate project** | **Portal.** The `azurerm` provider has no resource for it |
| Appliance software install and registration | Portal and RDP session |
| Discovery, assessment, replication, test migration, cutover | Portal |
| Migrated VM and its public IP | Created by Azure Migrate, then Azure CLI |

---

## 3. How the Migration Works

1. The **discovery appliance** is deployed in Azure and registered with the Azure Migrate project.
2. It is given credentials so it can inventory the EC2 instance. Azure Migrate treats AWS instances as **physical servers**, so there is no hypervisor integration. The inventory is reported to the project.
3. An **assessment** checks Azure readiness and recommends a VM size and monthly cost.
4. A separate **replication appliance** (configuration server) handles disk-level replication using **Azure Site Recovery** under the hood. For AWS sources a replication appliance is **always required**.
5. Disk changes stream continuously from AWS into the **cache storage account**, then into managed disks.
6. A **test migration** boots a copy of the VM in isolation. A **cutover** creates the real VM from the latest synchronized disk.

> **Two appliances, two jobs.** The discovery appliance builds inventory and assessments. The replication appliance moves the data. They are separate VMs.

> **A note on "agentless".** VMware migrations can be agentless. AWS and other physical-server sources are different: replication relies on a replication appliance and the Azure Site Recovery Mobility service on the source machine, which the replication appliance can push-install when it has valid guest credentials. Plan for that when opening network ports and supplying credentials (see [Troubleshooting](#10-troubleshooting)).

---

## 4. Cost Warning

This lab uses paid resources in **both** clouds. Estimated cost if everything is destroyed within a day:

| Resource | Estimated cost |
|----------|----------------|
| EC2 `t3.medium` (Windows) | ~$0.08/hour |
| Azure appliance VM (`Standard_A4_v2`), **two of them** | ~$0.40/hour each |
| Azure Storage (replication cache, ~30 GB) | ~$0.60/day |
| Azure target VM (`Standard_B2s`, after cutover) | ~$0.05/hour |
| **Typical total for a full-day lab** | **~$5 to $10** |

> Both appliance VMs run for the whole lab, so the Azure compute portion is roughly double a single-appliance estimate. **Deallocate the appliance VMs when you pause**, create a budget alert (see [Lab 05](../lab05-governance-hardening/README.md)), and destroy everything when finished.

---

## 5. Prerequisites

### Accounts and permissions

- [ ] **AWS account** with programmatic access
- [ ] **Azure subscription** (Owner or Contributor on the subscription)
- [ ] An **IAM user for Terraform** (`terraform-migrate-lab`) with access keys. It must be allowed to create **EC2 and VPC resources and IAM roles, policies, users, and access keys**, because the configuration creates IAM resources. `AmazonEC2FullAccess` and `AmazonVPCFullAccess` alone are **not enough**; add IAM permissions (for example `IAMFullAccess`) for the lab, then remove the user afterward.
- [ ] The AWS account must **not** be blocked by an Organization service control policy (SCP) that denies EC2 or VPC actions (see Troubleshooting)

### Tools

**macOS**

```bash
# Terraform
brew tap hashicorp/tap && brew install hashicorp/tap/terraform

# AWS CLI
brew install awscli
aws configure   # Access Key ID, Secret Access Key, region, output format: json

# Azure CLI
brew install azure-cli
az login
az account set --subscription "Azure subscription 1"
```

**Windows (PowerShell)**

```powershell
# Install AWS CLI: https://aws.amazon.com/cli/
aws configure

# Install Azure CLI: https://aka.ms/installazurecliwindows
az login
az account set --subscription "Azure subscription 1"
```

### Verify both CLIs

```bash
aws sts get-caller-identity
az account show
```

Both must return account information without errors before you continue.

### Folder setup

Two separate Terraform roots so each side can be destroyed independently.

**macOS**

```bash
mkdir ~/aws-to-azure-migrate && cd ~/aws-to-azure-migrate
mkdir aws-side azure-side
touch aws-side/{main,variables,outputs}.tf aws-side/terraform.tfvars
touch azure-side/{main,variables,outputs}.tf azure-side/terraform.tfvars
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Path "$HOME\aws-to-azure-migrate"
cd "$HOME\aws-to-azure-migrate"
New-Item -ItemType Directory -Path aws-side, azure-side
New-Item -ItemType File aws-side\main.tf, aws-side\variables.tf, aws-side\outputs.tf, aws-side\terraform.tfvars
New-Item -ItemType File azure-side\main.tf, azure-side\variables.tf, azure-side\outputs.tf, azure-side\terraform.tfvars
```

### Repository hygiene (do this before your first commit)

`terraform.tfvars` holds passwords, and Terraform state holds the AWS secret access key in plain text. **Neither belongs in Git.**

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
crash.log
```

Commit a sanitized `terraform.tfvars.example` with placeholder values instead.

---

## 6. Lab Variables

| Item | Value |
|------|-------|
| AWS region | Your choice (default `us-east-1`). Must match the AMI and availability zone |
| AWS VPC / subnet | `10.0.0.0/16` / `10.0.1.0/24` |
| Source EC2 | `ec2-migrate-source-[yourname]`, Windows Server 2022, `t3.medium`, 30 GB `gp3` |
| Azure region | `East US` |
| Azure VNet / subnet | `vnet-migrate-[yourname]` (`10.1.0.0/16`) / `snet-migrate` (`10.1.1.0/24`) |
| Source (staging) resource group | `rg-migrate-source-[yourname]` |
| Target resource group | `rg-migrate-target-[yourname]` |
| Cache storage account | `stmigrate[yourname]` (lowercase, max 24 characters, globally unique) |
| Recovery Services vault | `rsv-migrate-[yourname]` |
| Log Analytics workspace | `law-migrate-[yourname]` |
| Migrate project | `migrate-project-[yourname]` (portal) |
| Discovery appliance | `vm-mig-appl-[yourname]`, `Standard_A4_v2`, registered as `appliance-migrate-[yourname]` |
| Replication appliance | `vm-mig-repl-[yourname]`, `Standard_A4_v2`, Windows Server **2022** |

> The two VNet ranges deliberately differ (`10.0.0.0/16` vs `10.1.0.0/16`) so there is no address overlap if you later connect the clouds with a VPN or peering.

---

## 7. Step-by-Step Instructions

### Part 1: Build the AWS Source Environment

The `aws-side` configuration creates:

| Resource group | Purpose |
|----------------|---------|
| VPC, internet gateway, subnet, route table + association | Network with a route to the internet (needed because there is no VPN) |
| Security group | Allows 443 and 3389 inbound, all outbound |
| IAM role, policy, attachment, instance profile | Permissions for the instance |
| EC2 Windows Server 2022 | The **source machine** to migrate |
| IAM user, policy attachment, access key | Credentials for the Azure Migrate appliance |

**Key design points**

- `enable_dns_hostnames = true` gives the instance a public DNS hostname.
- A **user data** script sets the Administrator password from your variable, so you can RDP in without decrypting a key-pair password.
- Windows requires a password of at least 12 characters with upper, lower, number, and symbol.
- Security group names **cannot begin with `sg-`**. Use a name such as `migrate-source-sg-[yourname]`.

**Variables you must set** (`aws-side/terraform.tfvars`, never commit):

```hcl
aws_region     = "us-east-1"
yourname       = "yourname"
admin_password = "<strong password>"
# windows_ami = "<AMI ID valid for your region>"   # required if not using us-east-1
```

**Find a valid AMI for your region**

```bash
aws ec2 describe-images --region <your-region> --owners amazon \
  --filters "Name=name,Values=Windows_Server-2022-English-Full-Base-*" "Name=state,Values=available" \
  --query "sort_by(Images, &CreationDate)[-1].ImageId" --output text
```

**Deploy**

```bash
cd ~/aws-to-azure-migrate/aws-side
terraform init
terraform plan
terraform apply
```

**Expected result:** `Plan: 14 to add`. Deployment takes 3 to 5 minutes. Windows takes longer to initialize, so wait about 5 more minutes before connecting.

Save the values you need later:

```bash
terraform output ec2_public_ip
terraform output ec2_instance_id
terraform output migrate_access_key_id
terraform output -raw migrate_secret_access_key
```

#### Step 1F: Verify the EC2 instance

- **macOS:** open Microsoft Remote Desktop, add a PC using the public IP, user `Administrator`, and the password from `terraform.tfvars`.
- **Windows:** `mstsc /v:$(terraform output -raw ec2_public_ip)`

**Expected result:** a Windows Server desktop. Note the **computer name** (it will look like `EC2AMAZ-XXXXXXX`). You will compare it after cutover.

### Part 2: Build the Azure Target Environment

The `azure-side` configuration creates:

| Resource | Purpose |
|----------|---------|
| Source resource group, VNet, subnet | Staging network for the appliances |
| Target resource group | Where the migrated VM lands. Separate so migration infrastructure can be removed without touching the new VM |
| `null_resource` placeholder | Documents the manual Azure Migrate project step |
| Storage account (`Standard`, `StorageV2`, LRS, TLS 1.2) | **Replication cache** |
| Log Analytics workspace | Stores discovery and migration data |
| Recovery Services vault | Holds replication state (Azure Site Recovery) |
| Target NSG | For the migrated VM |

**Notes**

- `azurerm_migrate_project` does not exist in the `azurerm` provider. The project is created manually in Part 3.
- The cache storage account must be `Standard` / `StorageV2`. Azure Migrate validates this.
- If the storage account name is taken (names are global), append digits, for example `stmigrate[yourname]1`, and use that name everywhere it appears.
- Keep Recovery Services **soft delete enabled** (the Azure default). See [Teardown](#11-teardown) for the effect on cleanup.

**Deploy**

```bash
cd ~/aws-to-azure-migrate/azure-side
terraform init
terraform plan
terraform apply
terraform output
```

**Expected result:** `Plan: 9 to add`. Deployment takes 3 to 4 minutes.

### Part 3: Deploy and Register the Discovery Appliance

#### Step 3A: Create the project and generate the key

1. In the Azure portal, search for **Azure Migrate**.
2. Create the project: resource group `rg-migrate-source-[yourname]`, name `migrate-project-[yourname]`, geography **United States**.
3. Open **Servers, databases and web apps**, then under **Assessment tools** click **Discover**.
4. **Are your machines virtualized?** Select **Yes, with another cloud provider (AWS, GCP, etc.)**.
5. **Where do you want to migrate to?** Select **Azure VM**.
6. Select the project and name the appliance `appliance-migrate-[yourname]`.
7. Click **Generate key** and **save the project key** somewhere you can reach from inside the appliance VM.
8. Download the appliance installer (a ~1.5 GB `.zip`).

> If you lose the key, retrieve it from **Azure Migrate > your project > Discover > Using appliance > Manage existing appliances**.

#### Step 3B: Provision the appliance VM with Terraform

Add the appliance resources to `azure-side/main.tf`: a public IP, NIC, NSG, NSG association, and a Windows Server 2022 VM (`vm-mig-appl-[yourname]`, `Standard_A4_v2`, 80 GB disk).

Add the missing supporting pieces so the configuration is complete:

```hcl
# variables.tf
variable "appliance_admin_password" {
  description = "Admin password for the discovery appliance VM."
  type        = string
  sensitive   = true
}

# outputs.tf
output "appliance_public_ip" {
  description = "Public IP of the discovery appliance VM"
  value       = azurerm_public_ip.appliance.ip_address
}
```

Add `appliance_admin_password` to `terraform.tfvars`, then `terraform apply`.

> **Why `Standard_A4_v2`?** The appliance needs at least 4 vCPUs and 8 GB of RAM to run reliably.

#### Step 3C: Install and register the appliance

1. RDP to the appliance VM (`terraform output appliance_public_ip`, user `migrateadmin`).
2. Inside the VM, download the installer, **extract the zip** (do not run from inside it), and run `AzureMigrateInstaller.ps1` as Administrator.
3. Answer the prompts:

| Prompt | Answer | Meaning |
|--------|--------|---------|
| Execution Policy Change | `Y` | Yes |
| Select scenario | `3` | Physical or other (AWS, GCP, Xen) |
| Select cloud | `1` | Azure Public |
| Select connectivity | `1` | Public endpoint |
| Continue with deployment | `Y` | Begin install |

4. The install takes a few minutes, then the **appliance configuration manager** opens in a browser. Prompts and screens can vary slightly by installer version.
5. Click **Set up prerequisites** (connectivity, time sync, services should all pass).
6. Paste the **project key**, click **Login**, and sign in with your Azure account.

**Expected result:** *Successfully registered*.

#### Step 3D: Add credentials and the discovery source

Add two credential sets:

| Friendly name | Source type | Username | Password |
|---------------|-------------|----------|----------|
| `awsmigratesvc` | Windows Server | `migrate_access_key_id` output | `migrate_secret_access_key` output |
| `ec2winadmin` | Windows Server | `Administrator` | The `admin_password` from `aws-side` |

Friendly names: letters and digits only, no hyphens.

Then add the discovery source:

1. Turn the **HTTPS slider off** so WinRM over HTTP (port 5985) is allowed as a fallback (lab only).
2. **Add discovery source:** the EC2 instance's **public IP** (there is no VPN, so the private IP is unreachable). Map it to `ec2winadmin`.
3. Click **Save**, then **Revalidate**, and wait for **Validation successful**.
4. Click **Start discovery**.

**Expected result:** within 5 to 15 minutes the EC2 instance appears under discovered servers in the project.

### Part 4: Assess the EC2 Instance

1. **Azure Migrate > your project > Assess**, assessment type **Azure VM**.
2. Review **Assessment settings**:
   - Target location: East US
   - Storage type: Automatic
   - Sizing criteria: **Performance-based**
   - Reserved instances: None
3. Create a group `aws-ec2-group` and add `ec2-migrate-source-[yourname]`.
4. **Create assessment** (2 to 5 minutes).
5. Review:
   - **Azure readiness:** should be **Ready for Azure**
   - **Recommended size:** likely `Standard_B2s` for a lightly loaded `t3.medium`
   - **Monthly cost estimate**

> **Why this matters:** "Ready with conditions" or "Not ready" lists specific blockers to fix *before* migration. In real projects this is the most valuable output of the assessment.

> **Skip "Create wave."** Wave planning is for large migrations. It adds nothing for a single server.

### Part 5: Replication Appliance and Replication

#### Step 5A: Deploy the replication appliance VM

Add a second set of resources to `azure-side/main.tf`: public IP, NIC, NSG (RDP 3389 and HTTPS 443), association, and a Windows Server **2022** VM (`vm-mig-repl-[yourname]`, `Standard_A4_v2`, 127 GB disk). Use **2022**; the installer fails on 2019.

Add `replication_admin_password` (sensitive) to `variables.tf` and `terraform.tfvars`, and a `replication_appliance_public_ip` output, then `terraform apply`.

**Expected result:** the plan now shows 10 more resources than Part 2 (five per appliance).

#### Step 5B: Install the replication appliance

1. RDP to the replication VM (`replicationadmin`).
2. In the portal (inside the RDP session), go to **Azure Migrate > Migration and modernization > Discover**. Select **Azure VM**, **Physical or other**, target region **East US**, and click **Create resources**.
3. Download the replication appliance installer, extract it, and run `DRInstaller.ps1` as Administrator.
4. In the configuration manager, register with the Recovery Services vault `rsv-migrate-[yourname]` and your subscription.

**Expected result:** the appliance appears in the **On-premises appliance** dropdown when you click **Replicate**.

#### Step 5C: Enable replication

1. **Migration and modernization > Replicate**.
2. **Are your machines virtualized?** Yes, with another cloud provider (AWS, GCP, etc.)
3. Select the replication appliance, then **Next: Virtual machines** and select the EC2 instance.
4. **Target settings:**
   - Resource group: `rg-migrate-target-[yourname]`
   - Replication storage account: `stmigrate[yourname]`
   - Virtual network: `vnet-migrate-[yourname]`, subnet `snet-migrate`
5. **Compute:** accept or adjust the recommended size, and set **OS type: Windows**.
6. **Disks:** accept defaults. **Tags:** `project = azure-migrate-lab`.
7. Click **Replicate**. If the wizard asks for guest credentials for the source machine, supply the EC2 Administrator account.

#### Step 5D: Monitor

Open **Replicating machines**. Status goes from *Initial replication in progress* to **Protected**. A 30 GB Windows disk typically takes 30 to 45 minutes. **Do not proceed until the status is Protected.**

### Part 6: Test Migration and Cutover

#### Step 6A: Test migration (recommended)

1. Open the replicating machine and click **Test migration**.
2. Choose `vnet-migrate-[yourname]` and start it (5 to 10 minutes).
3. Connect to the test VM and confirm it boots and the OS matches the source. The test VM is created without a public IP, so connect from the discovery appliance VM using its private IP, or attach a temporary public IP.
4. Return to Azure Migrate and click **Clean up test migration**.

#### Step 6B: Cutover

1. Open the replicating machine and click **Migrate**.
2. **Shut down machines before migration:** **No** for this lab. In production, shut down the source first to avoid split-brain.
3. Click **Migrate** (5 to 10 minutes).

#### Step 6C: Verify the migrated VM

1. Open `rg-migrate-target-[yourname]` and confirm the new VM exists.
2. Attach a public IP and the NSG:

```bash
az network public-ip create \
  --resource-group rg-migrate-target-[yourname] \
  --name pip-migrated-vm \
  --sku Standard

NIC=$(az network nic list --resource-group rg-migrate-target-[yourname] --query "[0].name" -o tsv)

az network nic ip-config update \
  --resource-group rg-migrate-target-[yourname] \
  --nic-name "$NIC" \
  --name ipconfig1 \
  --public-ip-address pip-migrated-vm

az network public-ip show \
  --resource-group rg-migrate-target-[yourname] \
  --name pip-migrated-vm \
  --query ipAddress -o tsv
```

3. If RDP is blocked, attach `nsg-migrate-target-[yourname]` to the VM's NIC.
4. RDP in as `Administrator` with the **original EC2 password**.
5. Confirm the **computer name** and OS version match the source.

> The public IP will differ from the AWS one. That is expected when moving between clouds. Update any DNS records.

---

## 8. Validation

| # | Check | Expected result |
|---|-------|-----------------|
| 1 | EC2 instance in AWS console | Running |
| 2 | RDP to EC2 | Windows desktop loads |
| 3 | Azure Migrate project | Exists, discovery appliance registered |
| 4 | Discovered servers | EC2 instance listed |
| 5 | Assessment | **Ready for Azure**, with size and cost estimate |
| 6 | Replication | Status **Protected** |
| 7 | Test migration | Test VM boots, then is cleaned up |
| 8 | Cutover | Migrated VM exists in `rg-migrate-target-[yourname]` |
| 9 | RDP to migrated VM | Succeeds with the original credentials |
| 10 | Identity check | Computer name and OS version match the source |

### Evidence

Add screenshots to `docs/images/` and update the paths. **Redact** access keys, passwords, project keys, and public IPs.

| Step | Screenshot |
|------|-----------|
| `terraform apply` on AWS side | `![AWS apply](docs/images/01-aws-apply.png)` |
| EC2 instance running | `![EC2](docs/images/02-ec2-running.png)` |
| `terraform apply` on Azure side | `![Azure apply](docs/images/03-azure-apply.png)` |
| Appliance registered | `![Appliance](docs/images/04-appliance-registered.png)` |
| Discovered server | `![Discovery](docs/images/05-discovered.png)` |
| Assessment: Ready for Azure | `![Assessment](docs/images/06-assessment.png)` |
| Replication: Protected | `![Replication](docs/images/07-protected.png)` |
| Test migration | `![Test migration](docs/images/08-test-migration.png)` |
| Migrated VM in target RG | `![Migrated VM](docs/images/09-migrated-vm.png)` |

---

## 9. Security Considerations

Migrations briefly create exposed infrastructure and handle powerful credentials. Treat both seriously.

| Topic | What to know |
|-------|--------------|
| **RDP open to the world** | The AWS security group and three Azure NSGs allow RDP from `0.0.0.0/0`. Acceptable for a short-lived lab, not otherwise. Restrict the source to your own public IP, or use Azure Bastion / AWS Systems Manager. |
| **WinRM over HTTP** | Disabling HTTPS on discovery allows unencrypted WinRM on 5985. Lab only. Use HTTPS (5986) and restrict the source to the appliance's IP in real environments. |
| **Secrets in files and state** | `terraform.tfvars` contains passwords, and Terraform state stores the **AWS secret access key in plain text**. Gitignore both, never publish them, and use `TF_VAR_...` environment variables where possible. |
| **Static IAM access key** | Long-lived keys are a standing risk. Scope them tightly, confirm whether your run actually needs the key, deactivate it immediately after discovery, and delete it at teardown. |
| **Password in user data** | The EC2 user data script contains the Administrator password in clear text, and it is retrievable by anything that can read instance metadata. Rotate the password after first login in any real environment. |
| **Unencrypted EBS volume** | The lab sets `encrypted = false`. Encrypt volumes for any real workload. |
| **Public path between clouds** | With no VPN, discovery and replication traverse the internet (over TLS). Production migrations normally use a VPN, ExpressRoute, or Direct Connect. |
| **Least privilege on the Terraform user** | The deploy identity needs IAM permissions to create roles and users. Use broad rights only for the lab, then delete the user. |
| **Appliance VMs hold credentials** | They store AWS keys, Windows credentials, and Azure sign-in context. Deallocate when idle and delete after migration. |
| **Soft delete on the vault** | Keep Recovery Services soft delete enabled. It protects against accidental or malicious deletion. Plan teardown around it. |
| **Split-brain at cutover** | If the source keeps running after cutover, two copies of the workload can write data. In production, shut down the source (or isolate it) at cutover. |
| **Post-migration hardening** | Replace lab NSG rules with least-privilege rules, apply patches, enable Microsoft Defender for Cloud and backups, remove migration agents, and decommission the source after a validation window. |
| **Assess first** | The assessment catches compatibility and sizing problems before data moves. |

---

## 10. Troubleshooting

| Error | Cause | Resolution |
|-------|-------|------------|
| EC2 instance not discovered | Credentials entered incorrectly in the appliance | Re-enter the credentials in the configuration manager |
| Discovery shows 0 machines | Region or address mismatch | Confirm the IP you added is the instance's **public** IP and the instance is running |
| **Validation fails on the discovery source** | WinRM (5985/5986) not reachable or not enabled | Open 5985/5986 in the AWS security group **from the appliance's public IP only**, confirm WinRM is enabled on the instance, and use the Administrator credential |
| Replication stuck at 0% | Cache storage not accessible | Confirm `stmigrate[yourname]` is in the same subscription and region as the project |
| Replication fails to start / Mobility service install fails | Source machine unreachable from the replication appliance, wrong guest credentials, or blocked ports | Confirm guest credentials, and confirm the required ports (such as WinRM/SMB for push install, and 443 and 9443 for replication traffic) are open between the EC2 instance and the replication appliance |
| Assessment "Not ready" | Unsupported OS version | Source must be Windows Server 2012 R2 or later. 2022 should pass |
| RDP to migrated VM fails | NSG not attached | Attach `nsg-migrate-target-[yourname]` to the VM's NIC |
| Cutover VM has a different IP | Normal when changing clouds | Update DNS records |
| Terraform: name cannot begin with `sg-` | AWS reserves that prefix | Rename the security group, for example `migrate-source-sg-[yourname]` |
| Terraform: `collecting instance settings: empty result` | AMI ID not valid for the region | Look up the current AMI with the CLI command in Part 1 and set `windows_ami` |
| Terraform: unsupported resource `azurerm_migrate_project` | Provider has no such resource | Use the `null_resource` placeholder, add the `null` provider, run `terraform init`, and create the project in the portal |
| Terraform: `appliance_admin_password` undeclared, or output `appliance_public_ip` missing | Variable and output not added with the appliance resources | Add both (see Part 3B) |
| **AWS `UnauthorizedOperation` / explicit deny on `ec2:CreateVpc` or `ec2:DescribeImages`** | A **service control policy** from an AWS Organization denies EC2 actions | Check Organizations for an SCP. Use a standalone AWS account, or ask the Organization administrator to lift the deny. Retry `terraform apply` afterward |
| Terraform stops partway (IAM created, VPC fails) | Partial apply | Fix the cause, then re-run `terraform apply`. Terraform continues from state |
| Storage account name already taken | Names are globally unique | Add digits to the name and use the new name everywhere |
| Recovery Services vault error about soft delete or "already exists" | Vault exists outside state, or soft-delete setting mismatch | Import it with `terraform import`, keep `soft_delete_enabled = true`, and re-plan |
| `terraform destroy` fails: resource group not empty | The migration created resources Terraform does not track | Delete the Migrate project and replication items first. If it still fails, remove the group with `az group delete` |
| `terraform destroy` fails on the vault: not empty | Replication items remain | Remove all replication items in the portal, then retry |

---

## 11. Teardown

Destroy in this order to avoid dependency errors.

1. **Stop replication.** Azure Migrate > Replicating machines > select the machine > **Stop replication**. Wait for confirmation.
2. **Delete the migrated VM resources.** These are not tracked by Terraform:

   ```bash
   az group delete --name rg-migrate-target-[yourname] --yes
   ```

3. **Delete the Azure Migrate project** and any remaining replication items in the portal.
4. **Destroy the AWS side:**

   ```bash
   cd ~/aws-to-azure-migrate/aws-side
   terraform destroy
   ```

5. **Destroy the Azure side.** This includes both appliance VMs, because they are Terraform-managed:

   ```bash
   cd ~/aws-to-azure-migrate/azure-side
   terraform destroy
   ```

6. **Fallback:** if destroy fails because the group contains resources Azure Migrate created, delete the staging group directly:

   ```bash
   az group delete --name rg-migrate-source-[yourname] --yes
   ```

7. **Verify:** no EC2 instances, volumes, or IAM users remain in AWS, and neither Azure resource group exists. Confirm in both consoles.

---

## 12. Key Takeaways

- A migration is a process, not a button. Discover, assess, replicate, test, cut over, and clean up are distinct stages, each with a purpose.
- **Assess before you move.** Readiness, sizing, and cost estimates prevent expensive surprises.
- Always **test the migration** before cutover. A test migration is cheap insurance.
- AWS sources need a **replication appliance** and the right network paths and credentials. Plan the ports and access before you start.
- Infrastructure as Code makes both environments repeatable and easy to remove, but some parts (the project, appliance registration, replication) remain manual.
- Keep **secrets out of Git and state**, restrict management ports, and delete long-lived credentials and appliances when the job is done.
- Tear down in order, and verify both clouds are clean.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── aws-side/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
├── azure-side/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
└── docs/
    └── images/
```
