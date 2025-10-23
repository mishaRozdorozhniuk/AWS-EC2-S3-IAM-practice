# 🚀 AWS EC2, S3 & IAM Tutorial

A comprehensive step-by-step guide for AWS EC2 and S3 services with practical exercises.

## 📋 Table of Contents

- [Prerequisites](#prerequisites)
- [Task 1: EC2 Instance Management](#task-1-ec2-instance-management)
  - [Step 1: Login to AWS Console](#step-1-login-to-aws-console)
  - [Step 2: Create EC2 Instance](#step-2-create-ec2-instance)
  - [Step 3: Set Up Key Pair](#step-3-set-up-key-pair)
  - [Step 4: Configure Instance](#step-4-configure-instance)
  - [Step 5: Verify Instance Creation](#step-5-verify-instance-creation)
  - [Step 6: Connect via SSH](#step-6-connect-via-ssh)
  - [Step 7: Terminate Instance](#step-7-terminate-instance)
- [Task 2: S3 Bucket Management](#task-2-s3-bucket-management)
  - [Step 1: Create S3 Bucket](#step-1-create-s3-bucket)
  - [Step 2: Upload Test File](#step-2-upload-test-file)
  - [Step 3: Create IAM Policy](#step-3-create-iam-policy)
  - [Step 4: Create IAM User](#step-4-create-iam-user)
  - [Step 5: Test User Access](#step-5-test-user-access)
  - [Step 6: Cleanup Resources](#step-6-cleanup-resources)
- [Additional S3 Features](#additional-s3-features)
- [Summary](#summary)

## Task 1: EC2 Instance Management

### Step 1: Login to AWS Console

First, navigate to the AWS Management Console and sign in with your credentials.

![AWS Console Login](img/login-to-aws-console-1.png)

### Step 2: Create EC2 Instance

1. Navigate to the EC2 service in the AWS Console
2. Click on "Launch Instance" to create a new instance

![EC2 Service](img/ec2-service-2.png)

### Step 3: Set Up Key Pair

1. Choose or create a new key pair for SSH access
2. Download the private key file (.pem) and store it securely
3. Set appropriate permissions on the key file

![Key Pair Setup](img/set-key-pair-4.png)

### Step 4: Configure Instance

1. Select Ubuntu as the operating system
2. Choose t2.micro instance type (eligible for free tier)
3. Configure security groups to allow SSH access
4. Enable public IP assignment

![Instance Configuration](img/set-up-instance-3.png)

### Step 5: Verify Instance Creation

After launching, verify that your instance is running and has a public IP address.

![Instance Created](img/check-instance-created-5.png)

### Step 6: Connect via SSH

1. Use the downloaded key pair to connect to your instance
2. Test the connection to ensure everything works properly

```bash
ssh -i "your-key.pem" ubuntu@your-instance-public-ip
```

![SSH Connection](img/check-shh-7.png)

### Step 7: Terminate Instance

Once you've completed testing, terminate the instance to avoid unnecessary charges.

![Terminate Instance](img/terminate-instance-6.png)

---

## Task 2: S3 Bucket Management

### Step 1: Create S3 Bucket

1. Navigate to the S3 service in the AWS Console
2. Create a new bucket with a unique name
3. Configure bucket settings and permissions

![Create S3 Bucket](img/s3-create-bucket-1.png)

4. Verify that the bucket was created successfully

![S3 Success](img/s3-success-created-2.png)

### Step 2: Upload Test File

1. Upload a test file to your newly created bucket
2. Verify the upload was successful

![Upload Test Content](img/s3-upload-test-content-3.png)

### Step 3: Create IAM Policy

1. Navigate to IAM service
2. Create a custom policy that allows access only to your specific S3 bucket
3. Define the policy JSON with appropriate permissions

![Create IAM Policy](img/s3-go-to-IAM-create-custom-policy-4.png)

![Policy Configuration](img/s3-create-policy-9.png)

### Step 4: Create IAM User

1. Create a new IAM user
2. Attach the custom policy to the user
3. Generate access keys for programmatic access

![Create IAM User](img/s3-create-user-step-1.png)

![User Permissions](img/s3-set-permissios-user-creare-2.png)

![User Created Successfully](img/s3-user-successfuly-created.png)

### Step 5: Test User Access

1. Sign in with the new user credentials
2. Verify that the user can only access the specific S3 bucket
3. Test downloading the uploaded file

![User Sign In](img/success-show-user-signin-new.png)

![Successful Sign In](img/successfuly-signin-after-new-user.png)

![User S3 Access](img/show-new-user-access-to-s3.png)

### Step 6: Cleanup Resources

1. Remove the test user
2. Delete the custom policy
3. Delete the S3 bucket and its contents

![Remove Test User](img/remove-test-user.png)

![Delete Bucket](img/delete-bucket.png)

---

## Additional S3 Features

### Bucket Configuration

Configure additional settings for your S3 bucket:

![S3 Setup Rules](img/s3-setup-rules.png)

### Access Control Examples

Examples of access restrictions for new users:

![Access Restriction Example](img/example-of-lack-of-access-for-a-new-user.png)

### Owner Configuration

Review and configure bucket ownership settings:

![Review Owner Settings](img/s3-review-owner-create.png)

### Success Confirmation

Additional S3 configuration options and success confirmations are available in the AWS console.

---

## Summary

This tutorial covered:

### ✅ EC2 Management

- Creating and configuring EC2 instances
- Setting up SSH access
- Instance lifecycle management
- Cost optimization through proper termination

### ✅ S3 & IAM Management

- S3 bucket creation and configuration
- Custom IAM policy creation
- User access management
- Security best practices

### 🔑 Key Takeaways

- Always use least-privilege access principles
- Clean up resources to avoid unexpected charges
- Test access controls thoroughly
- Document your configurations for future reference


_This tutorial demonstrates fundamental AWS services and security practices. Always follow AWS security guidelines and best practices in production environments._
