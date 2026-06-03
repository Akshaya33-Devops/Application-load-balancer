# AWS Project 25 - Application Load Balancer (ALB)

## Project Overview

This project demonstrates how to create and configure an AWS Application Load Balancer (ALB) to distribute incoming HTTP traffic across multiple EC2 instances located in different Availability Zones.

## Architecture

VPC
├── Public Subnet 1
│ └── EC2 Instance 1 (Apache Web Server)
│
├── Public Subnet 2
│ └── EC2 Instance 2 (Apache Web Server)
│
├── Internet Gateway
│
├── Route Table
│
├── Security Group
│
├── Target Group
│
└── Application Load Balancer (ALB)

## Services Used

- Amazon VPC
- Public Subnets
- Internet Gateway
- Route Tables
- Security Groups
- Amazon EC2
- Apache Web Server
- Target Groups
- Application Load Balancer (ALB)

## Implementation Steps

### 1. Create VPC

- Created custom VPC
- CIDR: 10.0.0.0/16

### 2. Create Internet Gateway

- Created and attached Internet Gateway to VPC

### 3. Create Public Subnets

- Public Subnet 1: 10.0.1.0/24
- Public Subnet 2: 10.0.2.0/24

### 4. Configure Route Table

- Added route:
  - 0.0.0.0/0 → Internet Gateway

### 5. Create Security Group

Inbound Rules:

- SSH (22)
- HTTP (80)

### 6. Launch EC2 Instances

Created:

- web-server-1
- web-server-2

Installed Apache Web Server on both instances.

### 7. Create Target Group

- Protocol: HTTP
- Port: 80
- Registered both EC2 instances

### 8. Create Application Load Balancer

- Internet-facing ALB
- Associated with two public subnets
- Attached target group

### 9. Test Load Balancing

- Accessed ALB DNS endpoint
- Verified traffic distribution across EC2 instances

## Outcome

Successfully configured an AWS Application Load Balancer to distribute traffic across multiple EC2 instances and improve application availability.

## Key Concepts Learned

- Application Load Balancer
- Target Groups
- Health Checks
- Traffic Distribution
- High Availability
- Multi-AZ Architecture