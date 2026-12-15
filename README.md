# Automating PHP Application Deployment to AWS Elastic Beanstalk with GitHub Actions

## 1. Project Overview

This project demonstrates how to automate the deployment of a PHP application to AWS Elastic Beanstalk using GitHub Actions.

The project started with a manual deployment through the AWS Management Console. I then configured GitHub Actions to deploy application updates automatically whenever changes were pushed to the `main` branch.

For authentication, I used OpenID Connect (OIDC) to allow GitHub Actions to assume an IAM role in AWS and obtain temporary credentials. This eliminated the need to store permanent AWS access keys in GitHub.

### Project objectives

- Deploy a PHP application to AWS Elastic Beanstalk.
- Understand the manual application deployment process.
- Configure GitHub as an OIDC identity provider in AWS.
- Create an IAM role that GitHub Actions can assume.
- Configure the required deployment permissions.
- Automate application deployment using GitHub Actions.
- Verify that changes pushed to GitHub are reflected in the live application.

## 2. Architecture

The architecture below illustrates how the application moves from a developer's local environment through GitHub Actions to AWS Elastic Beanstalk.

![Charitize CI/CD Architecture](screenshots/charitize-cicd-architecture.png)

### How the architecture works

1. The developer makes changes to the PHP application and pushes them to GitHub.
2. A push to the `main` branch triggers the GitHub Actions workflow.
3. GitHub Actions requests an OIDC token to establish its identity with AWS.
4. AWS validates the identity and allows the workflow to assume the configured IAM role.
5. GitHub Actions uses the temporary AWS credentials to deploy the application to Elastic Beanstalk. The deployment process uses Amazon S3 to store the application version bundle.
6. Elastic Beanstalk deploys the updated application to the EC2 instance running the PHP application.

The updated application is then available through the existing Elastic Beanstalk environment URL.

## 3. Technologies and Services Used

| Technology / Service | Purpose |
|---|---|
| PHP | Application development |
| Git and GitHub | Source code management |
| GitHub Actions | Deployment automation |
| AWS Elastic Beanstalk | Application deployment and environment management |
| Amazon EC2 | Runs the PHP application |
| Amazon S3 | Stores Elastic Beanstalk application versions |
| AWS IAM | Identity and access management |
| OpenID Connect (OIDC) | Secure authentication between GitHub Actions and AWS |
| AWS Security Token Service (STS) | Provides temporary AWS credentials |

## 4. Prerequisites

Before starting, the following were required:

- An AWS account.
- A GitHub account.
- A PHP application.
- An existing GitHub repository.
- An AWS Elastic Beanstalk application and environment.
- Access to AWS IAM and Elastic Beanstalk.
- Git installed locally.

### Project details

| Configuration | Value |
|---|---|
| GitHub repository | `ufuomaorieruo/Charitize` |
| GitHub branch | `main` |
| AWS Region | `us-east-1` |
| Elastic Beanstalk application | `yth-charitize` |
| Elastic Beanstalk environment | `Yth-charitize-env` |
| IAM role | `GitHubActions-ElasticBeanstalk-Deploy` |

## 5. AWS Elastic Beanstalk Setup and Manual Deployment

Before automating deployment, I first created the Elastic Beanstalk application and environment in AWS.

### 5.1 Create the Elastic Beanstalk application

In the AWS Management Console:

1. Open Elastic Beanstalk.
2. Select Applications.
3. Create a new application.
4. Enter the application name: `yth-charitize`.
5. Configure the environment for the PHP application.
6. Complete the environment creation process.

The environment was created with the name `Yth-charitize-env`.


### 5.2 Verify the environment

After creating the environment, I checked its status and confirmed that it was running.

![Elastic Beanstalk environment overview](screenshots/03-elastic-beanstalk-environment.png)

*The Elastic Beanstalk environment and its operational status.*

### 5.3 Perform the initial manual deployment

I uploaded the PHP application to Elastic Beanstalk through the AWS Management Console.

After the deployment completed, I checked the application version and accessed the environment URL to verify that the application was running.


This initial deployment established that the application could run successfully in the AWS environment before introducing automation.

## 6. Configure AWS OIDC and IAM

The next stage was to configure secure authentication between GitHub Actions and AWS.

Instead of storing permanent AWS access keys in GitHub, I used OpenID Connect (OIDC).

The authentication process works as follows:

1. GitHub Actions requests an OIDC token.
2. AWS validates the token against the registered GitHub identity provider.
3. AWS checks the IAM role's trust relationship.
4. If the conditions are satisfied, AWS allows GitHub Actions to assume the role.
5. The workflow receives temporary AWS credentials.

### 6.1 Create the GitHub OIDC identity provider

In AWS:

1. Open IAM.
2. Select Identity providers.
3. Click Add provider.
4. Select OpenID Connect.
5. Enter the following details:

| Field | Value |
|---|---|
| Provider type | OpenID Connect |
| Provider URL | `https://token.actions.githubusercontent.com` |
| Audience | `sts.amazonaws.com` |

6. Add the provider.


![GitHub OIDC identity provider](screenshots/05-github-oidc-provider.png)

*The GitHub OIDC identity provider registered in AWS IAM.*

### 6.2 Create the IAM role

Next, I created an IAM role that GitHub Actions would use when authenticating with AWS.

The configuration was:

- Trusted entity type: Web identity.
- Identity provider: `token.actions.githubusercontent.com`.
- Audience: `sts.amazonaws.com`.
- Role name: `GitHubActions-ElasticBeanstalk-Deploy`.

### 6.3 Configure the trust relationship

The trust relationship determines which external identity is allowed to assume the IAM role.

I configured the trust policy to restrict access to my Charitize GitHub repository and its `main` branch.

During the initial workflow execution, authentication failed because the subject claim issued by GitHub did not match the subject condition in my original trust policy.

I investigated the OIDC claims and identified that GitHub was using an immutable subject format containing the repository owner's ID and repository ID.

I updated the trust policy to match the actual subject claim issued by GitHub.

This resolved the authentication failure.

![IAM role and trust relationship](screenshots/06-iam-role-trust-relationship.png)

*The IAM role and its GitHub OIDC trust relationship.*

### 6.4 Attach IAM permissions

Creating the trust relationship allows GitHub Actions to assume the role, but it does not automatically grant permission to deploy the application.

I attached the following permissions:

- `AdministratorAccess-AWSElasticBeanstalk` – provides Elastic Beanstalk management permissions for this lab.
- `GitHubActionsElasticBeanstalkS3` – an inline policy granting the required access to the Elastic Beanstalk S3 bucket.

The S3 policy included permissions such as:

- `s3:PutObject`
- `s3:GetObject`
- `s3:GetObjectVersion`
- `s3:ListBucket`
- `s3:GetBucketLocation`
- `s3:GetBucketAcl`
- `s3:CreateBucket`


![IAM role permissions](screenshots/07-iam-role-permissions.png)

*The managed and inline policies attached to the GitHub Actions IAM role.*

**Security consideration:** The managed Elastic Beanstalk policy used here is broad. For a production environment, I would replace it with a custom least-privilege policy restricted to the resources and actions required by the deployment.

## 7. Configure GitHub Repository Secrets

After configuring the IAM role, I moved to GitHub to provide the workflow with the IAM role ARN.

In the Charitize repository:

1. Open Settings.
2. Select Secrets and variables.
3. Select Actions.
4. Click New repository secret.
5. Enter the following:

| Field | Value |
|---|---|
| Name | `AWS_ROLE_TO_ASSUME` |
| Secret | The IAM role ARN |

6. Save the secret.

The workflow references this secret when configuring AWS credentials.

No permanent AWS access keys were created or stored in GitHub.


![GitHub repository secret](screenshots/08-github-repository-secret.png)

*The repository secret configured for the IAM role ARN. The secret value is not displayed.*

## 8. Create the GitHub Actions Workflow

With AWS authentication and permissions configured, I created the GitHub Actions workflow.

The workflow file is located at:

`.github/workflows/deploy.yml`

GitHub automatically detects workflow files stored in this directory.

### 8.1 Configure the deployment workflow

The workflow was configured to:

- Run whenever changes are pushed to the `main` branch.
- Support manual execution through `workflow_dispatch`.
- Request an OIDC token.
- Authenticate with AWS using the configured IAM role.
- Verify the AWS identity.
- Deploy the application to the existing Elastic Beanstalk environment.

### 8.2 Workflow configuration

The final workflow configuration was:

```yaml
name: Deploy Charitize to AWS Elastic Beanstalk

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    name: Deploy Application
    runs-on: ubuntu-latest

    steps:
      - name: Checkout GitHub Repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: us-east-1

      - name: Verify AWS Identity
        run: aws sts get-caller-identity

      - name: Deploy to Elastic Beanstalk
        uses: aws-actions/aws-elasticbeanstalk-deploy@v1
        with:
          aws-region: us-east-1
          application-name: yth-charitize
          environment-name: Yth-charitize-env
          version-label: ${{ github.sha }}
          create-application-if-not-exists: false
          create-environment-if-not-exists: false
          wait-for-deployment: true
          wait-for-environment-recovery: true
```

### Understanding the important workflow settings

**`on`**

Defines when the workflow runs. In this project, a push to `main` triggers deployment. The workflow can also be started manually.

**`permissions`**

The `id-token: write` permission allows GitHub Actions to request an OIDC token. `contents: read` allows the workflow to check out the repository.

**`Configure AWS Credentials`**

Uses the IAM role ARN stored in the `AWS_ROLE_TO_ASSUME` repository secret to authenticate with AWS through OIDC.

**`Verify AWS Identity`**

Runs `aws sts get-caller-identity` to confirm which AWS identity the workflow is using.

**`Deploy to Elastic Beanstalk`**

Deploys the application to the existing Elastic Beanstalk application and environment. The Git commit SHA is used as the application version label.


![GitHub Actions workflow file](screenshots/09-github-actions-workflow.png)

*The deployment workflow stored in the GitHub repository.*

## 9. Test and Verify Automated Deployment

After creating the workflow, I committed and pushed the changes to GitHub.

```bash
git add .
git commit -m "Add GitHub Actions deployment workflow"
git push origin main
```

The push triggered the GitHub Actions workflow automatically.

### 9.1 Verify the workflow execution

I opened the Actions tab in GitHub and selected the deployment workflow.

The workflow executed the following steps:

| Workflow step | Expected result |
|---|---|
| Checkout GitHub Repository | Success |
| Configure AWS Credentials | Success |
| Verify AWS Identity | Success |
| Deploy to Elastic Beanstalk | Success |


*The GitHub Actions workflow completing successfully.*

### 9.2 Verify the application update

To test the automated deployment, I modified the application homepage to display:

`Together for a Better Tomorrow - Version 4 - Automatically Deployed!`

I committed and pushed the change to the `main` branch.

GitHub Actions automatically started another deployment.

I waited for the workflow to complete and then opened the Elastic Beanstalk environment URL.

The updated Version 4 headline was displayed successfully.


![Charitize Version 4 live application](screenshots/11-version-4-live-application.png)

*The updated Charitize application running on AWS Elastic Beanstalk.*

This confirmed that the application could be updated through GitHub without manually uploading another deployment package through the AWS Console.

## 10. Challenges and Troubleshooting

One of the main challenges during this project was resolving the OIDC authentication failure.

### OIDC authentication failure

The initial GitHub Actions execution failed during AWS credential configuration with:

```text
Could not assume role with OIDC:
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

### Investigation

Rather than changing permissions randomly, I investigated the OIDC claims issued by GitHub.

The actual subject claim contained the repository owner's ID and repository ID, while my original IAM trust policy expected the older subject format.

### Resolution

I updated the IAM role trust policy to match the actual immutable subject claim issued by GitHub.

After updating the trust relationship, I reran the workflow.

AWS authentication succeeded, and the deployment completed successfully.

### Git push rejection

During the Version 4 update, Git rejected my push because the remote repository contained commits that were not in my local branch.

I fetched the remote changes, rebased my local commit onto the updated remote branch, and pushed again.

```bash
git fetch origin
git rebase origin/main
git push origin main
```

The push succeeded and triggered the deployment workflow.

## 11. Lessons Learned

Working on this project helped me understand several important cloud and DevOps concepts:

- Deploying applications manually before introducing automation.
- Managing PHP application deployments with AWS Elastic Beanstalk.
- Understanding the relationship between Elastic Beanstalk, EC2 and S3.
- Configuring OIDC authentication between GitHub Actions and AWS.
- Understanding the difference between an IAM trust policy and an IAM permissions policy.
- Using temporary AWS credentials instead of permanent access keys.
- Investigating authentication failures by examining OIDC claims.
- Configuring GitHub Actions to deploy application changes automatically.
- Troubleshooting Git branch divergence and rejected pushes.
- Verifying deployments through both GitHub Actions and the live application.

## 12. Possible Improvements

The project successfully demonstrates automated deployment, but there are improvements that could make the implementation more production-ready:

- Replace broad IAM permissions with a least-privilege custom policy.
- Introduce automated application tests before deployment.
- Add security and dependency scanning.
- Implement deployment approval for production environments.
- Configure monitoring and alerting.
- Document a rollback procedure for failed deployments.

These are potential future improvements and were not part of the completed implementation.

## 13. Project Repository


**AWS Region:** `us-east-1`

**Deployment platform:** AWS Elastic Beanstalk

**Automation:** GitHub Actions with OIDC authentication

## Conclusion

This project took the Charitize PHP application from a manual deployment process to an automated CI/CD workflow.

The most important part was not simply getting the GitHub Actions workflow to turn green. It was understanding how GitHub authenticates with AWS, how IAM controls access, and how the deployment process updates an application running in the cloud.

By the end of the project, I could push a change to GitHub and have that change deployed automatically to AWS Elastic Beanstalk without manually uploading the application again.