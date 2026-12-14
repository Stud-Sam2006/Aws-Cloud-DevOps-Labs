# AWS High Availability and Load Balancing Project

## Project Overview

In this hands-on AWS project, I built a highly available web application architecture using **Amazon VPC, NAT Gateway, Auto Scaling Group, EC2, Bastion Host, Application Load Balancer (ALB), and Target Groups**.

I launched two private EC2 instances across different Availability Zones and configured an Application Load Balancer to distribute incoming HTTP traffic between them.

I also used a Bastion Host and MobaXterm SSH Gateway to securely connect to the private instances without connecting to them directly from my local machine.

The final result demonstrated traffic distribution between two private EC2 instances through an Application Load Balancer.

## Architecture

**Traffic Flow:**

```text
                    Internet
                       |
                       v
             Application Load Balancer
                       |
                       v
                  Target Group
                   HTTP : 8000
                    /       \
                   /         \
                  v           v
          Private EC2 1   Private EC2 2
          ap-south-1a     ap-south-1b
          Server A        Server B
```

**Management Connection:**

```text
       Local Machine
             |
             | SSH using MobaXterm
             v
         Bastion Host
          (Public EC2)
             |
             | SSH Gateway / Jump Host
             |
          -------------
          |           |
          v           v
      Private EC2  Private EC2
        Server A      Server B
```

## AWS Services and Tools Used

- **Amazon VPC** – Created a custom virtual network.
- **NAT Gateway** – Created a NAT Gateway for the private network architecture.
- **Amazon EC2** – Used EC2 instances to host the web application.
- **Auto Scaling Group** – Launched two private EC2 instances.
- **Availability Zones** – Deployed instances across `ap-south-1a` and `ap-south-1b`.
- **Bastion Host** – Used a public EC2 instance as an SSH entry point to private instances.
- **Application Load Balancer** – Distributed incoming HTTP traffic.
- **Target Group** – Registered the private EC2 instances using HTTP port 8000.
- **Security Groups** – Configured inbound access for the required traffic.
- **MobaXterm** – Connected to EC2 instances using SSH and SSH Gateway.
- **Python HTTP Server** – Hosted the web pages on port 8000.

## Practical Implementation

### 1. Created a Custom VPC

Created a custom VPC to build the project's network infrastructure.

### 2. Created a NAT Gateway

Created a NAT Gateway as part of the private network architecture.

### 3. Created an Auto Scaling Group

Created an Auto Scaling Group to launch two private EC2 instances.

The instances were deployed across two different Availability Zones:

- Instance 1 – `ap-south-1a`
- Instance 2 – `ap-south-1b`

This helped demonstrate multi-AZ deployment and availability.

### 4. Launched a Bastion Host

Launched a public EC2 instance to act as a Bastion Host.

Since the application instances were private, I used the Bastion Host as an intermediate SSH entry point.

### 5. Connected Using MobaXterm SSH Gateway

First, I connected to the Bastion Host using its public IP address and the Ubuntu username.

Then, I configured MobaXterm's SSH Gateway (Jump Host) feature to connect from the Bastion Host to both private EC2 instances.

This allowed me to manage the private instances without directly exposing their SSH access to my local machine.

### 6. Created the Web Pages

Connected to both private EC2 instances and created an `index.html` file using Vim.

```bash
vim index.html
```

Added different web page content to identify which private server was responding:

- Private Instance A – Server A
- Private Instance B – Server B

### 7. Started Python HTTP Servers

Started a Python HTTP server on port 8000 on both private EC2 instances.

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

The server listened on port 8000 on all available network interfaces.

### 8. Created a Target Group

Created an EC2 Target Group with the following configuration:

- Target type: Instances
- Protocol: HTTP
- Port: 8000
- Registered targets: Two private EC2 instances

The Target Group was configured to route application traffic to the Python HTTP servers.

### 9. Configured Security Groups

Configured the required Security Group inbound rules for the lab, including access to the application on TCP port 8000.

**Security note:** The lab included broad inbound rules for testing. In a production environment, SSH should be restricted to trusted IP addresses, and application traffic to the private instances should be allowed from the ALB's Security Group rather than from the entire internet.

### 10. Created an Application Load Balancer

Created an internet-facing Application Load Balancer.

Configured its listener to receive HTTP traffic and forward requests to the Target Group.

The Target Group used HTTP port 8000 to communicate with the private EC2 instances.

### 11. Tested Load Balancing

Copied the Application Load Balancer DNS name and opened it in a web browser.

On repeated requests, the response showed different web pages:

- First response: Private Instance A
- Another response: Private Instance B

This demonstrated that the Application Load Balancer was distributing incoming requests between the two registered private instances.

## Project Outcome

Successfully demonstrated:

- Hosting web pages on private EC2 instances.
- Connecting to private EC2 instances through a Bastion Host.
- Using MobaXterm SSH Gateway (Jump Host).
- Deploying instances across two Availability Zones.
- Configuring an Auto Scaling Group.
- Creating and configuring a Target Group.
- Configuring an Application Load Balancer.
- Distributing HTTP requests between two private instances.
- Understanding the role of NAT Gateway in a private network architecture.

## Key Learnings

Through this project, I gained practical experience with:

1. AWS VPC networking and infrastructure.
2. Public and private EC2 instances.
3. Bastion Host and SSH Gateway connectivity.
4. Auto Scaling Groups and multi-AZ deployment.
5. Application Load Balancer and Target Groups.
6. Security Group configuration.
7. Hosting web applications using Python HTTP Server.
8. Understanding traffic distribution and high availability.

## Cleanup

After completing the practical implementation and testing the load balancing functionality, I terminated the EC2 instances and deleted the AWS resources created for this lab to avoid unnecessary ongoing AWS charges.

## Conclusion

This project helped me understand how multiple AWS networking and compute services work together to build a highly available application architecture.

I practically implemented private EC2 instances, Bastion Host connectivity, Auto Scaling, multi-AZ deployment, Target Groups, and Application Load Balancing.

It was a valuable hands-on experience in AWS Cloud Engineering and infrastructure management.
