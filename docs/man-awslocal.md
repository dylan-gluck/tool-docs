# awslocal - LocalStack AWS CLI Wrapper

**Purpose**: A convenience wrapper around the AWS CLI that automatically routes commands to LocalStack, a local AWS cloud emulator, instead of connecting to AWS.

## Common Use Cases

- Testing AWS applications locally without incurring costs
- Development and integration testing against AWS services
- Debugging CloudFormation templates and infrastructure code
- Testing IAM policies and permissions in isolation
- Rapid iteration on serverless functions and APIs

## Essential Flags

| Flag | Purpose |
|------|---------|
| `--help` | Display help information and available commands |
| `--version` | Show awslocal version |
| `--region` | Specify AWS region (default: us-east-1) |
| `--profile` | Use specific AWS profile configuration |
| `--endpoint-url` | Override LocalStack endpoint (default: http://localhost:4566) |
| `--debug` | Enable debug logging for API calls |

## Practical Examples

**List S3 buckets in LocalStack**:
```bash
awslocal s3 ls
```

**Create an S3 bucket**:
```bash
awslocal s3 mb s3://my-local-bucket
```

**Deploy a CloudFormation stack**:
```bash
awslocal cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml
```

**Create a Lambda function**:
```bash
awslocal lambda create-function \
  --function-name my-function \
  --runtime python3.9 \
  --role arn:aws:iam::000000000000:role/lambda-role \
  --handler index.handler \
  --zip-file fileb://function.zip
```

**List EC2 instances**:
```bash
awslocal ec2 describe-instances
```

**Create an SQS queue**:
```bash
awslocal sqs create-queue --queue-name my-queue
```

## Important Notes

- Requires LocalStack to be running (typically via Docker: `docker run -p 4566:4566 localstack/localstack`)
- Uses fake AWS account ID `000000000000` by default
- All data is ephemeral unless LocalStack persistence is configured
- Supports the full AWS CLI command syntax and flags
- Environment variable `AWS_ENDPOINT_URL_S3` and service-specific variants can override default endpoint
- Compatible with existing AWS CLI configurations and credentials

## Getting Started

Ensure LocalStack is running first:
```bash
docker run -d -p 4566:4566 localstack/localstack
```

Then use awslocal exactly like the standard AWS CLI, but all requests go to your local instance instead of AWS.
