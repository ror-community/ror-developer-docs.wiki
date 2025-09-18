![alt](url)![alt](url)## Infrastructure overview
ROR infrastructure is hosted in AWS. Services that ROR uses include:
- [Fargate](https://aws.amazon.com/fargate) for hosting containerized apps (ror-api, generate-id, ror-reconciler) 
- [EC2 Elastic load balancing](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html) for handling traffic to apps hosted in Fargate (ror-api, generate-id, ror-reconciler) 
- [Elasticsearch](https://aws.amazon.com/opensearch-service) for ROR data storage, retrieval and search
- [Cloudfront](https://aws.amazon.com/cloudfront) for handling traffic to apps/sites hosted in S3 (ror-app, ror-site, leo-form)
- [Lambda](https://aws.amazon.com/pm/lambda) functions for altering/redirecting some requests to ror-app and ror-site and for forwarding logs to Datadog
- [S3](https://aws.amazon.com/s3) for hosting JS apps (ror-app, leo-forms) and static site (ror-site) and for storing ROR record JSON files as  part of the data deployment process
- [Route53](https://aws.amazon.com/route53/) for DNS and some domain registration
- [API Gateway](https://aws.amazon.com/apigateway/) for caching API requests

## Infrastructure architecture
![ROR architecture diagram](https://github.com/ror-community/ror-developer-docs/blob/main/2023-11-01-ror-architecture.drawio.png)
<img width="1131" height="737" alt="2025-09-18-ror-architecture drawio" src="https://github.com/user-attachments/assets/576eaed5-f492-4e1b-9e98-423e6b6c7b6a" />


[Draw IO file](https://drive.google.com/file/d/1yiICCunzzyMq9ToFCm5hNKo0aWXtiDaW/view?usp=drive_link)

![](https://drive.google.com/file/d/17JxVoT4XkeYqgqjW8yyKkNBYq_e5UVdp/view)

## Infrastructure provisioning & management
- Infrastructure is provisioned and managed using [Terraform](https://www.terraform.io)
- Terraform code is located in [new-deployment (https://github.com/ror-community/new-deployment). Most code uses the [Terraform AWS provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) to interact with the AWS CLI. 
- Terraform code is deployed via [Terraform Cloud](https://app.terraform.io/session). 
- Projects in Terraform Cloud are connected to directories in new-deployment and configured to automatically run plan on pull requests and apply on merges.

## Developer tips & best practices
- Always push changes to a branch and open a pull request against master. Pushing directly to main will trigger a Terraform apply.
- All infrastructure should have dev, staging, and production instances.
- DO NOT INCLUDE sensitive info such as credentials in any Terraform files! Secrets and other environment variables are stored in Terraform Cloud variables. For containerized app, these are added to .env files on deployment.
- Each developer needs their own account to access Terraform Cloud. Contact tech lead to get an account.




