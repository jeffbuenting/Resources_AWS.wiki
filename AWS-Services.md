Links and information about specific AWS Services

# AWS IAM

IAM Policy Evaluation Logic: [https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

# AWS Lambda
https://aws.amazon.com/premiumsupport/knowledge-center/lambda-import-module-error-python/

Lambda layers
  * build layer on a windows desktop: https://wahlnetwork.com/2020/07/28/how-to-create-aws-lambda-layers-for-python/
  * step by step   
    * set the PYTHONUSERBASE variable to a temporary location   
      * ``` $env:PYTHONUSERBASE = "\temp" ```   
    * install python package to user location   
      * ``` pip install --user structlog ```   
    * files will be installed in this directory  
      * c:\temp\Python210\site-packages   
    * move all content from site-packages to the c:\temp\python directory   
  * zip this folder   
  * publish layer via aws cli   



# AWS Secrets Manager

Working with Secrets using Python: https://docs.aws.amazon.com/code-samples/latest/catalog/code-catalog-python-example_code-secretsmanager.html

# AWS SES

## Contact Lists (and Subscriptions)

Managing lists is only done via the aws cli.

https://docs.aws.amazon.com/ses/latest/dg/sending-email-list-management.html