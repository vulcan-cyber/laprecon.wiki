### Required permissions

Account must assigned with the following policy:
```json
[
        {
            "Effect": "Allow",
            "Action": [
                "ecr:BatchGetImage",
                "ecr:DescribeRepositories",
                "ecr:ListImages",
                "ecr:GetDownloadUrlForLayer"
            ],
            "Resource": "arn:aws:ecr:*:AWS_ACCOUNT_ID:repository/*"
        },
        {
            "Effect": "Allow",
            "Action": "ecr:GetAuthorizationToken",
            "Resource": "*"
        }
]
```

### Configurations

Read and follow the steps of [AWS configuration](https://github.com/vulcan-cyber/laprecon/wiki/Configurations#aws).
