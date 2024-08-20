## Overview
I followed my System Deployment Plan from Milestone 2 to deploy a functional cloud environment for my example organization

The AWS Resources Deployed Include:
* VPC
* Subnets
* EC2 instances
* Security groups
* NAT Gateway
* Lambda functions.

***
## VPC Overview
The Virtual Private Cloud (VPC) is the foundation of the AWS environment. It isolates the resources in a separate network, providing control over network configuration and security. The VPC is configured with a CIDR block of 10.0.0.0/16, which allows me to create multiple subnets within this address range. For high availability, I created both public and private subnets across different availability zones (us-east-1a and us-east-1b). The public subnets are intended for internet-facing resources, such as the Bastion Host, while the private subnets host sensitive resources like the Security Management Server that should not be directly accessible from the internet.

<img width="1245" alt="VPC Overview" src="https://github.com/user-attachments/assets/e8bc6d86-3f23-4ccd-ab4c-f6ed85355ad1">

## NAT Gateway Configuration
The NAT Gateway is deployed in the public subnet to allow instances in the private subnet to access the internet while preventing direct inbound internet connections. This setup makes sure that the private instances remain secure while still having internet access. The NAT Gateway is associated with a route table that routes traffic from the private subnet to the internet via the NAT Gateway.
<img width="1211" alt="NAT Gateway Configuration" src="https://github.com/user-attachments/assets/4764599d-f0fa-48bd-963b-e77cdf124dd9">

## Security Groups
The Security Groups control inbound and outbound traffic to our AWS resources. The Bastion Host Security Group allows SSH access only from specific IP addresses to manage instances within the VPC. The Security Management Server Security Group only allows SSH access from the Bastion Host to further isolate the private server from public access
<img width="1218" alt="Security Groups" src="https://github.com/user-attachments/assets/29128532-bd89-4b25-abee-2e50f68c1a91">

## EC2 Instances
The Bastion Host is deployed in the public subnet. It serves as the gateway for SSH access to instances in the private subnet. It uses an Amazon Linux 2 AMI. The Security Management Server is deployed in the private subnet. It handles security management tasks and is only accessible via the Bastion Host
<img width="1244" alt="EC2 Instances" src="https://github.com/user-attachments/assets/13cbe500-d8b9-470e-9d06-a81289e2750c">

## Key Transfer
To access the Security Management Server from the Bastion Host, the private SSH key was transferred using SCP.
<img width="575" alt="Transfer of Key" src="https://github.com/user-attachments/assets/65cd67f2-b3da-45fc-95b7-1b49532513a2">

## Lambda Function
The Lambda Function automated the security notifications and is triggered by events like state changes to the EC2 Instances. The function is configured using ARN to send emails to my Gmail account. This enables real-time monitoring of the instances and alerts of any changes. 
<img width="1280" alt="Screen Shot 2024-08-19 at 8 14 30 PM" src="https://github.com/user-attachments/assets/350b1c12-c021-4f1f-80dd-36490bf674db">


***

# Testng and Validation
We had to test the connectivity of the instances, the network access, the security, and the SNS capabilities

## SSH Into Bastion Host
I was able to successfully SSH into the Bastion Host, which is deployed in the public subnet, confirming that the security group rules were correctly configured to allow SSH access from specific IP addresses.

<img width="571" alt="SSH Into Bastion Host" src="https://github.com/user-attachments/assets/cb257e5f-9ea4-4d68-83f8-ec7712f53b38">

## SSH Into Private Server
I tested SSH access from the Bastion Host to the Security Management Server which is in the private subnet. This step confirmed that the private server is isolated from direct public access and that the Bastion Host was successful.

<img width="560" alt="SSH Into Private Server" src="https://github.com/user-attachments/assets/f71431cf-8575-4e0f-aa49-e9e9c7421922">

## Connectivity Ping
We ran a ping command to Google's public DNS server to confirm that the NAT Gateway was correctly configured and that internet access was available to the private instances without exposing them to the public internet

<img width="522" alt="Connectivity Ping" src="https://github.com/user-attachments/assets/aefc2e52-c024-40ac-8ff0-bd610fc710b9">

## SNS Test
We created a test event using our lambda function to ensure that the connectivity was successful and that the function worked as intended.
<img width="1317" alt="SNS Test" src="https://github.com/user-attachments/assets/d7591b6d-3c24-4bff-a5fe-ec9da9dd7723">


