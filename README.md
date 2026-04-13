# FameTech DevOps Lab – vProfile Infrastructure Deployment

This repository contains a **multi-VM infrastructure project** for the vProfile application, designed during my role as a DevOps Engineer at FameTech NYC.  
The project simulates a **5-tier microservices stack** (Web, App, Cache, MQ, DB) deployed via **Vagrant + VirtualBox** with provisioning scripts for automation.

The goal of this project was to replicate **real-world DevOps challenges** such as multi-tier orchestration, network design, service provisioning, and environment reproducibility.  
It also serves as a **stepping stone for cloud migration** to AWS managed services like **RDS, ElastiCache, Amazon MQ, Elastic Beanstalk, and ALB**.

---

## Key Features

- **Multi-tier orchestration** – Web, App, Cache, MQ, and DB layers provisioned on separate VMs
- **Cross-platform Linux support** – Ubuntu (web), CentOS Stream 9 (backend tiers)
- **Automation-first principles** – Idempotent shell provisioners for service setup
- **DNS simulation** – `vagrant-hostmanager` plugin manages host entries across all VMs
- **Migration readiness** – Stack designed to map directly to AWS managed service equivalents

---

## Technologies & Tools

- **Vagrant + VirtualBox** → VM provisioning & private networking
- **Shell Scripting** → Service automation (MariaDB, RabbitMQ, Memcached, Tomcat, Nginx)
- **Linux CLI** → Ubuntu Jammy (web), CentOS Stream 9 (backend tiers)
- **Firewalld / UFW** → Port and firewall management
- **Hostmanager Plugin** → Local DNS simulation across VMs
- **Git** → Fetching DB seed dumps

---

## Folder Structure

```plaintext
vprofile-infra-deployment/
├── Vagrantfile               # Defines 5 VMs & networks
├── mysql.sh                  # Provisioner for MariaDB
├── memcache.sh               # Provisioner for Memcached
├── rabbitmq.sh               # Provisioner for RabbitMQ
├── tomcat.sh                 # Provisioner for App tier (Java WAR)
├── nginx.sh                  # Provisioner for Nginx reverse proxy
├── screenshots/              # Proof of execution & validation
├── docs/                     # Architecture diagrams, notes
└── README.md                 # Root overview (this file)
```

---

## Usage Guide

### Clone the repo

```bash
git clone https://github.com/sheikhiahmed/vprofile-infra-deployment
cd vprofile-infra-deployment
```

### Install prerequisites

- VirtualBox
- Vagrant (2.3+)
- Hostmanager plugin:

```bash
vagrant plugin install vagrant-hostmanager
```

### Start the project

```bash
vagrant up
```

### Validate services

```bash
# Nginx reverse proxy
curl -I http://192.168.56.11

# Tomcat app tier
curl -I http://192.168.56.12:8080

# MySQL database
mysql -h 192.168.56.15 -u admin -padmin123 -e 'SHOW DATABASES;'

# Memcached cache tier
echo stats | nc 192.168.56.14 11211 | head

# RabbitMQ message broker
nc -vz 192.168.56.16 5672
```

---

## Evidence of Completion

- `vagrant status` showing all 5 VMs running
- `systemctl status` for each service
- Database restoration (`SHOW DATABASES`)
- Memcached stats output
- RabbitMQ user creation and permissions
- Nginx reverse proxy serving Tomcat app

---
## Health Check & Debugging Guide

If any service fails after `vagrant up`, use the following checks:

### Check VM status
vagrant status

### SSH into a VM
vagrant ssh web
vagrant ssh app

### Check services

# Nginx
sudo systemctl status nginx

# Tomcat
sudo systemctl status tomcat

# MariaDB
sudo systemctl status mariadb

# Memcached
sudo systemctl status memcached

# RabbitMQ
sudo systemctl status rabbitmq-server

### Check open ports
sudo ss -tulnp

### Logs

# Nginx logs
sudo journalctl -u nginx

# Tomcat logs
sudo journalctl -u tomcat

### Restart services
sudo systemctl restart nginx

---

## FameTech Simulation Story

This project simulates an internal DevOps initiative at **FameTech NYC** to standardize **staging environments** for the vProfile application.
The work included:

- Provisioning **multi-tier VMs** with consistent networking
- Automating **service installation** via shell scripts
- Validating **end-to-end connectivity** between services
- Preparing the stack for a **lift-and-shift migration** to AWS managed services

It demonstrates skills in **infrastructure design, automation, troubleshooting, and cloud migration readiness**.
All experiences are verifiable via **FameTech NYC references**.

---

## Contact

- **Engineer:** Sheikh Ahmed
- **Role:** DevOps Engineer – Infrastructure & Cloud Migration
- **Location:** NYC
- **Verification:** Project history verifiable via FameTech NYC

---

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
