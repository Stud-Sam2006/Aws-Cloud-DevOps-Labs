# Day 02 – Deploying Jenkins on AWS EC2

## 1. Introduction to Amazon EC2

Amazon Elastic Compute Cloud (EC2) is a service provided by AWS that allows users to launch and manage virtual servers in the cloud.

EC2 provides scalable computing capacity and allows us to deploy applications and tools such as Jenkins.

## 2. Lab Objective

The objective of this hands-on lab was to:

- Launch an EC2 instance on AWS.
- Connect to the instance using SSH.
- Install Java (OpenJDK 21).
- Install Jenkins.
- Configure Security Group inbound rules.
- Access Jenkins through a web browser.

## 3. Technologies Used

- Amazon Web Services (AWS)
- Amazon EC2
- Ubuntu Linux
- MobaXterm
- Java (OpenJDK 21)
- Jenkins
- SSH
- AWS Security Groups

## 4. Practical Implementation

### Step 1: Launch an EC2 Instance

- Launched an EC2 instance using Ubuntu.
- Configured the required instance settings.
- Obtained the public IPv4 address.

### Step 2: Connect to EC2 using MobaXterm

- Opened MobaXterm.
- Created a new SSH session.
- Entered the EC2 public IP address.
- Connected to the instance using the SSH private key.

### Step 3: Install Java

First, updated the Ubuntu package list.

```bash
sudo apt update
```

Installed Fontconfig and OpenJDK 21 JRE.

```bash
sudo apt install fontconfig openjdk-21-jre
```

Verified the Java installation.

```bash
java -version
```

### Step 4: Install Jenkins

Added the official Jenkins repository signing key.

```bash
sudo wget -O /etc/apt/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian/jenkins.io-2026.key
```

Added the Jenkins repository.

```bash
echo "deb [signed-by=/etc/apt/keyrings/jenkins-keyring.asc]" \
  https://pkg.jenkins.io/debian binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null
```

Updated the package list.

```bash
sudo apt update
```

Installed Jenkins.

```bash
sudo apt install jenkins
```

### Step 5: Configure AWS Security Group

Configured the EC2 Security Group to allow inbound traffic on port **8080** for accessing Jenkins.

### Step 6: Access Jenkins through Browser

Opened a web browser and accessed Jenkins using:

```text
http://<EC2-Public-IP>:8080
```

Successfully reached the Jenkins initial setup page.

## 5. Practical Result

Successfully launched an AWS EC2 instance, connected through SSH using MobaXterm, installed Java and Jenkins, configured the Security Group, and accessed the Jenkins setup interface through a web browser.

## 6. Key Learnings

Through this hands-on lab, I learned:

- How to launch an EC2 instance.
- How to connect to AWS EC2 using SSH.
- How to use MobaXterm for remote server management.
- How to update Ubuntu packages.
- How to install Java using APT.
- How to configure the Jenkins package repository.
- How to install Jenkins on Ubuntu.
- How AWS Security Groups control inbound traffic.
- How to access a cloud-hosted application through a public IP and port.

## 7. Security Considerations

- SSH access should be restricted to trusted IP addresses.
- Jenkins port 8080 should not be unnecessarily exposed to the public internet.
- Private SSH keys and administrator passwords should never be uploaded to GitHub.

## 8. Conclusion

This hands-on lab helped me understand how to deploy Jenkins on an AWS EC2 instance.

I gained practical experience in Linux package management, SSH connectivity, Java installation, Jenkins installation, and AWS Security Group configuration.

This lab was an important step in understanding how DevOps tools can be hosted and managed on cloud infrastructure.


## Screenshots

### EC2 Instance Launch
![Launch EC2 Instance](Screenshots/Launch%20instance.png)

### EC2 Instance Details
![EC2 Instance Details](Screenshots/Instance%20summary.png)

### Unlock Jenkins
![Unlock Jenkins](Screenshots/Unlock%20Jenkins.png)

### Jenkins Setup
![Jenkins Setup](Screenshots/Deploy%20Jenkins.png)





