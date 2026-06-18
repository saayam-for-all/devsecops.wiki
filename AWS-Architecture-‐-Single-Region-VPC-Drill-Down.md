# Saayam AWS Architecture

## AWS Region

Our application is hosted across **3 AWS regions** to improve availability, support disaster recovery, and reduce the impact of regional failures.

The primary region for handling business traffic is **North Virginia (us-east-1)**. The backup and disaster recovery regions are **Ireland (eu-west-1)** and **Stockholm (eu-north-1)**.

All regions follow a similar internal architecture so that the application can support regional failover, environment parity, and database replication.

## API Gateway

We have an API Gateway created in each region to redirect incoming API calls to the respective services.

Each region includes its own API Gateway so traffic can be routed regionally through Route 53 based on availability, failover requirements, or latency-based routing.

## VPC

We created a custom VPC within each AWS region. The CIDR range is TBD.

Each regional VPC is spread across **2 Availability Zones**.

Each Availability Zone has:

- 1 Public Subnet
- 1 Private Application Subnet
- 1 Private Database Subnet

The VPC has an Internet Gateway to facilitate internet connectivity for public subnets. Private subnets can access the internet through the NAT Gateway.

The VPC has an S3 Gateway VPC Endpoint. As per AWS documentation, endpoints can help reduce NAT Gateway charges and improve security by allowing resources inside the VPC to access S3 directly.

## Subnets

### Public Subnet

- The public subnet consists of the Web Layer, which is accessible to the public.
- Associate an elastic public IP address with this subnet.

**Note:** Elastic IPs are charged, so they should be used only in production. For testing within the free tier, use auto-assigned public IPs.

The public subnet also contains the NAT Gateway, so private subnets can communicate with the internet when required.

### Private Subnet 1

- Private Subnet 1 consists of the Application Layer.
- Our EKS cluster runs within this subnet.

### Private Subnet 2

- Private Subnet 2 consists of the Database Layer.
- Our RDS Aurora PostgreSQL cluster runs within this subnet.

**Note:** For private subnets to successfully connect with S3 or the internet, make sure proper routing is configured in the route tables associated with the subnet.

## Database Replication

The RDS Aurora PostgreSQL database layer is replicated across the supported AWS regions.

Database replication is shown between:

- North Virginia (us-east-1)
- Ireland (eu-west-1)
- Stockholm (eu-north-1)

Northern Virginia acts as the primary business region, while Ireland and Stockholm support backup, disaster recovery, and regional failover readiness.

## Security
- Set up Security Groups at the instance level.
- Set up Network ACLs at the subnet level.
- Set up IAM roles to access AWS services so that it prevents any unauthorized/unintended access.

**TODO:** More security measures to be added here.

## Higher Level Architecture Diagram
![AWS diag](https://github.com/saayam-for-all/devops/blob/narang_aws_architecture_docs/Docs/Saayam_AWS_Self_Managed.png)

<img width="1031" height="1071" alt="Archtectural_diagram_with_3instances" src="https://github.com/user-attachments/assets/28406aa8-e585-402e-98ea-635a5e63a323" />

# Why this diagram helpful

<img width="784" height="323" alt="image" src="https://github.com/user-attachments/assets/dbb42c02-dece-4628-9f77-6ebd9772eab4" />



