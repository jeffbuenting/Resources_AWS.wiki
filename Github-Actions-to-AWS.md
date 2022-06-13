Allows Github to push / configure AWS resources

### Required Steps
1. add Secret to your repo (must be in each repo that will be pushing to an AWS Lambda Function)
   * Secret is from AWS IAM
2. Update IAM Role
   * Role that allows Github repo to access the lambda function
   * Permissions
     * Needs to have the arn for the function added to the resource 
   * Trust Relationship
     * add the repo path to the token.actions.githubusercontent.com:sub section.
  

### Lambda

AWS expects you to manually copy a zip file to your Lambda function whenever the code is update.  These are steps to configure a github action workflow to automatically zip and push the code to the function whenever the main branch is updated.

https://blog.jakoblind.no/aws-lambda-github-actions/

#### Credentials
https://github.com/marketplace/actions/configure-aws-credentials-action-for-github-actions
https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services
https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc.html

##### Troubleshooting Credentials
  - Incorrect token audience : this needs to be sts.amazonaws.com.  if using the Github Configure AWS Credentials

  - Not authorized to perform sts:AssumeRoleWithWebIdentity : This error can occur for multiple reasons:
      The cloud administrator has not configured the project to use OIDC with GitLab.
      The role is restricted from being run on the branch or tag (Note: the orgname and repo name are case sesitive)




