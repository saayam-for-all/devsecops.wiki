

# Saayam AWS Architecture

## AWS Region
Our application is hosted in 2 regions to make sure it's fail safe in case of any disasters. Primary region for handling our business is North Virginia (us-east-1) and the backup region for disaster recovery will be Ireand(eu-west-1).
Both regions have a similar internal architecture. Let's drill down.

## API Gateway
We have an API gateway created in each region to redirect incoming API calls to respective services.

## VPC
- We created a custom VPC(CIDR range TBD) within the region. 
- The VPC is spread over 2 availability zones.
- Each Availability Zone has 1 Public Subnet, 2 private subnets.
- The VPC has Internet Gateway to facilitate internet connectivity for public subnets. (Private Subnets can use this via NAT gateway)
- The VPC has a s3 Gateway VPC endpoint. As per AWS documentation - Endpoints can help reduce NAT gateway charges and improve security by accessing S3 directly from the VPC.

## Subnets
- ### Public Subnet
  - Consists of our Web Layer which is accessible to Public.
  - Associate an elastic public IP address with this subnet.(Note: elastic IPs are charged. So use only in production. Use auto-assigned for testing within free-tier)
  - We have a NAT Gateway so that our private subnets can utilize this to communicate to internet.

- ### Private Subnet 1
  - Consists of Application Layer. Our EKS cluster runs within this subnet.

- ### Private Subnet 2
  - Consists of the Database Layer. Our RDS-Aurora Postgres cluster runs within this subnet.

Note: For Private subnets to successfully connect with s3 or internet, make sure to set up proper routing in route tables associated with the subnet.

## Security
- Set up Security Groups at instance level.
- Set up Network ACLs at subnet level.
- Set up IAM roles to access AWS services so that it prevents any unauthorized/unintended access.
* TODO: More security measures to be added here.

## Higher Level Architecture Diagram
![AWS diag](https://github.com/saayam-for-all/devops/blob/narang_aws_architecture_docs/Docs/Saayam_AWS_Self_Managed.png)
<!--![AWS_architecture drawio png drawio](https://github.com/user-attachments/assets/dbff9a14-92c9-40e5-be2d-18ed9ae71288)-->

![ci_cd-Page-2](https://github.com/user-attachments/assets/3dacdb38-b44f-4eb2-9b7e-8b060ee22328)




# Why this diagram helpful

<img width="784" height="323" alt="image" src="https://github.com/user-attachments/assets/dbb42c02-dece-4628-9f77-6ebd9772eab4" />
<img width="1031" height="1071" alt="Archtectural_diagram_with_3instances" src="https://github.com/user-attachments/assets/e281c2ca-2489-491d-981d-0967914ad692" />


