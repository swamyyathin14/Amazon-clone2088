# Challenges Faced and Resolutions
## Amazon Clone — DevOps Assignment

### 1. EC2 SSH Connection Issue

**Challenge:**  
The EC2 instance was created without an associated SSH key pair, which initially prevented SSH access.

**Resolution:**  
Generated the corresponding public key from the existing private key and added it to the EC2 instance's `authorized_keys` file. Verified SSH connectivity using the private key.

### 2. Docker Image Build and Deployment

**Challenge:**  
The React application needed to be packaged and deployed consistently on the AWS EC2 instance.

**Resolution:**  
Created a multi-stage Dockerfile using Node.js for the React build and Nginx for serving the production application. Built the Docker image and published it to Docker Hub.

### 3. Automated EC2 Deployment

**Challenge:**  
Automating application deployment from GitHub Actions to an EC2 instance required secure remote access and Docker commands.

**Resolution:**  
Configured GitHub repository secrets for EC2 host, username and SSH private key. Used an SSH deployment action to pull the Docker image, replace the existing container and start the updated application.

### 4. Production Deployment Approval

**Challenge:**  
The assignment required a manual approval process before production deployment.

**Resolution:**  
Configured GitHub Environments for staging and production. Added a required reviewer to the production environment and connected the production deployment job to that environment.

### 5. CloudWatch Application Logging

**Challenge:**  
Application logs from the Docker container needed to be available centrally for troubleshooting.

**Resolution:**  
Configured the Docker `awslogs` logging driver and provided the required IAM permissions. Application logs were successfully delivered to the `/8byte/amazon-clone` CloudWatch log group.

### 6. EC2 Memory and Disk Monitoring

**Challenge:**  
Default EC2 monitoring did not provide the required memory and disk utilization metrics.

**Resolution:**  
Installed and configured the Amazon CloudWatch Agent to collect memory and disk metrics. Added these metrics to the EC2 monitoring dashboard.

### 7. System Log Collection

**Challenge:**  
System logs needed to be available centrally along with application logs.

**Resolution:**  
Configured the CloudWatch Agent to collect system logs, including `/var/log/syslog`, and verified the `ec2-system-logs` stream in CloudWatch Logs.

### 8. ALB Access Logging

**Challenge:**  
Application Load Balancer access logs needed an S3 destination and appropriate permissions.

**Resolution:**  
Created an S3 bucket, configured the bucket policy to allow Elastic Load Balancing log delivery, and enabled ALB access logging. Verified that the `AWSLogs` folder appeared in the bucket.

### 9. Terraform State Management

**Challenge:**  
Terraform state needed to be stored remotely instead of relying only on a local state file.

**Resolution:**  
Configured an Amazon S3 backend for remote state storage, allowing infrastructure state to be maintained in a centralized location.

### 10. Failure Email Notifications

**Challenge:**  
The deployment workflow needed to notify the project owner when staging or production deployment failed.

**Resolution:**  
Configured a failure-notification job in GitHub Actions using Gmail SMTP and GitHub repository secrets for email credentials.

### 11. Final Outcome

The project successfully demonstrates:

- AWS infrastructure provisioning using Terraform.
- Docker-based application containerization.
- Docker image publishing through Docker Hub.
- Automated CI/CD using GitHub Actions.
- Staging and approval-gated production deployment.
- EC2, ALB and RDS monitoring using CloudWatch.
- Centralized application and system logs.
- ALB access-log delivery to Amazon S3.
- Failure email notification configuration.

### Conclusion

The challenges encountered during implementation provided practical experience in troubleshooting AWS infrastructure, configuring secure deployments, automating CI/CD pipelines, and implementing monitoring and logging for a cloud-hosted application.
