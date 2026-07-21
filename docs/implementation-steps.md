# Implementation Steps

## Step 1 - Create VPC

- Name: VPC-21JULY
- CIDR: 10.10.0.0/16

---

## Step 2 - Create Public Subnet

Name:
PUBLIC-SUBNET

CIDR:

10.10.1.0/24

Availability Zone:

us-east-2a

---

## Step 3 - Create Private Subnet

Name:

PRIVATE-SUBNET

CIDR:

10.10.2.0/24

Availability Zone:

us-east-2b

---

## Step 4 - Create Internet Gateway

- Create Internet Gateway
- Attach it to the VPC

---

## Step 5 - Allocate Elastic IP

Allocate an Elastic IP for the NAT Gateway.

---

## Step 6 - Create NAT Gateway

- Deploy inside Public Subnet
- Associate Elastic IP

---

## Step 7 - Create Route Tables

### Public Route Table

Destination

0.0.0.0/0

Target

Internet Gateway

Associate with

PUBLIC-SUBNET

---

### Private Route Table

Destination

0.0.0.0/0

Target

NAT Gateway

Associate with

PRIVATE-SUBNET

---

## Step 8 - Launch Public EC2

Configuration

- Amazon Linux
- Public Subnet
- Auto Assign Public IP
- Security Group
    - SSH
    - HTTP

---

## Step 9 - Launch Private EC2

Configuration

- Amazon Linux
- Private Subnet
- No Public IP

---

## Step 10 - SSH to Public EC2

```bash
ssh -i keypair.pem ec2-user@<Public-IP>
```

---

## Step 11 - Copy PEM File

```bash
scp -i keypair.pem keypair.pem ec2-user@<Public-IP>:~
```

---

## Step 12 - SSH to Private EC2

```bash
chmod 400 keypair.pem

ssh -i keypair.pem ec2-user@10.10.2.x
```

---

## Step 13 - Verify Internet Access

```bash
sudo dnf update -y
```

or

```bash
ping google.com
```

Successful updates confirm that the NAT Gateway is working correctly.
