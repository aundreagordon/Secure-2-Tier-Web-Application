#  [🎥 Watch Me Complete This Lab Here!](https://www.loom.com/share/cbaa57787d1d4afb8449aea0137ee83c)

# Build a 2-Tier Web Application 

This lab provisions a 2-Tier Architecture on Azure: a publicly accessible web server and a privately isolated database server, connected through a Virtual Network. Network Security Groups act as a firewall between your web and database servers. The database server is completely unreachable from the internet and accessible only from the web subnet.

The database server is isolated in a private subnet with no public IP because databases should never be directly reachable from the internet — removing the public IP eliminates that attack surface entirely. The web server sits in the public subnet because it needs to serve traffic to end users. Network Security Groups enforce least privilege at the network layer — even inside the VNet, the database only accepts traffic from the web subnet, not from any other resource. This defense in depth approach means an attacker who compromises one layer cannot automatically reach the next.


---

## Architecture

<img width="1081" height="922" alt="Architecture Diagram" src="https://github.com/user-attachments/assets/e5fa5551-57b9-4368-bb48-6b2c5ce6fd31" />

---

## AWS Equivalent

The AWS equivalent of this architecture is an EC2 instance in a public subnet acting as a web server, with a database server in a private subnet — both inside a VPC. Azure Network Security Groups map directly to AWS Security Groups. Azure Virtual Network maps to AWS VPC. The subnet design and least privilege network access principles are identical across both platforms.

## Prerequisites

- [ ] Active Azure Subscription
- [ ] Terminal with SSH client installed (`ssh` ships natively on macOS/Linux; use WSL or PowerShell on Windows)
- [ ] `.pem` key pair downloaded and stored securely

## Naming Convention

- [ ] Resource Group `rg-lab02`
- [ ] Virtual Network `vnet-lab02`
- [ ] Address Space `10.0.0.0/16`
- [ ] Public Subnet `snet-web` `10.0.1.0/24`
- [ ] Private Subnet `snet-db` `10.0.2.0/24`
- [ ] Web VM `vm-web-01`
- [ ] Database VM `vm-db-01`
- [ ] Region `East US`
- [ ] VM Image `Ubuntu Server 20.04 LTS`
- [ ] VM Size `Standard_B1s`

---

## Phase 1: Build the Network Foundation

1. In the Azure Portal, search **Virtual Networks** → click **Create**
2. Fill in the **Basics** tab:
   - **Resource Group:** Create New → `rg-lab02`
   - **Name:** `vnet-lab02`
   - **Region:** `East US`
3. Go to the **IP Addresses** tab:
   - **Address space:** `10.0.0.0/16`
   - Delete the default subnet, then add the two below:
     - Public Subnet `snet-web` `10.0.1.0/24`
     - Private Subnet `snet-db` `10.0.2.0/24`

<img width="561" height="921" alt="RG, VNet, Public   Private SNet 2" src="https://github.com/user-attachments/assets/86c34b85-b12c-40cc-940a-9201454e917a" />

4. Click **Review + create** → **Create**.

---

## Phase 2: Deploy the Web Server (Front End)

1. Search **Virtual Machines** → click **Create** → **Azure virtual machine**
2. **Basics** tab:
   - **Resource Group:** `rg-lab02`
   - **Name:** `vm-web-01`
   - **Region:** `East US`
   - **Image:** `Ubuntu Server 20.04 LTS`
   - **Size:** `Standard_B1s`
   - **Authentication:** SSH public key
   - **Key pair name:** `key-lab02`
   - **Public inbound ports:** Allow selected → check **HTTP (80)** and **SSH (22)**
3. **Networking** tab:
   - **Virtual network:** `vnet-lab02`
   - **Subnet:** Confirm `snet-web` is selected
   - **Public IP:** Create New (Standard SKU)
  
<img width="559" height="673" alt="Front End VM " src="https://github.com/user-attachments/assets/ec306334-1267-4263-b01b-ef4162d9b987" />

<img width="502" height="237" alt="Front End Networking for VM" src="https://github.com/user-attachments/assets/38f0aab8-59cd-4f3d-aacc-3b3dd24bd644" />

<img width="392" height="256" alt="Download Private Key" src="https://github.com/user-attachments/assets/01b741ab-64d4-458b-b826-9cd1c6131f27" />

4. Click **Review + create** → **Create**.
5. **Download the `.pem` private key when prompted.** Azure will not let you retrieve it again — store it in a safe location now.

---

### Phase 3: Deploy the Database Server (Back End)

1. Create a second Virtual Machine (**Virtual Machines** → **Create**).
2. **Basics** tab:
   - **Resource Group:** `rg-lab02`
   - **Name:** `vm-db-01`
   - **Region:** `East US`
   - **Image:** `Ubuntu Server 20.04 LTS`
   - **Size:** `Standard_B1s`
   - **Key pair name:** Use existing → `key-lab02`
   - **Public inbound ports:** Allow selected → **SSH (22)**
3. **Networking tab — critical step:**
   - **Virtual network:** `vnet-lab02`
   - **Subnet:** Change to **`snet-db`**
   - **Public IP:** Set to **None**

<img width="567" height="698" alt="Backend VM " src="https://github.com/user-attachments/assets/a8383296-6e79-4344-9ebf-b3239e79a9ad" />

<img width="488" height="216" alt="Backend Networking for VM" src="https://github.com/user-attachments/assets/4a89090e-0c65-4739-a312-c94a5ab20c6b" />

4. Click **Review + create** → **Create**.

---

## Phase 4: Validate Connectivity (The SSH Jump)

`vm-db-01` has no public IP, so you cannot connect to it directly from your local machine. You must first SSH into `vm-web-01`, then ping or connect to `vm-db-01` from inside the VNet.

1. **Get the private IP of the database server**
   - Navigate to `vm-db-01` → **Overview** panel. Copy the **Private IP address** — it should be `10.0.2.4`.

2. **SSH into the web server**
   - Set correct permissions on the key file (required on macOS/Linux)
     - chmod 400 key-lab02.pem
       
   **Connect to the web server using its public IP**
    - ssh -i key-lab02.pem azureuser@public-ip-of-vm-web-01

3. **Ping the database server from inside the VNet**
   - Run this from inside the vm-web-01 SSH session
    - ping 10.0.2.4
     
Expected output:

<img width="502" height="418" alt="Web Server Connected to DB Server" src="https://github.com/user-attachments/assets/4c5bd3be-cc64-4cca-a482-5268371d7652" />

Press `Ctrl + C` to stop. Successful ping replies confirm the two VMs can communicate inside the VNet.

---

## Phase 5: Configure the NSG (Harden the Database Tier)

Currently, `vm-db-01` accepts traffic from any source inside the VNet. The rule below locks that down to the web subnet only — applying the principle of **least privilege** at the network layer.

1. Navigate to `vm-db-01` → **Networking** tab.
2. Click the Network Security Group link (named something like `vm-db-01-nsg`).
3. Select **Inbound security rules** → click **+ Add**.
4. Fill in the rule:

<img width="1257" height="886" alt="How To Configure Inbound NSG " src="https://github.com/user-attachments/assets/caeb535c-4c08-4cf1-b8fc-47b708dff5e1" />

5. Click **Add**.

---

## Validation Checklist

- [ ] `vnet-lab02` exists with address space `10.0.0.0/16`
- [ ] `snet-web` (`10.0.1.0/24`) and `snet-db` (`10.0.2.0/24`) appear under the VNet's subnet list
- [ ] `vm-web-01` has a public IP assigned and is placed in `snet-web`
- [ ] `vm-db-01` shows **no public IP** and is placed in `snet-db`
- [ ] `ssh -i key-lab02.pem azureuser@<public-ip>` connects successfully to `vm-web-01`
- [ ] `ping 10.0.2.4` from inside `vm-web-01` returns ICMP replies
- [ ] NSG rule `Allow-Web-Subnet` appears in `vm-db-01-nsg` inbound rules

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Ping fails | VM placed in wrong subnet | Go to `vm-db-01` → **Networking**. If subnet shows `snet-web`, you must redeploy the VM into `snet-db` — subnets cannot be changed post-deployment. |
| Ping fails | NSG blocking ICMP | Check both VMs' NSGs for deny rules targeting ICMP traffic between `10.0.1.0/24` and `10.0.2.0/24`. |
| Can't SSH directly into `vm-db-01` | Expected — no public IP | SSH into `vm-web-01` first, then connect to `10.0.2.4` from within that session. |
| `Permission denied (publickey)` on SSH | Key file permissions too open | Run `chmod 400 key-lab02.pem` before connecting. |
| VM creation fails | Subscription quota or region capacity | Switch to `Standard_B1ls` for a smaller footprint, or try a different region. |
| NSG rule not taking effect | Rule priority conflict | Ensure no existing rule with a lower priority number (higher precedence) is overriding your `Allow-Web-Subnet` rule. |

---

## Clean Up

> ⚠️ Delete all resources after completing the lab to avoid unexpected charges.

1. In the Azure Portal, navigate to **Resource Groups**.
2. Select `rg-lab02`
3. Click **Delete resource group** → type the resource group name to confirm.
4. Click **Delete**.

Deleting the resource group will permanently remove all resources within it, including the VNet, subnets, and both VMs.
