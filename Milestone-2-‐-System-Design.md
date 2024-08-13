# System Design Diagram
[System Design Diagram](https://drive.google.com/file/d/1h_69BSzMgg5_uKnCzagvu3VWtMQwqEkI/view?usp=sharing)

![Diagram](https://drive.google.com/file/d/1h_69BSzMgg5_uKnCzagvu3VWtMQwqEkI/view)

## **System Deployment Plan**

The deployment plan is an outline for setting up the cloud security automation using AWS. It covers creating and configuring the AWS resources like EC2 Instances, Lambda functions, VPC configurations, security groups, and networking setup.

### **1. Create the VPC and Subnets**

#### 1.1. Create a Virtual Private Cloud 
- Create a new VPC.
- Configure the CIDR block.

#### 1.2. Create Subnets
- **Public Subnet**:
  - Associate with an Availability Zone.
  - Set the CIDR block.
- **Private Subnet**:
  - Associate with a different Availability Zone.
  - Set the CIDR block.

#### 1.3. Attach an Internet Gateway
- Create and attach an Internet Gateway to the VPC for public subnet access.

#### 1.4. Configure a NAT Gateway
- Create a NAT Gateway in the Public Subnet to allow outbound traffic from the Private Subnet.
- Associate the NAT Gateway with the appropriate route table.

### **2. Configure Security Groups**

#### 2.1. Lambda Security Group
- Set **Inbound Rules** and *Outbound Rules**

#### 2.2. Security Management Server Group
- Create a security group 
- **Inbound Rules**: Allow SSH (port 22) traffic only from trusted IP addresses.
- **Outbound Rules**: Allow all outbound traffic.

#### 2.3. Bastion Host Security Group
- Create a security group for the Bastion Host in the Public Subnet.

### **3. Deploy EC2 Instances**

#### 3.1. Deploy Bastion Host
- Create an EC2 instance in the Public Subnet.
- Attach the **Bastion Host Security Group**.

#### 3.2. Deploy Security Management Server
- Create an EC2 instance in the Private Subnet.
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

#### 5.2. Verify Lambda Functionality
- Trigger the Lambda functions using CloudWatch logs and metrics to ensure they are functioning as expected.

#### 5.3. Confirm SNS Notifications
- Ensure that SNS sends notifications when security events are detected and processed by the Lambda functions.

