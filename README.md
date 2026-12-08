# Amazon EC2 Web Server Deployment

## Project Overview

This hands-on project was completed as part of my AWS re/Start training at Per Scholas on December 4, 2026. The objective was to deploy a web server on Amazon EC2, configure network access, manage storage, monitor instance health, and troubleshoot connectivity issues.

## Technologies and Services Used

- Amazon EC2
- Amazon EBS
- Amazon VPC
- Amazon Linux 2023
- Security Groups
- Apache HTTP Server
- Bash scripting
- AWS Management Console

## Project Objectives

- Launch and configure an EC2 instance.
- Automate web server installation using user data.
- Configure inbound HTTP traffic.
- Verify web server availability.
- Monitor instance health.
- Modify compute and storage resources.
- Manage the EC2 instance lifecycle.

## Implementation

### 1. Web Server Configuration

I configured an Amazon Linux 2023 EC2 instance and used a Bash user data script to automate the installation and startup of the Apache web server.

```bash
#!/bin/bash
yum -y install httpd
systemctl enable httpd
systemctl start httpd
echo '<html><h1>Hello From Your Web Server!</h1></html>' > /var/www/html/index.html
```

![Web server user data](screenshots/01-web-server-user-data.png)

### 2. EC2 Instance Deployment

I launched a t3.micro EC2 instance and verified its running state and system health using the EC2 console.

![Initial instance status](screenshots/02-initial-instance-status.png)

### 3. Security Group Configuration

I configured an inbound security group rule to allow HTTP traffic using TCP port 80.

The rule permitted public IPv4 access for web server testing within the training environment.

![HTTP inbound rule](screenshots/03-http-security-group-rule.png)

### 4. Web Server Verification

I tested the web server through a browser and successfully displayed the following message:

**Hello From Your Web Server!**

![Successful web server](screenshots/04-web-server-result.png)

### 5. EBS Storage Management

I increased the configured EBS storage capacity from 8 GiB to 10 GiB.

The resulting storage configuration was:

- Volume type: gp3
- Capacity: 10 GiB
- IOPS: 3,000
- Throughput: 125 MiB/s

![EBS storage configuration](screenshots/05-ebs-volume-10gib.png)

### 6. EC2 Instance Resizing

I stopped the instance, changed its instance type from t3.micro to t3.small, restarted it, and verified that all three status checks passed.

![Resized EC2 instance](screenshots/06-resized-instance-status.png)

## Troubleshooting

| Issue | Resolution |
|---|---|
| Initial EC2 instance was terminated | Launched a replacement instance and continued the configuration. |
| Web server was initially inaccessible | Reviewed and corrected the network access configuration, then tested the website again. |
| Instance required additional compute capacity | Stopped the instance, modified its instance type, and restarted it. |
| Instance status checks were initializing | Monitored the instance until all three checks passed. |

## Security Considerations

- Used security groups to control inbound network traffic.
- Removed sensitive infrastructure identifiers from project screenshots.
- Excluded private keys and common credential files using .gitignore.
- Recognized that production web applications should use HTTPS, encrypted storage, and appropriately restricted administrative access.

## Resource Cleanup

The EC2 instance was terminated at the end of the lab.

## Skills Demonstrated

- Cloud infrastructure deployment
- Linux-based web server configuration
- Basic Bash scripting
- Network security configuration
- EBS storage management
- EC2 instance health verification
- Technical troubleshooting
- Resource lifecycle management
- Git and GitHub documentation

## Key Takeaways

This project strengthened my understanding of how compute, storage, networking, and security work together in AWS. It also provided practical experience troubleshooting cloud infrastructure and verifying that deployed resources function as expected.

## Project Information

- Training program: AWS re/Start — Per Scholas
- Completion date: December 4, 2026
- Environment: AWS training sandbox
- Project type: Guided hands-on lab
- Status: Completed

