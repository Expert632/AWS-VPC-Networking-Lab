AWS VPC & Networking Lab

### Learn Cloud Networking the Practical Way

This hands-on lab demonstrates how to **design and configure a secure network in AWS** using **Virtual Private Cloud (VPC)**.

In cloud environments, **networking is the foundation of security**. Without proper network configuration, applications are exposed to risks. This lab shows, **step by step**, how to build a **scalable, secure, and professional AWS network**.

By completing this lab, you will understand:

* How to create isolated network architectures in AWS
* How to manage **public and private subnets**
* How to control access using **security groups and NACLs**
* How to allow internet access safely
* How to monitor network traffic using **VPC Flow Logs**

This lab is perfect for students, beginners, and junior cloud engineers aiming to **master AWS networking best practices**.

---

# 🧠 Key Networking Concepts

| Concept                | Explanation                                                              |
| ---------------------- | ------------------------------------------------------------------------ |
| VPC                    | A logically isolated section of AWS where you launch your resources      |
| Subnet                 | Subdivisions of a VPC to separate public and private resources           |
| Internet Gateway (IGW) | Enables public internet access for your VPC                              |
| Route Table            | Controls how traffic flows between subnets and the internet              |
| EC2 Instance           | Virtual server hosting your applications                                 |
| Security Group         | Stateful firewall controlling inbound/outbound traffic at instance level |
| NACL (Network ACL)     | Stateless firewall controlling traffic at subnet level                   |
| VPC Flow Logs          | Logs all network traffic for monitoring and troubleshooting              |

---

# 🏗 Lab Architecture

The final architecture we aim to build:

```
          Internet
             ↓
      Internet Gateway
             ↓
       Public Subnet → EC2 Web Servers
       Private Subnet → EC2 App/DB Servers
             ↓
Security Groups + NACLs control access
             ↓
       VPC Flow Logs monitor traffic
```

This setup is **typical in real-world cloud deployments**, separating **public-facing servers** from **internal resources**, while maintaining **secure and monitored network access**.

---

# ⚙️ Lab Steps

## Step 1 — Create VPC

Start by creating a **Virtual Private Cloud (VPC)**.

* This is the **foundation of your network**
* Define the **CIDR block** (IP range) for your network
* Example: `10.0.0.0/16`

---

## Step 2 — Create Public and Private Subnets

Subnets allow **logical separation** of resources:

* **Public Subnet:** Servers needing internet access (e.g., Web servers)
* **Private Subnet:** Internal servers (e.g., database, internal apps)

This ensures **least exposure to the internet** and better security.

---

## Step 3 — Attach an Internet Gateway (IGW)

To allow **internet access**, attach an **IGW to your VPC**.

* Public subnets can now reach the internet
* Private subnets remain **isolated unless routed through NAT**

This is a **key step in cloud networking security**.

---

## Step 4 — Configure Route Tables

Route tables control **traffic flow**:

* Public subnet routes → IGW
* Private subnet routes → local or NAT gateway

Proper route configuration ensures **correct and secure communication**.

---

## Step 5 — Launch EC2 Instances

Deploy EC2 servers in your subnets:

* Web servers in **public subnet**
* App/DB servers in **private subnet**

This demonstrates **realistic cloud deployments**.

---

## Step 6 — Configure Security Groups

Security groups are **stateful firewalls at instance level**:

* Define **inbound rules** (e.g., allow HTTP/SSH)
* Define **outbound rules** (e.g., allow database connections)

Security groups **follow the principle of least privilege**.

---

## Step 7 — Configure Network ACLs (NACLs)

NACLs are **stateless firewalls at subnet level**:

* Add another layer of **network protection**
* Example: block specific IPs or restrict unwanted traffic

Together with security groups, they **ensure defense in depth**.

---

## Step 8 — Enable VPC Flow Logs

Flow logs allow you to **monitor all network traffic**:

* Detect anomalies
* Audit security incidents
* Troubleshoot connectivity issues

This is a **professional-level monitoring practice** used by Cloud Security Engineers.

---

# 🛡 Security Best Practices Demonstrated

* Public/Private subnet separation
* Least-privilege access control using security groups and NACLs
* Internet access only for public resources
* Continuous traffic monitoring with VPC Flow Logs
* Real-world scalable cloud network design

---

# 🎯 Skills Demonstrated

Completing this lab shows you can:

* Build secure AWS networks from scratch
* Design public/private subnet architectures
* Configure firewalls at instance and subnet level
* Attach Internet Gateways and manage routing
* Monitor network activity with professional-grade tools

This is exactly the **kind of practical skill recruiters look for in Cloud/DevSecOps roles**.

---

# 🚀 Why This Lab Matters

Misconfigured networks are one of the **top causes of cloud breaches**.
This lab demonstrates **industry-standard network security practices**, giving you the confidence to **design, secure, and monitor cloud infrastructure professionally**.



