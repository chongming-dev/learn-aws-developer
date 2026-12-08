# Introduction to AWS Developer Learning Plan

## AWS Account Setup

1. Enable MFA for all accounts
2. Do not use root account
3. Use IAM user for the lessons
4. Create a group for learning and grant following permissions to the group

    ```json
    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "iam:*",
                    "cloudwatch:*",
                    "apigateway:*",
                    "s3:*",
                    "lambda:*",
                    "cloudformation:*",
                    "dynamodb:*",
                    "ecr:*",
                    "ssmmessages:*"
                ],
                "Resource": "*"
            },
            {
                "Effect": "Allow",
                "Action": [
                    "signin:AuthorizeOAuth2Access",
                    "signin:CreateOAuth2Token"
                ],
                "Resource": "arn:aws:signin:*:*:oauth2/public-client/*"
            }
        ]
    }
    ```
5. Add the IAM user to the group

## Development Tools

1. Install Node.js and Python
2. Verify to confirm installation
    ```bash
    node --version
    npm --version
    python --version
    pip --version
    ```
    On macOS and Linux, use python3 and pip3 if the python or pip command is not found.
3. Install AWS CDK
    ```bash
    npm install -g aws-cdk
    cdk --version
    ```
4. Install AWS CLI
5. Verify AWS CLI and login
    ```bash
    aws --version
    aws login
    aws sts get-caller-identity
    ```