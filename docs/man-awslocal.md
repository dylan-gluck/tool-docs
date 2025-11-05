# awslocal

A unified command-line tool for managing AWS services locally. It functions as a wrapper around the AWS CLI with support for numerous AWS services through local endpoints.

## Common Use Cases

- Execute AWS CLI commands against LocalStack or similar local AWS emulation environments
- Test AWS service integrations locally before deploying to production
- Manage multiple AWS services (S3, DynamoDB, EC2, Lambda, RDS, etc.) locally
- Override endpoint URLs to point to local AWS mock services
- Query and filter command output using JMESPath expressions

## Essential Flags

- `--endpoint-url` - Override command's default URL with a custom endpoint (useful for pointing to local services)
- `--region` - Set the AWS region to use (overrides config/env settings)
- `--profile` - Use a specific credential profile from your credential file
- `--output` - Set output format: `json`, `text`, `table`, `yaml`, or `yaml-stream`
- `--query` - Filter response data using JMESPath query syntax
- `--debug` - Enable debug logging for troubleshooting
- `--no-verify-ssl` - Skip SSL certificate verification (useful for local development)
- `--no-paginate` - Disable automatic pagination (retrieve only first page)
- `--color` - Control color output: `on`, `off`, or `auto`
- `--no-sign-request` - Do not sign requests (credentials will not be loaded)

## Practical Examples

```bash
# List S3 buckets on LocalStack
awslocal s3 ls

# Create DynamoDB table locally
awslocal dynamodb create-table --table-name local-table --key-schema AttributeName=id,KeyType=HASH --attribute-definitions AttributeName=id,AttributeType=S --billing-mode PAY_PER_REQUEST

# Query EC2 instances with JSON output
awslocal ec2 describe-instances --output json

# Filter results using JMESPath
awslocal ec2 describe-instances --query 'Reservations[0].Instances[0].[InstanceId,State.Name]'

# Use custom endpoint for LocalStack
awslocal --endpoint-url http://localhost:4566 s3api list-buckets

# Test with specific region
awslocal --region us-west-2 ec2 describe-regions
```

## Important Notes

- Requires the AWS CLI to be installed; `awslocal` is typically provided by LocalStack
- SSL verification is disabled by default in local development but can be controlled with `--no-verify-ssl`
- Credentials must be configured via AWS config/credentials files or environment variables unless using `--no-sign-request`
- The tool supports all AWS services available in the main AWS CLI documentation
