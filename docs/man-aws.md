# AWS CLI

Unified tool to manage AWS services from the command line.

## Common Use Cases

- Execute AWS API commands without using the web console
- Automate AWS resource management and deployment
- Query and filter AWS resources with JMESPath
- Manage multiple AWS profiles and regions
- Configure credentials and output formatting

## Essential Flags

- `--profile <string>` - Use a specific AWS credentials profile from your configuration
- `--region <string>` - Specify the AWS region, overrides environment settings
- `--output <format>` - Set output format: `json`, `text`, `table`, `yaml`, or `yaml-stream`
- `--query <string>` - Filter response data using JMESPath syntax
- `--debug` - Enable debug logging for troubleshooting API calls
- `--endpoint-url <string>` - Override the default service URL (useful for local testing)
- `--no-paginate` - Disable automatic pagination, retrieve only the first page
- `--no-verify-ssl` - Skip SSL certificate verification (use cautiously)
- `--color <string>` - Control color output: `on`, `off`, or `auto`
- `--no-cli-pager` - Disable pager for output display

## Practical Examples

```bash
# List all S3 buckets in JSON format
aws s3 ls --output json

# Query EC2 instances in a specific region
aws ec2 describe-instances --region us-west-2 --output table

# Get instance IDs using JMESPath filtering
aws ec2 describe-instances --query 'Reservations[0].Instances[0].InstanceId'

# Use a specific AWS profile
aws s3 ls --profile production

# Get help for a specific service
aws ec2 help

# Enable debug logging for API calls
aws sts get-caller-identity --debug
```

## Important Notes

- Commands require a service and subcommand: `aws <command> <subcommand> [parameters]`
- Optional parameters appear in square brackets in help text
- Use `aws help topics` to see available help topics
- Credentials can be configured via profiles, environment variables, or IAM roles
- AWS CLI V2 uses the output format specified by `--output` flag (default: json)
- Binary data format can be configured with `--cli-binary-format` (base64 or raw-in-base64-out)
- Use `--no-cli-auto-prompt` to disable automatic parameter prompting
