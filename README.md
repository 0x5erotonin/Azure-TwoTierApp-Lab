# Lab Guide - Building a Secure 2-Tier Web Application

| | |
|---|---|
| **Estimated time** | 60 minutes |
| **Difficulty** | Beginner |
| **Cost** | Two Standard_B1s VMs, two disks, and one Standard public IP bill hourly. Delete the resource group when finished. |

Each step is shown two ways: the **Azure Portal** (click-through) and the **Azure CLI** (repeatable). Each phase ends with a verification check.

---

[![Watch the walkthrough](https://img.shields.io/badge/Watch%20the%20walkthrough-Loom-625DF5?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/8be67ecf1b31452081cf053ea149ca58) <-- Click Here!


---

## 1. Objective

Build a 2-tier IaaS environment: a VNet with a public subnet for a web server and a private subnet for a database server. Use NSGs so the database server is unreachable from the internet and accepts traffic only from the web subnet. Validate the design by connecting to the database server through the web server.

## 2. Architecture

![Lab 02 architecture diagram](images/architecture-diagram.png)

Detailed view with ports and access paths:

```mermaid
flowchart TB
    internet(["Internet"]) -- "HTTP 80, SSH 22 (admin IP)" --> web
    subgraph vnet["vnet-lab02 (10.0.0.0/16)"]
        subgraph s1["snet-web (10.0.1.0/24)"]
            web["vm-web-01<br/>Public IP"]
        end
        subgraph s2["snet-db (10.0.2.0/24)"]
            db["vm-db-01<br/>10.0.2.4<br/>No public IP"]
        end
    end
    web -- "Allow-Web-Subnet" --> db
```

## 3. Prerequisites

- [ ] Active Azure subscription
- [ ] A terminal with an SSH client
- [ ] Azure CLI 2.50+ and `az login` completed (CLI path)
- [ ] `curl` to detect your public IP (CLI path)

## 4. Variables

| Variable | Value | Notes |
|---|---|---|
| `NAME` | `yourname` | Lowercase letters and numbers |
| `RG` | `rg-lab02-${NAME}` | Resource group |
| `LOCATION` | `eastus` | Portal shows East US |
| `VNET` | `vnet-lab02` | Address space `10.0.0.0/16` |
| `SNET_WEB` | `snet-web` | `10.0.1.0/24` |
| `SNET_DB` | `snet-db` | `10.0.2.0/24` |
| `VM_WEB` | `vm-web-01` | Web server |
| `VM_DB` | `vm-db-01` | Database server |
| `KEY` | `key-lab02` | SSH key name |

```bash
export NAME="yourname"
export RG="rg-lab02-${NAME}"
export LOCATION="eastus"
export VNET="vnet-lab02"
export SNET_WEB="snet-web"
export SNET_DB="snet-db"
export VM_WEB="vm-web-01"
export VM_DB="vm-db-01"
export KEY="key-lab02"
export MY_IP="$(curl -s https://api.ipify.org)"
```

---

## 5. Step-by-step

### Phase 1 - Network foundation

A VNet is your private network in Azure. Subnets divide it into segments so each tier can have its own rules.

**Portal**
1. Search **Virtual networks** and select **Create**.
2. **Basics:** Resource group: create new `rg-lab02-<yourname>`. Name: `vnet-lab02`. Region: East US.
3. **IP addresses:** address space `10.0.0.0/16`.
   - Subnet 1: name `snet-web`, range `10.0.1.0/24`
   - Subnet 2: name `snet-db`, range `10.0.2.0/24`
4. **Review + create**, then **Create**.

**CLI**
```bash
az group create --name "$RG" --location "$LOCATION"

az network vnet create \
  --resource-group "$RG" --name "$VNET" \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name "$SNET_WEB" --subnet-prefixes 10.0.1.0/24

az network vnet subnet create \
  --resource-group "$RG" --vnet-name "$VNET" \
  --name "$SNET_DB" --address-prefixes 10.0.2.0/24
```

**Verify**
```bash
az network vnet subnet list -g "$RG" --vnet-name "$VNET" \
  --query "[].{name:name, prefix:addressPrefix}" -o table
```
Expect `snet-web 10.0.1.0/24` and `snet-db 10.0.2.0/24`.

---

### Phase 2 - Network security groups

The portal creates a NIC-level NSG for each VM. This guide uses **subnet-level NSGs** instead, so one rule set protects every current and future VM in the subnet. Create them before the VMs so the rules apply from first boot.

**Portal**
1. Search **Network security groups** and select **Create**. Create `nsg-snet-web` and `nsg-snet-db` in `rg-lab02-<yourname>`, East US.
2. Open `nsg-snet-web`, then **Inbound security rules**, then **Add**:

   | Field | Allow-HTTP | Allow-SSH-Admin |
   |---|---|---|
   | Source | Any | IP Addresses |
   | Source IP addresses | `*` | your public IP, `/32` |
   | Source port ranges | `*` | `*` |
   | Destination | Any | Any |
   | Destination port ranges | `80` | `22` |
   | Protocol | TCP | TCP |
   | Action | Allow | Allow |
   | Priority | 100 | 110 |

3. Open `nsg-snet-db`, then **Inbound security rules**, then **Add**:

   | Field | Allow-Web-Subnet | Deny-All-Other-VNet |
   |---|---|---|
   | Source | IP Addresses | Service Tag |
   | Source IP addresses / tag | `10.0.1.0/24` | `VirtualNetwork` |
   | Source port ranges | `*` | `*` |
   | Destination | Any | Any |
   | Destination port ranges | `*` | `*` |
   | Protocol | Any | Any |
   | Action | Allow | Deny |
   | Priority | 100 | 4000 |

4. Open each NSG, select **Subnets**, then **Associate**: `nsg-snet-web` to `snet-web`, `nsg-snet-db` to `snet-db`.

**CLI**
```bash
# Web tier
az network nsg create -g "$RG" -n nsg-snet-web -l "$LOCATION"

az network nsg rule create -g "$RG" --nsg-name nsg-snet-web -n Allow-HTTP \
  --priority 100 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes '*' --source-port-ranges '*' \
  --destination-address-prefixes '*' --destination-port-ranges 80

az network nsg rule create -g "$RG" --nsg-name nsg-snet-web -n Allow-SSH-Admin \
  --priority 110 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes "${MY_IP}/32" --source-port-ranges '*' \
  --destination-address-prefixes '*' --destination-port-ranges 22

# Database tier
az network nsg create -g "$RG" -n nsg-snet-db -l "$LOCATION"

az network nsg rule create -g "$RG" --nsg-name nsg-snet-db -n Allow-Web-Subnet \
  --priority 100 --direction Inbound --access Allow --protocol '*' \
  --source-address-prefixes 10.0.1.0/24 --source-port-ranges '*' \
  --destination-address-prefixes '*' --destination-port-ranges '*'

az network nsg rule create -g "$RG" --nsg-name nsg-snet-db -n Deny-All-Other-VNet \
  --priority 4000 --direction Inbound --access Deny --protocol '*' \
  --source-address-prefixes VirtualNetwork --source-port-ranges '*' \
  --destination-address-prefixes '*' --destination-port-ranges '*'

# Associate with subnets
az network vnet subnet update -g "$RG" --vnet-name "$VNET" -n "$SNET_WEB" \
  --network-security-group nsg-snet-web
az network vnet subnet update -g "$RG" --vnet-name "$VNET" -n "$SNET_DB" \
  --network-security-group nsg-snet-db
```

> **Why the deny rule?** Azure adds a default rule, `AllowVnetInBound` (priority 65000), that allows traffic between all subnets in a VNet. Without `Deny-All-Other-VNet` at priority 4000, `Allow-Web-Subnet` would not actually restrict anything. Rules are evaluated lowest priority number first, and the first match wins.

**Verify**
```bash
az network nsg rule list -g "$RG" --nsg-name nsg-snet-db \
  --query "[].{name:name, priority:priority, access:access, source:sourceAddressPrefix}" -o table
```

---

### Phase 3 - SSH key

**Portal:** the VM creation wizard offers to generate a key pair. Set **Key pair name** to `key-lab02` and download the `.pem` file when prompted. Store it in `~/.ssh` and restrict it:

```bash
mv ~/Downloads/key-lab02.pem ~/.ssh/
chmod 600 ~/.ssh/key-lab02.pem
```

**CLI**
```bash
ssh-keygen -t ed25519 -f ~/.ssh/key-lab02 -N "" -C "lab02"
```

> The `-N ""` creates a key with no passphrase for lab convenience. Use a passphrase for anything beyond a lab.

The rest of this guide uses `~/.ssh/key-lab02` as the private key path. If you downloaded a `.pem`, substitute `~/.ssh/key-lab02.pem`.

---

### Phase 4 - Deploy the web server (front end)

**Portal**
1. Search **Virtual machines**, then **Create**, then **Azure virtual machine**.
2. **Basics:**
   - Resource group: `rg-lab02-<yourname>`
   - Name: `vm-web-01`
   - Region: East US
   - Image: Ubuntu Server 22.04 LTS
   - Size: Standard_B1s
   - Authentication: SSH public key, username `azureuser`, key pair name `key-lab02`
   - Public inbound ports: **None** (the subnet NSG already controls access)
3. **Networking:**
   - Virtual network: `vnet-lab02`
   - Subnet: `snet-web`
   - Public IP: create new, SKU Standard
   - NIC network security group: **None** (the subnet NSG is used)
4. **Review + create**, then **Create**.

**CLI**
```bash
az vm create \
  --resource-group "$RG" --name "$VM_WEB" --location "$LOCATION" \
  --image Canonical:0001-com-ubuntu-server-jammy:22_04-lts-gen2:latest \
  --size Standard_B1s \
  --admin-username azureuser \
  --ssh-key-values ~/.ssh/key-lab02.pub \
  --authentication-type ssh \
  --vnet-name "$VNET" --subnet "$SNET_WEB" \
  --public-ip-sku Standard \
  --nsg ""
```

**Verify**
```bash
az vm show -d -g "$RG" -n "$VM_WEB" \
  --query "{state:powerState, publicIp:publicIps, privateIp:privateIps}" -o table
```
Expect `VM running`, a public IP, and a private IP in `10.0.1.0/24`.

---

### Phase 5 - Deploy the database server (back end)

This is the critical step. The database VM goes in `snet-db` and gets **no public IP**.

**Portal**
1. Create another virtual machine with the same settings as Phase 4, except:
   - Name: `vm-db-01`
   - Key pair: use existing key `key-lab02`
   - Public inbound ports: **None**
2. **Networking:**
   - Virtual network: `vnet-lab02`
   - Subnet: `snet-db`
   - Public IP: **None**
   - NIC network security group: **None**
3. **Review + create**, then **Create**.

**CLI**
```bash
az vm create \
  --resource-group "$RG" --name "$VM_DB" --location "$LOCATION" \
  --image Canonical:0001-com-ubuntu-server-jammy:22_04-lts-gen2:latest \
  --size Standard_B1s \
  --admin-username azureuser \
  --ssh-key-values ~/.ssh/key-lab02.pub \
  --authentication-type ssh \
  --vnet-name "$VNET" --subnet "$SNET_DB" \
  --public-ip-address "" \
  --nsg ""
```

**Verify**
```bash
az vm show -d -g "$RG" -n "$VM_DB" \
  --query "{state:powerState, publicIp:publicIps, privateIp:privateIps}" -o table
```
Expect a private IP of `10.0.2.4` and an **empty** public IP.

---

### Phase 6 - Validate connectivity (the jump)

`vm-db-01` has no public IP, so you cannot reach it directly from your computer. Connect through `vm-web-01`.

```bash
WEB_IP=$(az vm show -d -g "$RG" -n "$VM_WEB" --query publicIps -o tsv)
DB_IP=$(az vm show -d -g "$RG" -n "$VM_DB" --query privateIps -o tsv)
```

**1. SSH to the web server**
```bash
ssh -i ~/.ssh/key-lab02 azureuser@"$WEB_IP"
```

**2. Ping the database server from the web server**
```bash
ping -c 3 10.0.2.4
```
Replies prove the two subnets can communicate. Stop a continuous ping with `Ctrl + C`.

**3. SSH to the database server in one command with a jump host**
```bash
ssh -i ~/.ssh/key-lab02 -J azureuser@"$WEB_IP" azureuser@"$DB_IP"
```

> `-J` (ProxyJump) opens the connection to `vm-db-01` through `vm-web-01` while the private key stays on your workstation. Do not copy the private key to the web server. If the web server is compromised, a stored key gives the attacker access to the database tier.

**4. Confirm the database server is not reachable from your computer**
```bash
ssh -i ~/.ssh/key-lab02 -o ConnectTimeout=5 azureuser@10.0.2.4
```
Expect a timeout.

**5. Optional: test a specific port**

On `vm-db-01`: `nc -l 5432` (leave running). From `vm-web-01`: `nc -zv 10.0.2.4 5432`. Expect `succeeded`.

---

### Phase 7 - Verify the firewall rules

**Effective rules on the DB network interface**
```bash
NIC_ID=$(az vm show -g "$RG" -n "$VM_DB" --query "networkProfile.networkInterfaces[0].id" -o tsv)
NIC_NAME=$(basename "$NIC_ID")

az network nic list-effective-nsg -g "$RG" -n "$NIC_NAME" -o json \
  | grep -E '"name"|"priority"|"access"|"sourceAddressPrefix"'
```

Confirm `Allow-Web-Subnet` (100, Allow) appears above `Deny-All-Other-VNet` (4000, Deny).

**Portal:** open `vm-db-01`, then **Networking**, then **Network settings**, and check **Effective security rules**.

**Test the deny rule (optional)**

Temporarily change `Allow-Web-Subnet` on `nsg-snet-db` to **Deny** and repeat the ping from `vm-web-01`. It should fail. Change the rule back to **Allow** afterward.

```bash
az network nsg rule update -g "$RG" --nsg-name nsg-snet-db -n Allow-Web-Subnet --access Deny
# test from vm-web-01: ping -c 3 10.0.2.4   (expect 100% packet loss)
az network nsg rule update -g "$RG" --nsg-name nsg-snet-db -n Allow-Web-Subnet --access Allow
```

---

## 6. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Ping from web to DB fails | DB deployed into the wrong subnet, VMs in different VNets, or ICMP not allowed | Confirm both are in `vnet-lab02` and the DB is in `snet-db`. Confirm `Allow-Web-Subnet` uses protocol `*` (Any), not TCP only. |
| Cannot SSH to `vm-db-01` from home | By design: no public IP | Use `ssh -J` through `vm-web-01` |
| `Permission denied (publickey)` | Wrong key, wrong username, or loose key permissions | Use `azureuser`, point `-i` at the right key, and run `chmod 600` on it |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | Key file permissions too open | Linux and macOS: `chmod 600 ~/.ssh/key-lab02`. Windows: see [Windows: SSH key permissions are too open](#windows-ssh-key-permissions-are-too-open). |
| SSH to `vm-web-01` times out | Your public IP changed, so `Allow-SSH-Admin` no longer matches | Update the rule source to your current `/32` |
| SSH to `vm-db-01` through the jump fails but web SSH works | `Allow-Web-Subnet` missing, or the DB OS firewall blocks it | Check the effective rules and the rule priority |
| `SkuNotAvailable` for Standard_B1s | Size not available in the region or zone | Try another region or size, such as Standard_B1ms |
| `The public IP is Basic SKU` error | Basic SKU public IPs are retired | Use `--public-ip-sku Standard` |

### Windows: SSH key permissions are too open

**Symptom**

A downloaded `.pem` key is rejected by the Windows SSH client:

```
WARNING: UNPROTECTED PRIVATE KEY FILE!
Permissions for 'key-lab02.pem' are too open.
It is required that your private key files are NOT accessible by others.
This private key will be ignored.
Load key "key-lab02.pem": bad permissions
azureuser@<public-ip>: Permission denied (publickey).
```

**Cause**

SSH requires that only the key's owner can access a private key. A file downloaded to a Windows folder inherits permissions from its parent folder, so other accounts on the machine (local administrators, other users, and groups such as Users or Authenticated Users) also have access. SSH treats this as an exposed key and refuses to use it.

**Fix (File Explorer)**

1. In File Explorer, right-click the key file and select **Properties**.
2. Open the **Security** tab and select **Advanced**.
3. Select **Disable inheritance**, then choose **Remove all inherited permissions from this object**.
4. Confirm that the permission list is now empty. Remove any entries that remain.
5. Select **Add**, then **Select a principal**.
6. Enter your Windows user name, select **Check Names**, and select **OK**.
7. Set **Type** to **Allow** and **Permissions** to **Full control**, then select **OK**.
8. Select **Apply**, then **OK** on each open window.

**Fix (PowerShell)**

Run these commands in the folder that contains the key:

```powershell
# Remove inherited permissions
icacls .\key-lab02.pem /inheritance:r

# Grant only the current user access
icacls .\key-lab02.pem /grant:r "$($env:USERNAME):(F)"
```

**Verify**

```powershell
icacls .\key-lab02.pem
```

The output should list only your user account. Then retry the connection:

```powershell
ssh -i .\key-lab02.pem azureuser@<public-ip-of-web>
```

**Prevention**

Move the key from the Downloads folder to your user profile's `.ssh` folder (`C:\Users\<you>\.ssh`) and fix the permissions there. Treat the key as a credential: do not store it in shared folders, synced folders, or repositories. This repository's `.gitignore` excludes `*.pem` and `key-lab02*`.

---

## 7. Clean up

**Portal:** **Resource groups**, then `rg-lab02-<yourname>`, then **Delete resource group**, then type the name to confirm.

**CLI**
```bash
az group delete --name "$RG" --yes --no-wait
```

**Verify:** `az group exists -n "$RG"` returns `false` after a few minutes.

Remove the local key if you no longer need it:
```bash
rm -f ~/.ssh/key-lab02 ~/.ssh/key-lab02.pub
```
