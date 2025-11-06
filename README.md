# AWS EBS Snapshot Cleanup Lambda

This AWS Lambda function automatically identifies and deletes stale EBS snapshots to optimize storage costs. It safely removes snapshots that are no longer associated with active EC2 instances or whose source volumes no longer exist.

## Features

- Identifies and removes stale EBS snapshots
- Supports both running and stopped EC2 instances
- Includes dry-run mode for safe testing
- Configurable retention period
- Detailed CloudWatch logging

## How It Works
<img width="1024" height="1536" alt="1ba9f86b-a5ba-4c3c-9ff2-ebfec72a400e" src="https://github.com/user-attachments/assets/de58699c-7912-47cc-987a-b6b4473081db" />

The Lambda function:
1. Fetches all EBS snapshots owned by the account
2. Lists all active EC2 instances (both running and stopped)
3. For each snapshot:
   - Checks if the source volume exists
   - Verifies if the volume is attached to any active instance
   - Deletes the snapshot if it's stale

## Prerequisites

- AWS Account with necessary permissions
- Python 3.x
- boto3 library
- IAM role with appropriate permissions

## Required IAM Permissions

The Lambda function needs these permissions:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "ec2:DescribeSnapshots",
                "ec2:DescribeVolumes",
                "ec2:DescribeInstances",
                "ec2:DeleteSnapshot"
            ],
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": [
                "logs:CreateLogGroup",
                "logs:CreateLogStream",
                "logs:PutLogEvents"
            ],
            "Resource": "arn:aws:logs:*:*:*"
        }
    ]
}
```

## Configuration

The function uses these environment variables:

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| DRY_RUN | When true, only logs what would be deleted | true | No |
| RETENTION_DAYS | Keep snapshots newer than this many days | 30 | No |

## Deployment

1. Create a new Lambda function:
   ```bash
   zip function.zip test.py
   aws lambda create-function \
     --function-name ebs-snapshot-cleanup \
     --runtime python3.9 \
     --handler test.lambda_handler \
     --role arn:aws:iam::YOUR_ACCOUNT_ID:role/YOUR_ROLE_NAME \
     --zip-file fileb://function.zip
   ```

2. Update an existing function:
   ```bash
   zip function.zip test.py
   aws lambda update-function-code \
     --function-name ebs-snapshot-cleanup \
     --zip-file fileb://function.zip
   ```

## Schedule Execution

To run the cleanup daily, create an EventBridge (CloudWatch Events) rule:

```bash
aws events put-rule \
  --name daily-snapshot-cleanup \
  --schedule-expression "rate(1 day)"

aws events put-targets \
  --rule daily-snapshot-cleanup \
  --targets "Id"="1","Arn"="arn:aws:lambda:REGION:ACCOUNT_ID:function:ebs-snapshot-cleanup"
```

## Local Testing

1. Install dependencies:
   ```bash
   pip install boto3
   ```

2. Configure AWS credentials:
   ```bash
   aws configure
   ```

3. Set environment variables:
   ```powershell
   # PowerShell
   $env:DRY_RUN = 'true'
   $env:RETENTION_DAYS = '30'
   ```

4. Run the script:
   ```bash
   python test.py
   ```

## Safety Features

1. **Dry Run Mode**: 
   - Enabled by default
   - Logs what would be deleted without making changes
   - Set `DRY_RUN=false` to enable actual deletions

2. **Retention Period**:
   - Keeps snapshots newer than the specified days
   - Configurable via `RETENTION_DAYS` environment variable
   - Default: 30 days

3. **Active Instance Protection**:
   - Never deletes snapshots of volumes attached to running/stopped instances
   - Includes proper error handling and logging

## Monitoring

- Check CloudWatch Logs for execution details
- Each run logs:
  - Number of snapshots examined
  - Number of snapshots eligible for deletion
  - Deletion success/failure counts
  - Any errors encountered

## Best Practices

1. Always start with `DRY_RUN=true`
2. Review logs before enabling actual deletions
3. Set appropriate retention period
4. Monitor the first few runs closely
5. Consider running during off-peak hours

## Troubleshooting

Common issues and solutions:

1. **Permission Errors**:
   - Verify IAM role permissions
   - Check CloudWatch Logs for specific error messages

2. **Timeout Issues**:
   - Increase Lambda timeout if you have many snapshots
   - Consider implementing pagination

3. **No Snapshots Deleted**:
   - Verify `DRY_RUN` is set to false
   - Check retention period setting
   - Review CloudWatch Logs for eligibility checks

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

MIT License - Feel free to use and modify as needed.

## Author


Created: November 6, 2025
