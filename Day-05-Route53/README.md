# Day 05 – AWS Route 53: DNS and Routing Policies

## Introduction

In this learning session, I studied **Amazon Route 53**, a scalable Domain Name System (DNS) web service provided by AWS.

Amazon Route 53 helps route users to applications by translating domain names into IP addresses and directing traffic according to configured routing policies.

This session focused on understanding DNS concepts, record types, health checks, and different routing policies offered by Route 53.

## Learning Objectives

- Understand the purpose of Amazon Route 53.
- Learn about Hosted Zones and DNS Records.
- Understand different DNS record types.
- Learn how Alias Records work.
- Understand Health Checks.
- Explore different Route 53 Routing Policies.

## 1. Hosted Zones

A Hosted Zone is a container that holds DNS records for a domain.

There are two types:

- **Public Hosted Zone:** Used to route traffic on the internet.
- **Private Hosted Zone:** Used to route traffic within one or more associated VPCs.

## 2. DNS Records

DNS Records contain information that helps DNS resolve domain names and route traffic to the appropriate resources.

### Common DNS Record Types

| Record Type | Purpose |
|---|---|
| A | Maps a domain name to an IPv4 address. |
| AAAA | Maps a domain name to an IPv6 address. |
| CNAME | Maps one domain name to another domain name. |
| Alias | AWS-specific extension that points to selected AWS resources or supported records. |

## 3. DNS Resolution Flow

DNS Resolution is the process of translating a human-readable domain name into an IP address so that a browser can locate and connect to the correct server.

### How DNS Resolution Works

1. A user enters a domain name, such as `www.example.com`, into the browser.
2. The browser and operating system check available DNS cache entries.
3. If the IP address is not cached, a DNS query is sent to a DNS resolver.
4. The resolver obtains the required DNS information through the DNS hierarchy if needed.
5. The resolver returns the IP address to the client.
6. The browser uses that IP address to connect to the destination server and load the website.

**Key Learning:** DNS helps translate human-readable domain names into IP addresses, making websites easier to access.

## 4. Alias Records

Alias Records are an AWS Route 53 feature that allows DNS queries to be directed to supported AWS resources, such as:

- Elastic Load Balancing
- Amazon CloudFront
- Amazon S3 website endpoints

Alias Records can be used at the zone apex, unlike standard CNAME records.

## 5. Health Checks

Route 53 Health Checks monitor the health and availability of configured endpoints or other supported health-check targets.

They can be used with routing policies such as Failover Routing to help direct traffic away from unhealthy endpoints.

## 6. Routing Policies

Routing Policies determine how Route 53 responds to DNS queries and directs users toward resources.

### 5.1 Simple Routing

- Routes traffic to a single resource or a set of configured values.
- Useful for basic DNS configurations.
- Does not provide health-based routing decisions by itself.

### 5.2 Weighted Routing

- Distributes traffic among multiple resources according to assigned weights.
- Useful for testing new application versions and gradual deployments.
- Example: Sending a larger share of DNS queries to one application version and a smaller share to another.

### 5.3 Latency-Based Routing

- Routes users to the AWS resource that provides the lowest network latency based on AWS latency measurements.
- Useful for applications deployed across multiple AWS Regions.
- Helps improve the user experience.

### 5.4 Failover Routing

- Uses primary and secondary resources.
- Health checks can help determine whether the primary resource is healthy.
- When the primary resource is unhealthy, DNS responses can direct users to the secondary resource.

### 5.5 Geolocation Routing

- Routes traffic based on the geographic location of the DNS query.
- Can direct users to different resources based on their location.
- Useful for location-specific content and application requirements.

## 7. Real-World Use Cases

- **Weighted Routing:** Gradually shifting traffic to a new application version.
- **Latency-Based Routing:** Serving users through resources in regions with lower network latency.
- **Failover Routing:** Directing users to a backup resource when the primary becomes unhealthy.
- **Geolocation Routing:** Serving location-specific content to users in different countries or regions.

## 8. Key Learnings

- Understood the purpose of Amazon Route 53.
- Learned about Public and Private Hosted Zones.
- Studied DNS record types such as A, AAAA, and CNAME.
- Understood Alias Records and their use with AWS resources.
- Learned how Health Checks work.
- Studied Simple, Weighted, Latency-Based, Failover, and Geolocation Routing Policies.
- Understood how DNS routing can improve application availability and user experience.

## 9. Practical Status

This session was focused on theoretical learning and conceptual understanding.

I watched practical demonstrations to understand how Route 53 is configured and how its routing policies work.

I did not purchase or register a domain name or create a live Route 53 configuration because I am currently focusing on learning AWS services.

I plan to use Amazon Route 53 in a complete end-to-end project when I am ready to deploy my own application.

## 10. Conclusion

This learning session helped me understand how Amazon Route 53 manages DNS resolution and directs users to application resources.

I also learned how different routing policies can support application availability, performance, and traffic distribution.

Although I have not performed a live Route 53 implementation yet, this theoretical knowledge will help me when I work on a complete AWS deployment project.

---

**Learning Type:** Theoretical Study and Practical Demonstrations

**Technologies Covered:** Amazon Route 53, DNS, Hosted Zones, DNS Records, Health Checks, Routing Policies
