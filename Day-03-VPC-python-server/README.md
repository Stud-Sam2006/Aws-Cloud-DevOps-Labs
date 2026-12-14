# Day 03 – Hosting a Python HTTP Server on AWS EC2 using a Custom VPC

## 1. Introduction to Amazon VPC

Amazon Virtual Private Cloud (VPC) is an AWS service that allows users to create an isolated virtual network within the AWS Cloud.

It provides control over networking resources such as IP address ranges, subnets, route tables, and network connectivity.

## 2. Lab Objective

The objective of this hands-on lab was to:

- Create a custom VPC.
- Launch an EC2 instance inside the custom VPC.
- Establish an SSH connection using MobaXterm.
- Run a Python HTTP Server on port 8000.
- Configure AWS Security Group inbound rules.
- Access the Python server through a web browser.

## 3. AWS Resources and Technologies Used

- Amazon VPC
- Amazon EC2
- AWS Security Groups
- Ubuntu Linux
- MobaXterm
- Python 3
- SSH

## 4. Practical Implementation

### Step 1: Create a Custom VPC

- Created a custom VPC named `demo-vpc`.
- Used this VPC as the networking environment for the lab.

### Step 2: Launch an EC2 Instance

- Launched an EC2 instance named `demo`.
- Selected the custom VPC `demo-vpc` during instance configuration.
- Used the EC2 instance as the host for the Python HTTP Server.

### Step 3: Connect to EC2 Using MobaXterm

- Opened MobaXterm.
- Created a new SSH session.
- Entered the EC2 instance's Public IP address.
- Provided the SSH username.
- Established a successful SSH connection.

### Step 4: Run Python HTTP Server

Used the following command to start a Python HTTP Server on port `8000`.

```bash
python3 -m http.server 8000
```

This command starts a simple HTTP server that serves files from the current working directory.

### Step 5: Configure AWS Security Group

- Opened the EC2 instance's Security Group.
- Added a new inbound rule.
- Selected Custom TCP.
- Configured port `8000`.
- Set the source to `0.0.0.0/0` for practice purposes.

### Step 6: Access Python Server Through Browser

Opened a web browser and accessed the Python HTTP Server using the EC2 Public IP address and port `8000`.

Example:

```text
http://EC2-PUBLIC-IP:8000
```

Successfully accessed the Python HTTP Server through the browser.

## 5. Security Group Configuration

The following inbound rule was used during this practical lab:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 8000 | 0.0.0.0/0 |

**Security Note:** The `0.0.0.0/0` source allows traffic from any IPv4 address. It was used for temporary learning purposes. For future practice, access will be restricted to my own public IP address using `/32`.

## 6. Key Learnings

Through this hands-on lab, I learned:

- How to create a custom VPC in AWS.
- How to launch an EC2 instance inside a custom VPC.
- How to establish SSH connectivity using MobaXterm.
- How to run a Python HTTP Server on a custom port.
- How AWS Security Groups control inbound traffic.
- How to access a cloud-hosted application through a Public IP address and port.

## 7. Security Considerations

- SSH access should be restricted to trusted IP addresses.
- Application ports should only be opened to required sources.
- Avoid exposing development servers to the entire internet.
- Follow the Principle of Least Privilege when configuring network access.

## 8. Conclusion

This hands-on lab helped me understand the fundamentals of AWS networking and application deployment.

I gained practical experience in creating a custom VPC, launching an EC2 instance inside it, establishing SSH connectivity, running a Python HTTP Server, and configuring Security Group inbound rules.

This practical exercise strengthened my understanding of AWS networking and cloud-based application hosting.

## 9. Screenshots

### Custom VPC
![VPC Details](Screenshots/VPC-details.png)

### SSH Connection
![SSH Connection](Screenshots/VPC-Resource-map.png)

### EC2 Instance
![EC2 Instance](Screenshots/EC2-instance.png)

### Security Group Configuration
![Security Group](Screenshots/allow-port-8000.png)

### Python HTTP Server
![Python Server](Screenshots/Python-server.png)





