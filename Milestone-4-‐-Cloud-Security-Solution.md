# Project Documentation: Cloud Security Automation

## Introduction
This page includes a documentation and overview of my entire Cloud Security Automation Project. The project has focused on implementing security measures in a cloud environment using AWS services like Lambda, SNS, EC2, VPCs, and more to send automated login status notifications  to an administrator's email. This page covers the deployment of the process, including the final implementation and any challenges faced. 

### Project Goal
The goal of this project is to create a secure and automated system that monitors and alerts administrators about login attempts in real-time, enhancing security within the cloud environment. By leveraging AWS services, the project aims to demonstrate cloud security automation.


## Background From Previous Milestones
### System Deployment Diagram from Milestone 2
<img width="513" alt="System Diagram" src="https://github.com/user-attachments/assets/132d59a5-4c58-4857-93cd-46f9904e5ce6">

### Actions Covered in Milestone 3
* VPC Creation
* NAT Gateway Configuration
* Security Groups
* EC2 Instances 
* Key Transfer 
* Original Lambda Function
* Testing and Validation (SSH Access, Connectivity Ping, SNS Test)

## Milestone 4 Documentation
### Transferring Instances and Resources to a New AWS Account
Due to permission limitations on my AWS Learner Lab account, I had to transfer all existing implementations from Milestone 3 to a new basic account. This took care of these restrictions, allowing me to create new Lambda functions and IAM roles. The steps taken in this process included:
* Creating a VPC in my new account
* Recreating the Subnets
* Launching new EC2 Instances (Bastion Host and Private Server)
* Recreating Internet Gateway
* Recreating NAT Gateway
* Reconfiguring Security Groups
* Reattaching Elastic IPs
* Reconfiguring Routing Tables
* Retesting Connectivity

### Setting Up Lambda Functions
At first, I decided to create a single Lambda function called ProcessLoginAttempt that notified the administrator via email whenever a login was attempted (successful or unsuccessful). 


    
    print("Username:", username)
    print("Timestamp:", timestamp)

    # Construct the message
    message = f"Login Attempt Detected:\n\nUsername: {username}\nTime: {timestamp}"

    print("Message to be sent:", message)

    # Publish to SNS
    try:
        response = sns.publish(
            TopicArn=os.environ['SNS_TOPIC_ARN'],
            Subject="Login Attempt Notification",
            Message=message
        )
        print("SNS publish response:", response)
    except Exception as e:
        print("Error sending SNS message:", e)

    return {
        'statusCode': 200,
        'body': json.dumps('Notification sent successfully!')
    }

Using AWS IAM, I created a role with permissions including AmazonSNSFullAccess and AWSLambdaRole. This allowed the function to connect with the SNS to send the emails.

### Code Explanation

- **sns_client.publish**: This line is responsible for sending a notification message to the SNS topic. The message contains details about the login attempt, including whether it was successful or not.
- **Payload Structure**: The payload passed to the Lambda function includes the `username`, `timestamp`, and `status` of the login attempt. This information is used to construct the notification message.
- **Error Handling**: The `try-catch` block ensures that if there's an issue invoking the Lambda function or publishing to SNS, the error is caught and logged, preventing the application from crashing.

### Testing Lambda Functions
To ensure the Lambda functions were working correctly, I tested them by simulating login attempts. I manually triggered the functions with different payloads representing successful and failed login attempts. This allowed me to verify that the correct notifications were being sent to the SNS topic.


### Updating Lambda Functions
It made more sense to create two separate lambda functions: One that was used for successful logins, and one for unsuccessful logins. To do this, I created ProcessLoginSuccess and ProcessLoginFailure. These sent messages specific to the attempt, and were configured using the same IAM role as discussed earlier. 

* `ProcessLoginSuccess`

`

    # Define the SNS topic ARN
    sns_topic_arn = (MyARN)

    # Create the message
    message = f"Login attempt successful for user: {username} at {timestamp}"

    # Publish the message to SNS
    sns_client.publish(
        TopicArn=sns_topic_arn,
        Message=message,
        Subject="Successful Login Notification"
    )

    return {
        'statusCode': 200,
        'body': json.dumps('Notification sent successfully')
    }
`
* `ProcessLoginFailure`

`

    # Define the SNS topic ARN
    sns_topic_arn = (MyARN)

    # Create the message
    message = f"Login attempt failed for user: {username} at {timestamp}"

    # Publish the message to SNS
    sns_client.publish(
        TopicArn=sns_topic_arn,
        Message=message,
        Subject="Failed Login Notification"
    )

    return {
        'statusCode': 200,
        'body': json.dumps('Notification sent successfully')
    }
`
### SNS Configuration
1. **Create SNS Topic**:
   - Created an SNS topic named `LoginAttemptNotifications` to manage notifications.

### Email Subscription to SNS Topic
After creating the SNS topic `LoginAttemptNotifications`, I subscribed an email address to the topic to receive notifications. This involved:
1. Navigating to the SNS console and selecting the `LoginAttemptNotifications` topic.
2. Adding a subscription with the protocol set to `Email` and entering the administrator’s email address.
3. Confirming the subscription by clicking the confirmation link sent to the email address.

### Testing SNS Notifications
Once the email subscription was confirmed, I tested the SNS notifications by triggering the Lambda functions. I verified that the email notifications were received promptly after each login attempt, indicating that the SNS configuration was successful.

2. **Configure Lambda to Publish to SNS**:
   - Integrated the Lambda functions with SNS to ensure that notifications are sent upon login attempts.

### Rate Limiting Implementation
1. **Enable and Configure `mod_ratelimit` in Apache**:
   - Enabled rate limiting to control the rate of incoming requests, preventing brute-force attacks.

### Testing Rate Limiting
To ensure that the rate limiting was functioning correctly, I conducted several tests:
1. **Simulated Brute-Force Attacks**: I simulated multiple rapid login attempts using a script to see if the rate limiting would effectively throttle the requests.
2. **Log Monitoring**: I monitored the Apache logs to confirm that requests exceeding the rate limit were being denied or delayed.
3. **User Experience Testing**: I ensured that legitimate users were still able to log in without noticeable delays or issues, verifying that the rate limiting was not overly aggressive.

These tests confirmed that the rate limiting was working as intended, providing an additional layer of security against brute-force attacks.


## HTML and PHP Code

### 1. `login.html`

This is the HTML file for the login page that interacts with the `login2.php` script.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login 2 - Example Organization</title>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        body {
            background-color: #f8f9fa;
            font-family: Arial, sans-serif;
        }
        .login-container {
            max-width: 400px;
            margin: auto;
            padding: 20px;
            background-color: #ffffff;
            border-radius: 10px;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
            text-align: center;
        }
        .login-container h2 {
            margin-bottom: 20px;
        }
        .login-container img {
            width: 100px;
            margin-bottom: 20px;
        }
        .login-container .btn {
            background-color: #007bff;
            color: white;
        }
        .login-container .btn:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>
    <div class="login-container">
        <img src="computer.jpg" alt="Company Logo">
        <h2>Example Organization Login 2</h2>
        <form action="login2.php" method="POST">
            <div class="mb-3">
                <label for="username" class="form-label">Username</label>
                <input type="text" class="form-control" id="username" name="username" required>
            </div>
            <div class="mb-3">
                <label for="password" class="form-label">Password</label>
                <input type="password" class="form-control" id="password" name="password" required>
            </div>
            <button type="submit" class="btn btn-primary w-100">Login</button>
        </form>
    </div>
<script>
    document.querySelector('form').addEventListener('submit', function(e) {
        var username = document.getElementById('username').value;
        var password = document.getElementById('password').value;

        if (username === '' || password === '') {
            e.preventDefault();
            alert('Please fill out both fields.');
        }
    });
</script>

</body>
</html>

```

### PHP Script
This PHP Script interacts with my Login.html to execute my Lambda functions and redirect the user to the correct page 

```php
<?php
error_reporting(E_ALL);
ini_set('display_errors', 1);

require 'vendor/autoload.php';

use Aws\Lambda\LambdaClient;
use Aws\Exception\AwsException;

// Retrieve form data
$username = isset($_POST['username']) ? $_POST['username'] : 'Unknown';
$password = isset($_POST['password']) ? $_POST['password'] : '';
$timestamp = time();

// Valid credentials for validation
$valid_username = 'admin';
$valid_password = 'password123';

try {
    // Instantiate the Lambda client
    $lambdaClient = new LambdaClient([
        'region' => 'us-east-1', 
        'version' => 'latest',
        'suppress_php_deprecation_warning' => true, 
    ]);

    // Check if the credentials are correct
    if ($username === $valid_username && $password === $valid_password) {
        // Prepare payload for successful login
        $payload = [
            'username' => $username,
            'timestamp' => date('Y-m-d H:i:s', $timestamp),
            'status' => 'success'
        ];

        // Invoke the Lambda function for successful login
        $result = $lambdaClient->invoke([
            'FunctionName' => 'ProcessLoginSuccess',
            'InvocationType' => 'Event',
            'Payload' => json_encode($payload),
        ]);

        // Redirect to success page
        header("Location: success2.html");
        exit();
    } else {
        // Prepare payload for failed login
        $payload = [
            'username' => $username,
            'timestamp' => date('Y-m-d H:i:s', $timestamp),
            'status' => 'failure'
        ];

        // Invoke the Lambda function for failed login
        $result = $lambdaClient->invoke([
            'FunctionName' => 'ProcessLoginFailure', 
            'InvocationType' => 'Event',
            'Payload' => json_encode($payload),
        ]);

        // Redirect to failure page
        header("Location: failure2.html");
        exit();
    }

} catch (AwsException $e) {
    echo "Error invoking Lambda function: " . $e->getMessage();
    // Optional: Log this error or handle it further
}
?>

```


### **2. `success2.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Success</title>
</head>
<body>
    <h1>Login Successful</h1>
    <p>Welcome, you have successfully logged in.</p>
</body>
</html>

```


### **3. `failure2.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Login Failed</title>
</head>
<body>
    <h1>Login Failed</h1>
    <p>Invalid username or password. Please try again.</p>
</body>
</html>

```


### Screenshot of Login Form
<img width="1374" alt="Screen Shot 2024-08-24 at 7 51 12 PM" src="https://github.com/user-attachments/assets/842b7c43-a419-4414-8a9c-fa36dd84ea5c">

### Screenshot of Redirection after Successful Login
<img width="1380" alt="Screen Shot 2024-08-24 at 7 49 51 PM" src="https://github.com/user-attachments/assets/df4663f2-3f17-411c-ba55-6af52f219394">

### Screenshot of Redirection after Failed Login
<img width="1378" alt="Screen Shot 2024-08-24 at 7 50 52 PM" src="https://github.com/user-attachments/assets/4dec7e5d-93c3-44a1-85fe-2ab4f1efa9df">

### Screenshot of Successful Login Notification Email
<img width="1303" alt="Screen Shot 2024-08-25 at 4 32 15 PM" src="https://github.com/user-attachments/assets/4c1def50-f172-44d8-88b1-f86fcd427488">

### Screenshot of Failed Login Notification Email
<img width="1292" alt="Screen Shot 2024-08-25 at 4 32 54 PM" src="https://github.com/user-attachments/assets/13c0358e-f032-487d-a8fe-3ef472ed36db">


## Final Reflection
This project got me familiar with some important AWS basics and allowed me to practice them hands-on. Even with its ups and downs, it began to show me the power and capabilities of AWS and I am excited to explore it more in the future

### Future Enhancements
Looking ahead, I plan to explore additional security features such as implementing HTTPS to secure data in transit and adding two-factor authentication (2FA) to further enhance the login process. These enhancements would add more layers of security and further protect the system from unauthorized access.

## Citations and References
View The Full Reference Section in the `References` tab.

- AWS Lambda Documentation: [https://docs.aws.amazon.com/lambda/latest/dg/welcome.html](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- AWS SNS Documentation: [https://docs.aws.amazon.com/sns/latest/dg/welcome.html](https://docs.aws.amazon.com/sns/latest/dg/welcome.html)
- Apache Rate Limiting Module: [https://httpd.apache.org/docs/2.4/mod/mod_ratelimit.html](https://httpd.apache.org/docs/2.4/mod/mod_ratelimit.html)
- Bootstrap Documentation: [https://getbootstrap.com/](https://getbootstrap.com/)
- Composer: [https://getcomposer.org/](https://getcomposer.org/)

