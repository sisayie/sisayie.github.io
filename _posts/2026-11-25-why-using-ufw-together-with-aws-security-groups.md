---
title: "Why using UFW together with AWS Security Groups?"
author: Dr. Sisay Adugna Chala
seo_title: "AWS EC2 SSH Security: Combining UFW and Security Groups"
description: "Understand the benefits of using multiple security features on your server such as combining UFW and AWS Security Groups"
excerpt: "Understand the benefits of using multiple security features on your server such as combining UFW and AWS Security Groups"
date: 2026-11-24
permalink: /posts/2026/11/2026-11-25-why-using-ufw-together-with-aws-security-groups/
categories: 
  - DevOps
  - AWS
  - Security
tags:
    - AWS
    - Amazon Web Services
    - EC2
    - Ubuntu
    - Linux
    - UFW
    - SSH
    - DevOps
    - Cloud Infrastructure
---

<!-- * TOC
{:toc} -->

The main advantage of using UFW together with AWS Security Groups is an additional layer of security. If one layer is misconfigured or changed accidentally, the other can still protect your server.

This is known as Defense in Depth.

## I. Advantages of using both

### 1. Protection against configuration mistakes

Imagine someone accidentally changes your AWS Security Group to allow SSH (port 22) from anywhere (`0.0.0.0/0`).

- Without UFW: Your SSH port becomes publicly accessible.
- With UFW: If SSH is restricted to your IP, the server-level firewall still blocks unauthorized connections.

### 2. Protection if your EC2 instance moves

The second advantage is because AWS Security Groups are tied to AWS network interfaces while UFW is configured inside the operating system.

If you migrate your application to another environment (another cloud provider, VPS, or on-premises server), you can retain your UFW firewall rules.

### 3. More granular control

Security Groups control network access at the AWS level.

UFW lets you manage access directly on the server.

For example:

- AWS Security Group: Allow HTTPS traffic.
- UFW: Allow HTTPS but restrict SSH to a specific IP.
- UFW: Restrict access to specific services or network interfaces.

### 4. Independent security layers

If someone accidentally modifies one firewall, the other can still enforce its rules. The table below summarizes the different scenarios:

| Scenario | Security Group | UFW |
| --- | --- | --- |
| SG accidentally opens port 3000 | Allows | Blocks |
| UFW accidentally allows port 3000 | Blocks | Allows |
| Both allow port 3000 | Allows | Allows |
| Both block port 3000 | Blocks | Blocks |

## II. Is there any disadvantage?

Yes, there are a few disadvantages:

- More configuration to maintain.
- Troubleshooting connectivity becomes slightly harder.
- Firewall rules can become inconsistent.
- Docker networking can bypass or interact unexpectedly with UFW rules.

## III. Best Practices

For a production EC2 server, I recommend:

AWS Security Groups

**Primary layer**:
- Allow ports 80 and 443 publicly.
- Allow SSH only from trusted IPs.
- Deny unnecessary inbound ports.
  UFW

**Secondary layer**:
- Allow only required services.
- Restrict SSH independently.
- Block unnecessary inbound traffic.

In conclusion, using both is good security practice. Security Groups protect your EC2, while UFW provides an additional layer of protection inside the operating system.

As I already highlighted above, the biggest benefit is that a mistake in one firewall doesn't automatically expose your server.