# Day 04 – VPC Security Groups and Network ACLs

## Introduction

In this practical, I learned about two important network security components of Amazon VPC:

1. **Security Groups**
2. **Network Access Control Lists (Network ACLs)**

Both are used to control network traffic in AWS, but they work at different levels.

## Lab Objective

The objective of this practical was to understand how Security Groups and Network ACLs control inbound and outbound traffic and how both work together to secure an EC2 instance.

## Concepts Learned

### 1. Security Groups

- Security Groups act as virtual firewalls for EC2 instances.
- They control inbound and outbound traffic.
- They are stateful, meaning return traffic is automatically allowed for an established connection.
- They support allow rules only.

### 2. Network ACLs

- Network ACLs act as firewalls at the subnet level.
- They control both inbound and outbound traffic.
- They are stateless, meaning inbound and outbound traffic must be allowed separately.
- They support both allow and deny rules.
- Rules are evaluated in numerical order, starting with the lowest rule number.

## Practical Implementation

For this practical, I reused my previously created AWS resources:

- **VPC:** `demo-vpc`
- **EC2 Instance:** `demo`
- **Application:** Python HTTP Server
- **Port:** `8000`

I used the same Python HTTP Server project to test how Security Groups and Network ACLs affect network connectivity.

### Step 1: Testing Security Group Rules

First, I blocked the required traffic through the Security Group.

As expected, I could not access the website through the browser.

### Step 2: Testing Network ACL Rules

Next, I allowed the required traffic through the Security Group but configured the Network ACL to deny it.

The website was still inaccessible because the Network ACL was blocking the traffic.

### Step 3: Allowing Traffic Through Both

Finally, I configured both the Security Group and Network ACL to allow the required traffic.

After allowing traffic through both security layers, I was able to access the Python HTTP Server through the browser.

## Security Group vs Network ACL

| Feature | Security Group | Network ACL |
|---|---|---|
| Level | Instance level | Subnet level |
| Type | Stateful | Stateless |
| Allow Rules | Yes | Yes |
| Deny Rules | No | Yes |
| Rule Evaluation | All applicable rules | In numerical order |

## Key Learnings

- Understood the difference between Security Groups and Network ACLs.
- Learned how AWS controls network traffic at different levels.
- Practically tested traffic blocking using Security Groups.
- Practically tested traffic blocking using Network ACLs.
- Understood why both security layers must allow the required traffic for connectivity.
- Learned the difference between stateful and stateless firewalls.

## Security Considerations

- Avoid allowing unnecessary inbound traffic.
- Restrict access to only the required ports and trusted IP addresses.
- Use Security Groups and Network ACLs together as layers of network security.
- Follow the principle of least privilege.

## Conclusion

This practical helped me understand how Security Groups and Network ACLs work together inside an Amazon VPC.

By testing different allow and deny configurations on my EC2 instance, I gained practical knowledge of AWS network security and traffic control.

**Note:** This practical was documented from my hands-on experience. Original screenshots are not available for this lab.

---

**Technologies Used:** AWS VPC, EC2, Security Groups, Network ACLs, Python HTTP Server
