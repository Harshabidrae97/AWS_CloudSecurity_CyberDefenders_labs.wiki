# AWS Bucket - Cloud Security ☁️ 🪣 🔐


## Category
## Cloud Security, Blue team, Incident Response

* Challenge Details

* Welcome, Defender! As an incident responder, we’re granting you access to the AWS account called “Security” as an IAM user. This account contains a copy of the logs during the time period of the incident and has the ability to assume the “Security” role in the target account so you can look around to spot the misconfigurations that allowed for this attack to happen.

> Credentials
>> Your IAM credentials for the Security account:

> Login: https://flaws2-security.signin.aws.amazon.com/console
> Account ID: 322079859186
> Username: Security
> Password: password
> Access Key: AKIAIUFNQ2WCOPTEITJQ
> Secret Key: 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

Environment The credentials above give you access to the Security account, which can assume the role of “security” in the Target account. You also have access to an S3 bucket, named flaws2_logs, in the Security account, that contains the CloudTrail logs recorded during a successful compromise

# Solution
1. What is the full AWS CLI command used to configure credentials?
- aws configure

2. What is the ‘creation’ date of the bucket ‘flaws2-logs’?

```json
aws s3api list-buckets

{
    "Buckets": [
        {
            "Name": "flaws2-logs",
            "CreationDate": "2018-11-19T20:54:31+00:00"
        }
    ],
    "Owner": {
        "DisplayName": "scott+flaws2_security",
        "ID": "0ff467deaf461e549934997a2df02d29c8010173b1464262782d522bce63bf46"
    }
}
```
The answer to the question is as below date-time format. 2018-11-19 20:54:31 UTC


What is the name of the first generated event -according to time?
'''json
aws s3 cp s3://flaws2-logs/AWSLogs/653711331788/CloudTrail/us-east-1/2018/11/28/653711331788_CloudTrail_us-east-1_20181128T2235Z_cR9ra7OH1rytWyXY.json.gz . --no-sign-request

cat 653711331788_CloudTrail_us-east-1_20181128T2235Z_cR9ra7OH1rytWyXY.json | jq '.Records[0].eventName'
"AssumeRole"
```

