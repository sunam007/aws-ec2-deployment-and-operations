# AWS EC2 Deployment & Operations

A hands-on AWS infrastructure and server administration portfolio covering EC2 deployment, VPC networking, secure SSH connectivity, database deployment, Docker Compose, Linux service management, and Nginx.

This repository documents practical implementations of AWS infrastructure and server operations, with a focus on networking, security, deployment, configuration, and troubleshooting.

## Technologies & Tools

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat&logo=amazonec2&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?style=flat&logo=docker&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)

## Project Modules

This repository is organized into independent modules. Each module contains its own implementation notes, configuration details, verification evidence, and relevant references.

| # | Module | Key Topics |
|---|---|---|
| 01 | [Bastion Host Deployment](./01-bastion-host-deployment/) | EC2, Public Subnet, Security Groups, SSH |
| 02 | [Secure SSH Connectivity](./02-secure-ssh-connectivity/) | Bastion-to-Private Instance Access, SSH Authentication |
| 03 | [MySQL Systemd Deployment](./03-mysql-systemd-deployment/) | MySQL Installation, Linux Systemd |
| 04 | [MongoDB Systemd Deployment](./04-mongodb-systemd-deployment/) | MongoDB Installation, Linux Systemd |
| 05 | [Private Subnet Database Deployment](./05-private-subnet-database-deployment/) | Docker, Docker Compose, MySQL, Private Networking |
| 06 | [Nginx Systemd Deployment](./06-nginx-systemd-deployment/) | Nginx, Systemd, HTTP Configuration |

<!-- ## Architecture Overview

The labs explore different aspects of AWS infrastructure and EC2-based server operations.

The following diagram represents the core public/private network architecture explored in this repository.

```text
                       INTERNET
                          |
                   Internet Gateway
                          |
                    +-----------+
                    |  AWS VPC  |
                    +-----------+
                          |
             +------------+------------+
             |                         |
        Public Subnet             Private Subnet
             |                         |
        Bastion Host                Private EC2
             |                         |
             +------ Secure SSH ------+
                                       |
                              Database Services
                              MySQL / MongoDB
```

*Note: This is a conceptual overview. Individual lab architectures and configurations may differ.* -->

## What I Practiced

### AWS Infrastructure & Networking
- EC2 instance provisioning
- VPC and subnet concepts
- Public and private subnet architecture
- Internet Gateway and route tables
- Security Group configuration
- Bastion Host deployment

### Linux Server Administration
- SSH connectivity and authentication
- Systemd service management
- Service startup, restart, and status verification
- Server-side application configuration
- Basic troubleshooting

### Database & Container Deployment
- MySQL installation and configuration
- MongoDB installation and configuration
- Docker-based database deployment
- Docker Compose service management
- Private network-based database access

### Web Server Administration
- Nginx installation
- Nginx configuration
- Systemd-based service management
- HTTP connectivity verification

## Documentation & Evidence

Each module includes relevant documentation and implementation evidence:

- Architecture diagrams
- Step-by-step implementation notes
- Configuration examples
- Terminal and AWS Console screenshots
- Verification commands and results
- Troubleshooting notes
- Original learning resources

## Learning Resources

These implementations are based on hands-on AWS labs from [Poridhi](https://poridhi.io/).

Original lab references are included inside their respective module documentation.

## Security Considerations

- Private instances are accessed through controlled network paths.
- Security Groups are configured according to intended access requirements.
- Private keys and credentials are excluded from version control.
- Example configuration files use placeholder credentials.
- Database services should not be exposed publicly without an explicit security requirement.

## About This Repository

This is an evolving engineering portfolio documenting practical infrastructure and server administration skills.

The objective is to develop a deeper understanding of cloud infrastructure, Linux operations, networking, deployment, and infrastructure security through hands-on implementation.

**Status:** In Progress

---

*Documentation and implementation maintained as part of my Cloud & Platform Engineering learning journey.*