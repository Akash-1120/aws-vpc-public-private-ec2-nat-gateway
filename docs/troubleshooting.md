# Troubleshooting Guide

## Issue 1

### NAT Gateway Failed

### Cause

Internet Gateway was not attached to the VPC before creating the NAT Gateway.

### Solution

- Attach Internet Gateway
- Delete failed NAT Gateway
- Create NAT Gateway again

---

## Issue 2

### SSH Connection Timed Out

### Cause

Public Route Table pointed to the NAT Gateway.

### Solution

Public Route Table should be

Destination

0.0.0.0/0

Target

Internet Gateway

---

## Issue 3

### Unable to SSH into Private EC2

### Cause

Incorrect Security Group rule.

### Solution

Allow SSH from

- Public EC2 Security Group

or

- VPC CIDR

---

## Issue 4

### Permission Denied (publickey)

### Cause

Incorrect key pair or permissions.

### Solution

```bash
chmod 400 keypair.pem
```

Verify the correct key pair is used.

---

## Issue 5

### Private EC2 Has No Internet

### Cause

Private Route Table not pointing to NAT Gateway.

### Solution

Destination

0.0.0.0/0

Target

NAT Gateway

---

## Issue 6

### NAT Gateway Could Not Be Deleted

### Cause

AWS Console delay.

### Solution

Delete using AWS CLI

```bash
aws ec2 delete-nat-gateway --nat-gateway-id <nat-gateway-id>
```

---

## Issue 7

### Public EC2 Has No Internet

### Cause

Internet Gateway not attached.

### Solution

Attach Internet Gateway and verify the Public Route Table.
