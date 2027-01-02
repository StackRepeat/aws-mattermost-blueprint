# Mattermost endpoint handoff

Use the [standalone demo](../README.md#run-without-the-platform) for testing.
The following describes the URL handoff and its history. Every Stack Repeat
AWS Workspace requires Secure Foundation v1, which does not admit this
Blueprint or its public ingress configuration.

## Standalone readiness check

The public application URL is Terraform output `endpoint`, a non-sensitive
string such as `https://dexample.cloudfront.net`. No secret is included in it.

Terraform writes the non-sensitive URL into the ignored local file
`terraform/.stackrepeat-endpoint` with permissions `0600`. The post hook reads
that file, so it does not need access to the management-account Terraform backend
while running with workload-account AWS credentials. Terraform recreates the
file in each fresh executor workspace and removes it on destroy.

The blueprint post hook verifies `/api/v4/system/ping` over HTTPS. Nginx is enabled
only after the administrator and private demo team have been created, so this
check does not succeed against an uninitialized public signup screen. Destroy
skips the check entirely.

After the hook succeeds, read the URL with
`terraform -chdir=terraform output -raw endpoint` from the repository root.
Keep Terraform state and any generated credentials private.

## Historical Runtime support

Blueprint v0.1.2 included the local URL handoff and supported Terraform
1.15.8. Earlier Blueprint v0.1.0 required a newer Terraform version and its
hook attempted to read backend state. AWS Platform v2.3.58 added support for
reporting a declared HTTPS endpoint after a successful post hook. Both the
executor and Runtime had to support the handoff. Older deployments could
display an AWS Console fallback.

Endpoint reporting only determines which URL a successful deployment can
display. It grants no permission to deploy a Blueprint. Publishing a release
or upgrading an installation cannot make this public demo eligible for a
Workspace.
