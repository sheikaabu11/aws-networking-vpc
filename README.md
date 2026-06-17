<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Sheika Abuthair  
**Email:** sheikaabuthaircyber11@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

Today, we are creating and configuring an AWS Virtual Private Cloud (VPC) from scratch. We will set up a custom VPC, create a public subnet, and attach an Internet Gateway to enable internet connectivity. This project helps us understand the fundamentals of AWS networking and how cloud resources communicate securely within a network.

### What is Amazon VPC?

Amazon VPC (Virtual Private Cloud) is a service that allows you to create a private, isolated network within AWS where you can launch and manage cloud resources securely. It gives you full control over your networking environment, including IP address ranges, subnets, routing, and internet access.

In today's project, I used Amazon VPC to create a custom private network environment in AWS. I created a new VPC with its own IPv4 CIDR block, launched a subnet within the VPC, and attached an Internet Gateway to enable internet connectivity. This allowed me to understand how AWS networking components work together to provide a secure and organized network for cloud resources.

### Personal reflection

This project took approximately 20–30 minutes to complete. Most of the time was spent creating and configuring the VPC, subnet, and Internet Gateway, while also understanding how these networking components work together to provide internet connectivity within AWS.

One thing I didn't expect was that creating a subnet alone does not make it public. I learned that a subnet requires an Internet Gateway, appropriate route table entries, and public IP assignment settings before resources in the subnet can access the internet. This showed me that AWS networking involves multiple components working together to provide connectivity.

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, we are accessing the AWS VPC console and creating a new Virtual Private Cloud (VPC)

### How VPCs work

VPCs (Virtual Private Clouds) are isolated virtual networks within AWS that allow you to launch and manage cloud resources securely. A VPC gives you full control over your networking environment, including IP address ranges, subnets, routing, and internet access. It acts like your own private network in the AWS cloud, where you can define how resources communicate with each other and with the internet.

### Why there is a default VPC in AWS accounts

WS provides a default VPC in each region to make it easy for users to launch resources without having to configure networking manually. The default VPC comes preconfigured with public subnets, route tables, and an Internet Gateway, allowing services like EC2 instances to access the internet immediately. This helps beginners get started quickly, while custom VPCs can be created later for more control, security, and advanced networking requirements.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

An IPv4 CIDR block (Classless Inter-Domain Routing block) is a range of IP addresses assigned to a network. It is written in the format IP address/prefix length, such as 10.0.0.0/16. The prefix length determines how many IP addresses are available within the network. In AWS, a CIDR block is assigned to a VPC or subnet to define the range of private IP addresses that resources within that network can use. For example, 10.0.0.0/16 provides 65,536 IP addresses for the VPC.

---

## Subnets

### What I did in this step

In this step, we are creating a subnet inside our VPC. A subnet is a smaller network segment within a VPC that helps organize and manage AWS resources. By creating a subnet, we divide the VPC's IP address range into smaller sections where resources such as EC2 instances can be deployed. This helps improve network organization, security, and resource management within the cloud environment.

### Creating and configuring subnets

Subnets are smaller, logical divisions of a VPC that allow you to organize and manage resources within your network.

### Public vs private subnets

A subnet is not considered a public subnet simply because it has been created inside a VPC. To become a public subnet, it must have a route to the internet through an Internet Gateway (IGW) in its route table.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

You would enable auto-assign public IPv4 addresses so that any EC2 instance launched in the subnet automatically receives a public IP address. This allows the instance to communicate directly with the internet, making it accessible for tasks such as web hosting, software updates, and remote administration (SSH/RDP). Without a public IP address, the instance can only communicate within the private network unless additional networking components are configured.

---

## Internet gateways

### What I did in this step

In this step, we are creating and attaching an Internet Gateway (IGW) to our VPC. The Internet Gateway acts as a bridge between our VPC and the internet, allowing resources within the VPC to send and receive traffic from the outside world. This is a crucial step in making our subnet public and enabling internet connectivity for resources such as EC2 instances hosted within the VPC

### Setting up internet gateways

An Internet Gateway (IGW) is an AWS networking component that connects a VPC to the internet

Attaching an Internet Gateway (IGW) to a VPC enables communication between the VPC and the internet. It provides a path for internet-bound traffic, allowing resources with public IP addresses to send and receive data from the internet. However, simply attaching an IGW does not automatically make resources accessible from the internet; the VPC must also have appropriate route table entries and public IP assignments configured. This step is essential for creating public-facing resources such as web servers and applications.

![Image](http://learn.nextwork.org/compassionate_red_daring_abiu/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

### What I'm doing in this extension

### Exploring CloudShell and CLI

### Debugging my setup

### Comparing CloudShell vs AWS Console

---

---
