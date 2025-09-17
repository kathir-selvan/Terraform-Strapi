# Strapi CMS Terraform Deployment

This project deploys **Strapi v4** on AWS EC2 using Terraform and an install script.

## 🚀 Deployment Steps

1. Generate an AWS key pair:
   ```sh
   aws ec2 create-key-pair --key-name strapi-key --query "KeyMaterial" --output text > strapi-key.pem
