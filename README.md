# 🚀 AWS VPC Architecture with Public & Private EC2 using NAT Gateway

![AWS](https://img.shields.io/badge/AWS-VPC-orange?style=for-the-badge&logo=amazonaws)
![EC2](https://img.shields.io/badge/Amazon-EC2-FF9900?style=for-the-badge&logo=amazonaws)
![Networking](https://img.shields.io/badge/Networking-VPC-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

## 📌 Project Overview

This project demonstrates how to design and deploy a **secure AWS Virtual Private Cloud (VPC)** architecture consisting of **Public and Private Subnets**. It implements a **Bastion Host (Public EC2)** for secure SSH access and a **NAT Gateway** that enables outbound internet access for instances in the private subnet without exposing them directly to the internet.

The project follows AWS networking best practices and demonstrates the implementation of secure cloud infrastructure.

---

# 🏗️ Architecture

> **Architecture Diagram**

<p align="center">
<img src="architecture/architecture.png" width="900">
</p>

---

# 📐 Architecture Flow

```
Internet
      │
      ▼
Internet Gateway
      │
      ▼
Public Route Table
      │
      ▼
Public Subnet (10.10.1.0/24)
      │
      ▼
Public EC2 (Bastion Host)
      │
 SSH (Private IP)
      ▼
Private EC2 Instance
      │
      ▼
Private Route Table
      │
      ▼
NAT Gateway
      │
      ▼
Internet
```

---

# 🛠 AWS Services Used

| Service | Purpose |
|----------|---------|
| Amazon VPC | Isolated Virtual Network |
| Public Subnet | Hosts Public EC2 Instance |
| Private Subnet | Hosts Private EC2 Instance |
| Internet Gateway | Internet Connectivity |
| NAT Gateway | Outbound Internet for Private Subnet |
| Route Tables | Network Routing |
| Security Groups | Firewall Rules |
| Elastic IP | Static IP for NAT Gateway |
| Amazon EC2 | Compute Instances |

---

# 🌐 Network Configuration

| Resource | Configuration |
|----------|--------------|
| VPC CIDR | 10.10.0.0/16 |
| Public Subnet | 10.10.1.0/24 |
| Private Subnet | 10.10.2.0/24 |
| Public Route | 0.0.0.0/0 → Internet Gateway |
| Private Route | 0.0.0.0/0 → NAT Gateway |

---

# 📁 Project Structure

```
aws-vpc-public-private-ec2-nat-gateway/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── architecture/
│   ├── architecture.drawio
│   └── architecture.png
│
├── screenshots/
│   ├── 01-vpc-created.png
│   ├── 02-private-subnets.png
│   ├── 03-public-subnets.png
│   ├── 04-internet-gateway.png
│   ├── 05-nat-gateway.png
│   ├── 06-public-route-table.png
│   ├── 07-private-route-table.png
│   ├── 08-public-ec2.png
│   ├── 09-private-ec2.png
│   ├── 10-public-ssh.png
│   ├── 11-private-ssh.png
│   ├── 12-yum-update-private.png
│   └── 13-project-complete.png
│
├── docs/
│   ├── project-overview.md
│   ├── implementation-steps.md
│   └── troubleshooting.md
│
└── scripts/
    └── commands.txt
```

---

# 📷 Project Screenshots

## 1️⃣ VPC Created

![](screenshots/01-vpc-created.png)

---

## 2️⃣ Private Subnet

![](screenshots/02-private-subnets.png)

---

## 3️⃣ Public Subnet

![](screenshots/03-public-subnets.png)

---

## 4️⃣ Internet Gateway

![](screenshots/04-internet-gateway.png)

---

## 5️⃣ NAT Gateway

![](screenshots/05-nat-gateway.png)

---

## 6️⃣ Public Route Table

![](screenshots/06-public-route-table.png)

---

## 7️⃣ Private Route Table

![](screenshots/07-private-route-table.png)

---

## 8️⃣ Public EC2

![](screenshots/08-public-ec2.png)

---

## 9️⃣ Private EC2

![](screenshots/09-private-ec2.png)

---

## 🔟 SSH into Public EC2

![](screenshots/10-public-ssh.png)

---

## 1️⃣1️⃣ SSH into Private EC2

![](screenshots/11-private-ssh.png)

---

## 1️⃣2️⃣ Internet Access from Private EC2

![](screenshots/12-yum-update-private.png)

---

## 1️⃣3️⃣ Final Infrastructure

![](screenshots/13-project-complete.png)

---

# 🚀 Deployment Steps

### 1. Create VPC

```
CIDR : 10.10.0.0/16
```

### 2. Create Public Subnet

```
10.10.1.0/24
```

### 3. Create Private Subnet

```
10.10.2.0/24
```

### 4. Create Internet Gateway

Attach the Internet Gateway to the VPC.

### 5. Create NAT Gateway

Deploy the NAT Gateway in the Public Subnet and associate an Elastic IP.

### 6. Configure Route Tables

**Public Route Table**

```
0.0.0.0/0 → Internet Gateway
```

**Private Route Table**

```
0.0.0.0/0 → NAT Gateway
```

### 7. Launch EC2 Instances

- Public EC2 (Public IP Enabled)
- Private EC2 (No Public IP)

### 8. SSH into Public EC2

```bash
ssh -i keypair.pem ec2-user@<public-ip>
```

### 9. SSH into Private EC2

```bash
ssh -i keypair.pem ec2-user@10.10.2.x
```

### 10. Verify Internet Access

```bash
sudo dnf update -y
```

---

# ✅ Validation

- ✔ Created a custom VPC.
- ✔ Configured Public and Private Subnets.
- ✔ Attached an Internet Gateway.
- ✔ Created a NAT Gateway with Elastic IP.
- ✔ Configured Public and Private Route Tables.
- ✔ Launched Public and Private EC2 Instances.
- ✔ Accessed Private EC2 through the Public EC2 using SSH.
- ✔ Verified outbound internet connectivity from the Private EC2 using the NAT Gateway.

---

# 🎯 Key Learnings

- AWS VPC Networking
- CIDR Block Planning
- Public & Private Subnets
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Elastic IP
- Bastion Host Architecture
- Secure SSH Access
- AWS Network Troubleshooting

---

# 📚 Documentation

Detailed documentation is available in the **docs** folder.

- 📄 project-overview.md
- 📄 implementation-steps.md
- 📄 troubleshooting.md

---

# 👨‍💻 Author

**Akash Yadav**

Cloud & DevOps Enthusiast

- AWS
- Linux
- Networking
- Docker
- Terraform
- CI/CD

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub!