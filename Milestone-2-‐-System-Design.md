# System Design Diagram
[System Design Diagram](https://drive.google.com/file/d/1h_69BSzMgg5_uKnCzagvu3VWtMQwqEkI/view?usp=sharing)

![Diagram](https://drive.google.com/file/d/1h_69BSzMgg5_uKnCzagvu3VWtMQwqEkI/view)

## **System Deployment Plan**

This deployment plan outlines the step-by-step process for setting up the cloud security automation environment in AWS. The plan covers the creation and configuration of necessary AWS resources, including EC2 instances, Lambda functions, VPC configurations, security groups, and networking setup.

### **1. Create the VPC and Subnets**

#### 1.1. Create a Virtual Private Cloud (VPC)
- Navigate to the **VPC Dashboard** in AWS.
- Create a new VPC named **"Organization Cloud Environment"**.
- Configure the CIDR block as required (e.g., `10.0.0.0/16`).

#### 1.2. Create Subnets
- **Public Subnet**:
  - Name: **Public Subnet**
  - Associate with an Availability Zone.
  - Set the CIDR block (e.g., `10.0.1.0/24`).
- **Private Subnet**:
  - Name: **Private Subnet**
  - Associate with a different Availability Zone.
  - Set the CIDR block (e.g., `10.0.2.0/24`).

#### 1.3. Attach an Internet Gateway (IGW)
- Create and attach an Internet Gateway to the VPC for public subnet access.

#### 1.4. Configure a NAT Gateway
- Create a NAT Gateway in the Public Subnet to allow outbound traffic from the Private Subnet.
- Associate the NAT Gateway with the appropriate route table.

### **2. Configure Security Groups**

#### 2.1. Lambda Security Group
- Create a security group named **"Lambda Security Group"**.
- **Inbound Rules**: Allow HTTP (port 80) and HTTPS (port 443) traffic from specific IP ranges.
- **Outbound Rules**: Allow all outbound traffic or restrict based on requirements.

#### 2.2. Security Management Server Group
- Create a security group named **"Security Management Server Group"**.
- **Inbound Rules**: Allow SSH (port 22) traffic only from trusted IP addresses.
- **Outbound Rules**: Allow all outbound traffic.

#### 2.3. Bastion Host Security Group
- Create a security group for the Bastion Host in the Public Subnet.
- **Inbound Rules**: Allow SSH (port 22) traffic only from your local IP.

### **3. Deploy EC2 Instances**

#### 3.1. Deploy Bastion Host
- Create an EC2 instance in the Public Subnet.
- Use an Amazon Linux 2 AMI.
- Attach the **Bastion Host Security Group**.
- Generate and store an SSH key pair for secure access.

#### 3.2. Deploy Security Management Server
- Create an EC2 instance in the Private Subnet.
- Select an AMI that supports your security management tools.
- Attach the **Security Management Server Group**.

### **4. Deploy Lambda Functions**

#### 4.1. Create Lambda Functions
- **Security Log Analyzer**: Create a Lambda function to analyze security logs from CloudWatch.
- **Access Permission Validator**: Create a Lambda function to validate IAM permissions.
- **Incident Response Automation**: Create a Lambda function to automate security responses.

#### 4.2. Assign IAM Roles
- Assign necessary IAM roles to each Lambda function to provide the required permissions.

#### 4.3. Configure CloudWatch and SNS
- Set up CloudWatch metrics and logs to trigger the Lambda functions.
- Configure SNS to send notifications based on Lambda function outputs.

### **5. Test the Environment**

#### 5.1. Test SSH Access
- Access the Bastion Host via SSH using the generated key pair to ensure secure access.

#### 5.2. Verify Lambda Functionality
- Trigger the Lambda functions using CloudWatch logs and metrics to ensure they are functioning as expected.

#### 5.3. Confirm SNS Notifications
- Ensure that SNS sends notifications when security events are detected and processed by the Lambda functions.

### **6. Final Review and Documentation**

#### 6.1. Review Configurations
- Double-check all security group rules, IAM roles, and VPC settings to ensure the environment is secure.

#### 6.2. Document Configuration Details
- Document all configurations, including subnet IP ranges, security group rules, and IAM roles, for future reference and troubleshooting.
