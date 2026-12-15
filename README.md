# Automating PHP Application Deployment to AWS Elastic Beanstalk with GitHub Actions

## 1. Project Introduction

This project demonstrates how I deployed a PHP web application to AWS Elastic Beanstalk and automated subsequent deployments using GitHub Actions.

The objective was to move from manually deploying application versions to an automated process where every push to the `main` branch triggers a deployment to AWS.

I also implemented GitHub Actions authentication with AWS using OpenID Connect (OIDC), rather than storing permanent AWS access keys in GitHub Secrets.

By the end of the project, I was able to update the application locally, push the changes to GitHub and have the updated version deployed automatically to Elastic Beanstalk.

## 2. Architecture

The deployment process follows this sequence:

![CloudDesk Health Endpoint](screenshots/01-architecture.png)
```

## 3. Technologies and Services

| Technology | Purpose |
|---|---|
| PHP | Application |
| Git | Version control |
| GitHub | Source code repository |
| GitHub Actions | CI/CD automation |
| AWS IAM | Identity and permissions management |
| AWS OIDC | Secure authentication between GitHub and AWS |
| Amazon S3 | Elastic Beanstalk deployment package storage |
| AWS Elastic Beanstalk | Application deployment and environment management |
| Amazon EC2 | Compute infrastructure |

## 4. Prerequisites

Before starting, I had:

- An AWS account.
- A GitHub account.
- A PHP web application.
- Git installed locally.
- An application repository on GitHub.
- Access to AWS IAM and Elastic Beanstalk.

The application repository used for this project:

[Charitize GitHub Repository](https://github.com/ufuomaorieruo/Charitize)

## 5. Step 1 – Prepare the Application and GitHub Repository

I started with the Charitize PHP application.

The application source code and its supporting assets were maintained in a GitHub repository.

The repository was cloned locally to allow me to make changes and manage versions using Git.

```bash
git clone https://github.com/ufuomaorieruo/Charitize.git
cd Charitize
```

I checked that the application files were present and that the repository was connected to the remote GitHub repository.

```bash
git remote -v
git branch
```

The deployment branch used throughout this project was `main`.

**Screenshot 01 – GitHub repository**

![GitHub repository showing application files and main branch](screenshots/02-github-repository.png)

## 6. Step 2 – Create the Elastic Beanstalk Application

I used AWS Elastic Beanstalk to deploy and manage the PHP application.

From the AWS Management Console:

1. Open Elastic Beanstalk.
2. Select Create application.
3. Enter the application name: `yth-charitize`.
4. Select the PHP platform.
5. Configure the environment.
6. Select the EC2 instance configuration.
7. Create the environment.

The environment was created in the `us-east-1` region (N. Virginia).

The environment provisioned the underlying AWS resources required to run the application, including an EC2 instance.

### Environment configuration

| Setting | Value |
|---|---|
| Region | `us-east-1` |
| Application | `yth-charitize` |
| Environment | `Yth-charitize-env` |
| EC2 instance type | `t3.micro` |


## 7. Step 3 – Deploy the Application Manually

Before automating the deployment, I first deployed the application manually.

This allowed me to confirm that the application could run successfully in the Elastic Beanstalk environment before introducing GitHub Actions.

I created an application deployment package, uploaded it through Elastic Beanstalk and deployed it to the environment.

I also tested the deployed application through its environment URL.

The first successful deployment was followed by another application update.

For the second update, I changed the homepage headline to:

`Together for a Better Tomorrow - Version 3`

I packaged the updated application as:

`yth-aws-webapp-v3.zip`

I then created and deployed the Elastic Beanstalk application version labelled `yth-version-3`.

The deployment completed successfully.

This manual deployment established a working baseline before introducing CI/CD automation.

**Screenshot 03 – Successful manual deployment**

![Elastic Beanstalk successful application deployment](screenshots/04-manual-deployment.png)

**Screenshot 04 – Application running in the browser**

![Charitize application running on Elastic Beanstalk](screenshots/05-charitize-live-application.png)

## 8. Step 4 – Configure GitHub OIDC Authentication in AWS

The next task was to allow GitHub Actions to authenticate with AWS.

I chose OpenID Connect (OIDC) instead of creating permanent AWS access keys.

This allows GitHub Actions to request an identity token and exchange it for temporary AWS credentials by assuming an IAM role.

### 8.1 Create the GitHub OIDC identity provider

In the AWS Management Console:

1. Open IAM.
2. Navigate to Identity providers.
3. Select Add provider.
4. Select OpenID Connect.
5. Enter the provider URL:

`https://token.actions.githubusercontent.com`

6. Add the audience:

`sts.amazonaws.com`

7. Create the identity provider.

This established GitHub as an identity provider trusted by AWS.

**Screenshot 05 – GitHub OIDC identity provider**

![AWS IAM GitHub OIDC identity provider configuration](screenshots/06-github-oidc-provider.png)

### 8.2 Create an IAM role for GitHub Actions

I created an IAM role named:

`GitHubActions-ElasticBeanstalk-Deploy`

The role was configured for Web identity federation using the GitHub OIDC provider.

The trust relationship determines which GitHub identity is allowed to assume the role.

I restricted the trust policy to the Charitize repository and its `main` branch.

The trust relationship used the subject claim format issued by GitHub for this repository.

The important point was that the subject claim had to match the actual claim issued by GitHub.

**Screenshot 06 – IAM role and trust relationship**

![IAM role trust relationship for GitHub Actions](screenshots/07-iam-role-trust-policy1.png)

### 8.3 Attach deployment permissions

The IAM role needed permissions to interact with Elastic Beanstalk and its deployment storage.

For this lab, I attached the `AdministratorAccess-AWSElasticBeanstalk` managed policy and created an additional inline S3 policy.

The S3 policy allowed the deployment workflow to perform the required bucket and object operations on the Elastic Beanstalk bucket.

The policy covered actions including:

- `s3:GetObject`
- `s3:GetObjectVersion`
- `s3:CreateBucket`
- `s3:ListBucket`
- `s3:GetBucketLocation`
- `s3:GetBucketAcl`
- `s3:PutObject`

The inline policy was named:

`GitHubActionsElasticBeanstalkS3`

**Note:** The permissions used here were configured for the training lab. A production deployment should use a more restrictive, least-privilege policy.

**Screenshot 07 – IAM role permissions**

![IAM role attached policies and S3 permissions](screenshots/08-iam-role-permissions.png)

## 9. Step 5 – Add the IAM Role ARN to GitHub Secrets

After creating the IAM role, I copied its ARN.

I then opened the Charitize repository on GitHub.

From the repository:

1. Open Settings.
2. Select Secrets and variables.
3. Select Actions.
4. Select New repository secret.
5. Enter the secret name:

`AWS_ROLE_TO_ASSUME`

6. Paste the IAM role ARN as the secret value.
7. Save the secret.

This allowed the GitHub Actions workflow to reference the role without hardcoding its ARN in the workflow file.

**Screenshot 08 – GitHub repository secret**

![GitHub Actions repository secret configuration](screenshots/09-github-actions-secret.png)

## 10. Step 6 – Create the GitHub Actions Workflow

With the AWS environment and authentication configured, I created the GitHub Actions workflow.

Inside the repository, I created the following directory structure:

```text
Charitize/
└── .github/
    └── workflows/
        └── deploy.yml
```

The workflow file was named `deploy.yml`.

### 10.1 Configure the workflow trigger

The workflow was configured to run whenever changes were pushed to the `main` branch.

It also supported manual execution through `workflow_dispatch`.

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
```

The `id-token: write` permission is important because GitHub Actions needs permission to request an OIDC token.

### 10.2 Configure the deployment job

The workflow runs on an Ubuntu GitHub-hosted runner.

The first step checks out the repository.

```yaml
jobs:
  deploy:
    name: Deploy Application
    runs-on: ubuntu-latest

    steps:
      - name: Checkout GitHub Repository
        uses: actions/checkout@v4
```

### 10.3 Configure AWS authentication

The workflow uses the AWS credentials action to assume the IAM role through OIDC.

```yaml
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          aws-region: us-east-1
```

The workflow retrieves the role ARN from GitHub Secrets and authenticates with AWS.

### 10.4 Verify AWS authentication

Before attempting deployment, I added a step to verify the AWS identity.

```yaml
      - name: Verify AWS Identity
        run: aws sts get-caller-identity
```

This confirms that the workflow successfully obtained AWS credentials and identifies the assumed role.

### 10.5 Deploy to Elastic Beanstalk

The final step uses the Elastic Beanstalk deployment action.

```yaml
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

The version label uses `${{ github.sha }}`, which associates each deployment with the commit that triggered it.

The workflow waits for the deployment to complete.


## 11. Step 7 – Commit and Push the Workflow

After creating the workflow, I committed it to the GitHub repository.

```bash
git add .github/workflows/deploy.yml
git commit -m "add AWS Elastic Beanstalk deployment workflow"
git push origin main
```

Pushing the workflow file to `main` triggered GitHub Actions.

I opened the Actions tab in GitHub to monitor the workflow execution.

**Screenshot 10 – First GitHub Actions workflow run**

![GitHub Actions deployment workflow execution](screenshots/11-first-workflow-run.png)

## 12. Step 8 – Troubleshoot the OIDC Authentication Failure

The first workflow execution did not complete successfully.

The AWS credentials step returned the following error:

```text
Could not assume role with OIDC:
Not authorized to perform sts:AssumeRoleWithWebIdentity
```

This indicated that GitHub Actions was unable to assume the IAM role.

Rather than changing permissions randomly, I investigated the OIDC identity claims being issued by GitHub.

### 12.1 Inspect the OIDC claims

I temporarily added a diagnostic step to the workflow to inspect selected token claims.

I deliberately printed only the relevant claims and not the complete token.

The diagnostic output showed that the subject (`sub`) claim contained the repository owner ID and repository ID.

The claim was:

```text
repo:ufuomaorieruo@280374505/Charitize@1496954715:ref:refs/heads/main
```

However, my original IAM trust policy expected the older subject format:

```text
repo:ufuomaorieruo/Charitize:ref:refs/heads/main
```

The two values did not match.

### 12.2 Correct the IAM trust policy

I updated the IAM role trust relationship to match the exact subject claim issued by GitHub.

This ensured that AWS could validate the GitHub Actions identity against the configured trust policy.

After saving the corrected trust relationship, I reran the workflow.

The AWS credentials step succeeded, followed by the identity verification and Elastic Beanstalk deployment steps.

### 12.3 Remove the temporary diagnostic step

After resolving the issue, I removed the temporary OIDC diagnostic step from the workflow.

The final workflow retained the normal authentication, identity verification and deployment steps.


## 13. Step 9 – Test Automated Deployment with an Application Change

A successful workflow run alone was not enough to prove that the pipeline worked as intended.

I needed to confirm that a normal application change would automatically trigger another deployment.

I updated the homepage headline from:

`Together for a Better Tomorrow - Version 3`

to:

`Together for a Better Tomorrow - Version 4 - Automatically Deployed!`

I saved the change and committed it.

```bash
git add .
git commit -m "update to version-4"
git push origin main
```

### 13.1 Resolve a Git push rejection

My first push was rejected because the remote GitHub repository contained commits that were not present in my local repository.

Git returned:

```text
! [rejected] main -> main (fetch first)
```

I did not force-push because that could overwrite remote changes.

Instead, I fetched the latest remote changes:

```bash
git fetch origin
```

Then I rebased my local commit onto the latest remote `main` branch:

```bash
git rebase origin/main
```

The rebase completed successfully.

I pushed the changes again:

```bash
git push origin main
```

This time, the push succeeded.

### 13.2 Verify the automatic deployment

The push triggered GitHub Actions automatically.

I opened the Actions tab and confirmed that the deployment workflow ran successfully.

All workflow steps completed successfully, including AWS authentication and Elastic Beanstalk deployment.

Finally, I opened the live Charitize application URL and confirmed that the homepage displayed the updated Version 4 headline.

This verified the complete automated deployment process.


**Screenshot 14 – Version 4 visible on the live application**

![Charitize live website showing Version 4 headline](screenshots/15-version-4-live.png)

## 14. Step 10 – Final Workflow Cleanup

After confirming that the application deployed successfully, I removed the temporary OIDC diagnostic code.

I committed and pushed the workflow cleanup.

```bash
git add .github/workflows/deploy.yml
git commit -m "remove temporary OIDC debugging step"
git push origin main
```

This triggered one final workflow execution.

The final run completed successfully.

The repository was left with the normal deployment workflow and without the temporary debugging step.

## 15. Final Result

The project successfully demonstrated an automated deployment pipeline for a PHP application hosted on AWS Elastic Beanstalk.

The final process works as follows:

1. I make a change to the application locally.
2. I commit and push the change to GitHub's `main` branch.
3. GitHub Actions automatically starts the workflow.
4. GitHub authenticates with AWS through OIDC.
5. AWS IAM validates the trust relationship and grants temporary credentials.
6. The workflow verifies the AWS identity.
7. The application is deployed to Elastic Beanstalk.
8. I verify the updated application through its live URL.

The Version 4 application update confirmed that the pipeline was working as expected.

## 16. Challenges and Lessons Learned

### OIDC authentication is dependent on the trust relationship

The initial authentication failure taught me that creating an OIDC provider and IAM role is not enough. The subject claim issued by GitHub must match the condition in the AWS trust policy.

### Diagnose before changing permissions

Inspecting the actual OIDC claims helped me identify the mismatch instead of repeatedly changing IAM permissions without understanding the cause.

### Git synchronization matters

A push can fail when the remote repository has commits that are missing locally. Fetching and rebasing allowed me to integrate the remote changes without overwriting them.

### A successful workflow should be verified against the application

A green GitHub Actions run is useful, but checking the live website confirmed that the intended application change was actually deployed.

## 17. Security Considerations and Future Improvements

This was a practical training project. There are areas I would improve before using the same setup in a production environment:

- Replace broad Elastic Beanstalk permissions with a carefully scoped least-privilege IAM policy.
- Restrict S3 access to only the resources and operations required by the deployment.
- Add automated application tests before deployment.
- Add deployment notifications.
- Consider environment protection rules and approval requirements.
- Add a rollback strategy for unsuccessful releases.

## 18. Project Information

| Item | Details |
|---|---|
| Project | Charitize |
| Cloud provider | AWS |
| Deployment service | Elastic Beanstalk |
| Automation | GitHub Actions |
| Authentication | GitHub OIDC |
| Region | `us-east-1` |
| Repository branch | `main` |
| Status | Completed and tested |

**GitHub Repository:**  
https://github.com/ufuomaorieruo/Charitize

**Live Application:**  
http://yth-charitize-env.eba-5ah2hycn.us-east-1.elasticbeanstalk.com

---

*This project was completed as part of my practical Cloud and DevOps learning journey, with a focus on AWS deployment automation, identity federation and CI/CD troubleshooting.*