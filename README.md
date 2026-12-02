# AWS EC2 to RDS MySQL Integration

## Project Overview
This is a hands-on AWS Cloud Computing project demonstrating secure connectivity between an **Amazon EC2** instance and an **Amazon RDS (MySQL)** database.

## Architecture & Services Used
* **Compute:** Amazon EC2 (Linux)
* **Database:** Amazon RDS (MySQL Engine)
* **Security & Access:** AWS IAM Roles & Security Groups
* **Tools:** SSH, MySQL Client, Linux CLI

## Implementation Steps
1. **Launched EC2 Instance:** Configured a Linux-based virtual server on AWS.
2. **Provisioned RDS Database:** Created a managed MySQL database instance on Amazon RDS.
3. **Configured IAM & Security:** Created an IAM Role, attached it to the EC2 instance, and configured Security Groups to allow secure traffic on port `3306`.
4. **Established Connection:** Connected to the EC2 instance via SSH and installed the MySQL client.
5. **Database Operations:** Connected to the RDS endpoint from EC2, created database tables, and executed SQL queries.

## Key Skills Practiced
* AWS Compute & Managed Databases
* Cloud Networking & Security Groups
* Identity and Access Management (IAM)
* Linux Command Line & SSH
* MySQL Database Management

## Author
**Dhiraj Kumar**  
*Aspiring Cloud Engineer*
