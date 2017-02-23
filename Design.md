## Features

* Notifications when backups fail
* Digest e-mail (weekly/biweekly/monthly) for backup summary per client
* Plot stats over time (day/week/month)
   * Uploaded files/bytes
   * Backup counts
   * Total usage over time? See also [BucketSizeBytes metric](http://serverfault.com/a/710080) in CloudWatch.

## Install

* Run CloudFormation:
   * Verify SES domain (or create one via Route53?)
   * Create IAM Policies (see bottom)
   * Create IAM User
   * Create IAM Role
   * Create S3 Bucket
   * Create Lambda Function
   * Add SES email receiving rule (defaults to the active rule set)
* Using an IAM user that can X run install script

## Flow

* Create a client in the app
   * Create DynamoDB record for client
      * `clientId` numeric ID (example: 123456) as primary key
      * `clientKey` hex hash (example: af6c3e) used in e-mail to identify source
      * `accessKeyId` null initially. AWS access key ID associated with this user
   * Optionally generate access key/secret in console to be used by a client to send e-mail and update `accessKeyId` in DynamoDB record for client
* E-mail sent from clients to `${emailPrefix}+${clientId}.${clientKey}@${sesDomain}`
   * `emailPrefix` default: "backup-console"
   * `sesDomain` example: "ses.andremekkawi.com"
* Lambda (request/response) queries dynamodb table to verify `clientId` and `clientKey`
* E-mail body placed into S3 bucket
* Lambda (event) processes e-mail
   * Download e-mail content from S3 using message ID in e-mail headers
   * Extract data points from HTML body:
      * Success or error
      * Date and time
      * Files uploaded (possible?)
      * Bytes uploaded
   * Create DynamoDB record for backup
   * Increment (conditional update) DynamoDB record for daily (weekly/monthly ?) totals
   
## IAM Policies

### `arn:aws:iam::${acctId}:policy/${prefix || "backup-console"}-ses-sendemail-policy`

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "ses:SendRawEmail",
            "Resource": "arn:aws:ses:${region}:${acctId}:identity/${sesDomain}",
            "Condition": {
                "ForAllValues:StringLike": {
                    "ses:Recipients": [
                        "${prefix || "backup-console"}+*@${sesDomain}"
                    ]
                }
            }
        }
    ]
}
```

### `arn:aws:iam::${acctId}:policy/${prefix || "backup-console"}-lambda-policy`

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "logs:CreateLogGroup",
            "Resource": "arn:aws:logs:${region}:${acctId}:/aws/lambda/${prefix || "backup-console"}-lambda-function"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": [
                "arn:aws:logs:${region}:${acctId}:log-group:/aws/lambda/${prefix || "backup-console"}-lambda-function:*"
            ]
        }
    ]
}
```

## S3 Bucket Policy

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Effect": "Allow",
			"Principal": {
				"Service": "ses.amazonaws.com"
			},
			"Action": "s3:PutObject",
			"Resource": "arn:aws:s3:::${s3BucketName}/email-messages/*",
			"Condition": {
				"StringEquals": {
					"aws:Referer": "${accId}"
				}
			}
		}
	]
}
```

## Lambda Function Policy

```
{
    "Version": "2012-10-17",
    "Id": "default",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "ses.amazonaws.com"
            },
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:${region}:${acctId}:function:${prefix || "backup-console"}-lambda-function",
            "Condition": {
                "StringEquals": {
                    "AWS:SourceAccount": "${acctId}"
                }
            }
        },
        {
            "Effect": "Allow",
            "Principal": {
                "Service": "apigateway.amazonaws.com"
            },
            "Action": "lambda:InvokeFunction",
            "Resource": "arn:aws:lambda:${region}:${acctId}:function:${prefix || "backup-console"}-lambda-function",
            "Condition": {
                "ArnLike": {
                    "AWS:SourceArn": "arn:aws:execute-api:${region}:${acctId}:TODO"
                }
            }
        }
    ]
}
```