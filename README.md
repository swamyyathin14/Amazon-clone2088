# Amazon Clone — DevOps Assignment

## 1. Project Overview

This project demonstrates an AWS-based deployment of a React Amazon Clone application using Docker, Terraform, GitHub Actions, Docker Hub, and Amazon CloudWatch.

The application is packaged as a Docker image, published to Docker Hub, and deployed to an EC2 instance through GitHub Actions. An Application Load Balancer (ALB) provides the public entry point.

## 2. Architecture

```text
Developer → GitHub → GitHub Actions
                       |
                PR Validation
                Trivy Scanning
                Docker Build
                       |
                   Docker Hub
                       |
                Staging Deployment
                       |
              Production Approval
                       |
               Production Deploy
                       |
                  Amazon EC2
                 Docker + Nginx
                       |
              Application Load Balancer
                       |
                    Browser

EC2 Metrics and Logs → CloudWatch
ALB Access Logs → Amazon S3
Terraform State → Amazon S3
```

### AWS Resources

- VPC with public and private subnets.
- Security groups.
- Ubuntu EC2 application instance.
- Application Load Balancer and target group.
- PostgreSQL RDS database in private networking.
- S3 backend for Terraform remote state.

**Note:** RDS is provisioned but the current React frontend is not connected to it.

## 3. Technology Stack

| Area | Technology |
|---|---|
| Frontend | React |
| Web Server | Nginx |
| Containerization | Docker |
| Infrastructure as Code | Terraform |
| Cloud | AWS |
| Compute | Amazon EC2 |
| Load Balancing | Application Load Balancer |
| Database | Amazon RDS PostgreSQL |
| Image Registry | Docker Hub |
| CI/CD | GitHub Actions |
| Vulnerability Scanning | Trivy |
| Monitoring and Logging | Amazon CloudWatch |
| Access Logs | Amazon S3 |

## 4. Dockerization

The application uses a multi-stage Dockerfile. The first stage builds the React application, and the second stage serves it using Nginx.

```dockerfile
FROM node:alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install --force
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

Build and run:

```bash
docker build -t amazon-clone .
docker run -d --name amazon-app -p 80:80 amazon-clone
curl -I http://localhost
docker ps
```

Docker Hub image:

```text
swamy2088/amazon-clone:latest
```

## 5. Terraform Infrastructure

Terraform configuration is maintained in the `terraform/` directory.

| File | Purpose |
|---|---|
| provider.tf | AWS provider and backend |
| main.tf | Main configuration |
| variables.tf | Input variables |
| outputs.tf | Infrastructure outputs |
| vpc.tf | VPC and subnet configuration |
| security_groups.tf | Network access rules |
| ec2.tf | EC2 instance |
| rds.tf | PostgreSQL RDS |
| alb.tf | Application Load Balancer |

Terraform commands:

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
terraform apply
terraform output
```

### Remote State

Terraform state is stored in Amazon S3.

- Bucket: `8byte-terraform-state-350681871644-ap-south-1`
- Key: `8byte-project/terraform.tfstate`
- Region: `ap-south-1`

Terraform state files, passwords and private keys must not be committed to Git.

## 6. CI/CD Pipeline

GitHub Actions automates pull-request validation, Docker image building, publishing and deployment.

### Pull Request Validation

The workflow:

1. Checks out the repository.
2. Installs Node.js dependencies.
3. Runs the configured npm test command.
4. Builds the React application.

Note: The configured test command uses `--passWithNoTests`, so a passing workflow does not prove that a complete unit/integration test suite exists.

### Build and Push

On pushes to the `main` branch:

1. Checks out source code.
2. Installs dependencies.
3. Runs Trivy filesystem scanning.
4. Builds the Docker image.
5. Runs Trivy image scanning.
6. Logs in to Docker Hub using GitHub secrets.
7. Pushes the versioned image and `latest` tag.
8. Uploads scan reports as workflow artifacts.

Trivy currently uses `exit-code: '0'`, meaning findings are reported but do not fail the build.

### Staging and Production Deployment

The deployment workflow:

1. Deploys the Docker image to staging.
2. Waits for production environment approval.
3. Deploys to production after approval.
4. Connects to EC2 using SSH.
5. Pulls the latest Docker image.
6. Replaces the running container.
7. Starts the new container with CloudWatch logging enabled.

Production deployment is protected by a GitHub Environment reviewer rule.

**Important:** Staging and production currently use the same EC2 instance. They are separate deployment stages, not separate infrastructure environments.

### Failure Email Notification

A failure-notification job sends an email through Gmail SMTP when staging or production deployment fails.

Repository secrets used:

- `EMAIL_USER`
- `EMAIL_PASS`

Notification recipient:

`swamyyathinnarasimha@gmail.com`

The notification job is skipped when both deployment jobs succeed. The failure-email path has not yet been verified using an actual failed deployment.

### GitHub Repository Secrets

Configure secrets under:

**Settings → Secrets and variables → Actions**

- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_KEY`
- `DOCKER_USERNAME`
- `DOCKER_PASSWORD`
- `EMAIL_USER`
- `EMAIL_PASS`

Never commit passwords, tokens or private SSH keys to GitHub.

## 7. Monitoring and Logging

Amazon CloudWatch is used for infrastructure metrics and application/system logs.

### Dashboard 1: 8Byte-EC2-Monitoring

- EC2 CPU utilization.
- EC2 memory utilization.
- EC2 disk utilization.

### Dashboard 2: 8Byte-Application-Monitoring

- ALB request count.
- ALB target 5XX response count.
- ALB target response time.
- RDS CPU utilization.
- RDS free storage space.
- RDS database connections.

### Application Logs

Docker uses the `awslogs` logging driver to send Nginx logs to CloudWatch.

- Log group: `/8byte/amazon-clone`
- Region: `ap-south-1`
- Retention: 7 days
- Application stream: `amazon-app`

### System Logs

CloudWatch Agent collects system logs, including `/var/log/syslog`.

Log stream:

`ec2-system-logs`

### ALB Access Logs

ALB access logging is enabled with log files delivered to the following S3 bucket:

`8byte-alb-access-logs-350681871644`

The `AWSLogs` folder was verified in the bucket.

## 8. Security and Cost Optimization

### Implemented Security

- RDS deployed in private networking.
- Security groups control network access.
- SSH uses key-based authentication.
- GitHub secrets store deployment credentials.
- Trivy scans source files and Docker images.
- CloudWatch log retention is limited to 7 days.
- Terraform state is stored remotely in S3.
- Production deployment requires GitHub environment approval.

### Cost Optimization

- Small EC2 instance used for the lab deployment.
- No NAT Gateway provisioned, avoiding its hourly and data-processing charges.
- CloudWatch log retention limited to 7 days.
- Short RDS backup retention configured for the lab.
- Lab resources can be stopped or removed when no longer needed, after evaluation requirements are met.

### Further Production Improvements

- Configure HTTPS using an ACM certificate on the ALB.
- Use separate staging and production infrastructure.
- Restrict SSH access to controlled sources.
- Enable S3 versioning and state locking where supported.
- Enable RDS deletion protection and final snapshots.
- Configure Trivy to block builds for agreed vulnerability severity levels.
- Use AWS Secrets Manager for database credentials.

## 9. Validation Performed

- Terraform validation and infrastructure provisioning completed.
- Docker image built and pushed to Docker Hub.
- Container deployed on EC2.
- Local HTTP check returned a successful response.
- Application access through ALB verified.
- GitHub Actions build and publishing workflows executed.
- Pull-request validation workflow added.
- Staging deployment completed successfully.
- Production approval completed.
- Production deployment completed successfully.
- CloudWatch application and system logs verified.
- EC2 and application monitoring dashboards created.
- ALB access logging enabled and S3 log folder verified.

## 10. Known Limitations

- React frontend is not integrated with the provisioned RDS database.
- Staging and production currently use the same EC2 instance.
- ALB uses HTTP; HTTPS is not configured.
- A complete unit/integration test suite has not been verified.
- Trivy findings are reported but do not currently block builds.
- Gmail failure notification is configured, but the failure path has not been tested.
- ALB access logs are stored in S3, not CloudWatch.

## 11. Application URL

http://8byte-devops-alb-1143018200.ap-south-1.elb.amazonaws.com

## 12. Conclusion

This project demonstrates an end-to-end DevOps workflow for a containerized React application using Terraform for infrastructure provisioning, Docker for containerization, GitHub Actions for CI/CD, Trivy for vulnerability scanning, Docker Hub for image storage, AWS EC2 and ALB for application hosting, and CloudWatch for monitoring and logging.

The deployment pipeline includes staging deployment and approval-gated production deployment, providing an automated workflow from source code to application deployment.
