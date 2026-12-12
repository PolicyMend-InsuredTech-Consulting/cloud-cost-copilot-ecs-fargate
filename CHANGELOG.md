# Changelog

## 1.1.0

New optional `environment` variable for extra `COPILOT_*` container settings.

Fixed: the `connect` output now uses `AWS-StartPortForwardingSession`. Current Session Manager agents refuse
`AWS-StartPortForwardingSessionToRemoteHost` to `localhost` ("Forwarding to IP address 127.0.0.1 is forbidden"),
so the 1.0.0 tunnel closed on the first request.

Fixed: the task role can now record interactive ECS Exec sessions in the task's log group. In 1.0.0 the agent
logged `AccessDenied` on `logs:CreateLogStream` for every `aws ecs execute-command` session.

Changed: `bedrock_model_id` now defaults to Amazon Nova 2 Lite (`us.amazon.nova-2-lite-v1:0`), which needs no
Marketplace subscription and works for accounts billed by AWS India. To keep Claude, set
`bedrock_model_id = "us.anthropic.claude-opus-5-5"`. Outside the US, use `global.amazon.nova-2-lite-v1:0`.

Docs: `cpu_architecture = "ARM64"` needs an ARM64 image; Cloud Cost Copilot 1.0.0 is x86-64 only.

## 1.0.0

First release: Cloud Cost Copilot 1.0 as a single AWS Fargate task, with IAM roles, CloudWatch logs, an optional
VPC without a NAT gateway, Session Manager port-forward access and an optional API token from SSM.
