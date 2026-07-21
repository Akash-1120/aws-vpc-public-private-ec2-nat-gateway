# AWS VPC with Public and Private EC2 using NAT Gateway

## Project Overview

This project demonstrates how to build a secure AWS Virtual Private Cloud (VPC) architecture using public and private subnets.

The infrastructure includes:

- Custom VPC
- Public and Private Subnets
- Internet Gateway
- NAT Gateway
- Public Route Table
- Private Route Table
- Public EC2 Instance (Bastion Host)
- Private EC2 Instance
- Security Groups

The public EC2 instance is accessible from the internet through the Internet Gateway. The private EC2 instance has no public IP address and can only be accessed through the public EC2 instance using SSH.

The private instance accesses the internet through the NAT Gateway for software installation and updates while remaining inaccessible from the public internet.

---

## Objectives

- Understand AWS VPC networking
- Create isolated public and private subnets
- Configure Internet Gateway and NAT Gateway
- Configure Route Tables
- Secure instances using Security Groups
- Access private EC2 securely through a bastion host
- Verify outbound internet access from private subnet

---

## AWS Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Route Tables
- Security Groups
- Elastic IP

---

## Architecture

See the architecture diagram inside the **architecture** folder.
