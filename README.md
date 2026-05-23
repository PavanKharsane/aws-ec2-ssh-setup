# AWS EC2 SSH Setup

## Project Overview
This project demonstrates how to setup a remote Linux server on AWS EC2 and configure secure SSH access using multiple SSH key pairs.

The server was configured to allow SSH authentication using two different SSH keys.

---

# Technologies Used

- AWS EC2
- Ubuntu Linux
- SSH
- PowerShell
- Git & GitHub

---

# Requirements

- Setup a remote Linux server
- Configure SSH access
- Create two SSH key pairs
- Allow login using both SSH keys

---

# AWS EC2 Configuration

| Configuration | Details |
|---|---|
| Cloud Provider | AWS |
| Instance Type | t2.micro |
| Operating System | Ubuntu 22.04 LTS |
| SSH Port | 22 |

---

# Steps Performed

## 1. Connected to EC2 Instance

```bash
ssh -i mykey.pem ubuntu@instance_ip
