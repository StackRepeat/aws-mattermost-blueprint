# Mattermost demo · StackRepeat blueprint

[![Blueprint checks](https://github.com/StackRepeat/aws-mattermost-blueprint/actions/workflows/checks.yml/badge.svg)](https://github.com/StackRepeat/aws-mattermost-blueprint/actions/workflows/checks.yml)

Run a small, standalone [Mattermost](https://github.com/mattermost/mattermost)
demo in an isolated AWS account. Terraform and a readiness hook configure a
public HTTPS URL, a demo administrator and a private **StackRepeat Demo** team.
No domain purchase or SSH keys are required.

**This demo cannot run in a Stack Repeat AWS Workspace.** Mandatory Secure
Foundation v1 accepts only the reviewed Sandbox Blueprint. This demo uses
other sources and serves a public application through CloudFront. Its origin
security group uses a prefix list that the policy cannot verify. Catalogue
visibility, Team settings and Runtime upgrades cannot override these checks.

Use [the standalone instructions](#run-without-the-platform) for a test
account approved for public exposure and charges. To see which Workspace
requests are supported, open **Documentation → Workspaces** in the Stack
Repeat console.

## What it creates

```mermaid
flowchart LR
    Browser -->|HTTPS / WebSocket| CloudFront
    CloudFront -->|HTTP + origin token| Nginx
    subgraph EC2[One small EC2 instance]
      Nginx -->|localhost| Mattermost
      Mattermost --> PostgreSQL
      Mattermost --> Disk[Encrypted 30 GiB disk]
      PostgreSQL --> Disk
    end
    SSM[SSM Parameter Store] -->|Bootstrap configuration| EC2
```

- One `t3a.small` (2 vCPU, 2 GiB RAM), Amazon Linux 2023, and 2 GiB swap.
- Mattermost Team Edition and PostgreSQL in pinned official Docker images.
- One public subnet, an internet gateway, and a stable Elastic IP.
- CloudFront's supplied `https://….cloudfront.net` address and certificate.
- Nginx accepts requests from CloudFront with this deployment's origin token.
  Mattermost binds only to localhost; PostgreSQL has no published port. Browser
  traffic uses HTTPS; the CloudFront-to-origin connection uses HTTP.
- An encrypted disk, generated credentials in SSM SecureString, and Session Manager
  access. SSH is closed. No load balancer, NAT gateway, RDS, or paid DNS zone.

CloudFront forwards cookies, authorization, query strings and WebSocket headers;
application caching is disabled. Bootstrap closes public sign-ups before the
first start and opens the proxy only after creating the admin and team.

## Run without the platform

Use a disposable AWS test account authorised for EC2, networking, IAM, SSM
and CloudFront. Check the [cost example](#cost) and agree who will
[remove the demo](#remove-the-demo). Use synthetic data only. The origin
connection uses HTTP and the instance has no backups.

Use Terraform 1.15.8 or a later 1.15 patch, Python 3, the AWS CLI and an
authorised AWS profile. Initial downloads need outbound access to Amazon
Linux repositories, GitHub and Docker Hub. Run from this repository's root.
The example uses US East (N. Virginia). Select an approved Region and check
the caller identity before applying. Keep Terraform state in a protected
location because it contains generated credentials.

```bash
export AWS_REGION=us-east-1
aws sts get-caller-identity
terraform -chdir=terraform init
terraform -chdir=terraform plan
```

Review the proposed resources and charges. If the account, Region and plan
are correct, review the plan shown by `apply` again before confirming.

```bash
terraform -chdir=terraform apply
WORKLOAD_ACTION=create bash api_helpers/post-api-helpers.sh
terraform -chdir=terraform output -raw endpoint
```

Allow roughly **10–20 minutes** for CloudFront, container downloads and
startup. The hook waits for the public API. If it fails, the resources may
still incur charges. See [Troubleshooting](#troubleshooting).

### Open and sign in

1. Use `terraform -chdir=terraform output -raw admin_credentials_parameter`
   to identify the SSM SecureString parameter in the demo account.
2. In the AWS console for the same account and Region, open Systems Manager
   → Parameter Store. Find that parameter, reveal its value privately and use
   the JSON `password` field for the initial administrator password. The parameter also contains the origin token.
   Keep both values out of shared screens, logs and support requests.
3. Open the HTTPS `endpoint` and sign in as `demo-admin`. Change the password
   before sharing the demo. SSM retains the initial password.

Public registration, plugins/calls, email notifications and email verification
are disabled. Create additional users through the administrator or local
`mmctl`. SMTP is unavailable for invitations or password recovery.

### Remove the demo

Confirm the account, Region and original state. Review the proposed deletions
before accepting. Destruction deletes all demo data. Stopping the instance
alone leaves disk and public IP charges.

```bash
terraform -chdir=terraform destroy
```

CloudFront removal can take several minutes. Verify the distribution,
instance, disk, IP, parameters and networking were removed. Keep any remaining
state private. Never commit state, generated credentials, backend or provider
files, or populated variable files.

## Cost

This **September 2026** example assumes US East (N. Virginia), Linux
On-Demand and 730 hours per month before tax and traffic. Check current
prices for your Region before applying.

| Resource | Approximate monthly cost |
| --- | ---: |
| `t3a.small` at $0.0188/hour | $13.72 |
| One public IPv4 at $0.005/hour | $3.65 |
| 30 GiB gp3 at $0.08/GiB-month | $2.40 |
| **Baseline** | **$19.77/month** |

This example works out to roughly **$0.03/hour** before CloudFront requests,
data transfer, EC2 egress and other account services. It assumes no free
allowance. Check [EC2 T3a](https://aws.amazon.com/ec2/instance-types/t3/),
[public IPv4](https://aws.amazon.com/vpc/pricing/), [EBS](https://aws.amazon.com/ebs/pricing/),
and [CloudFront](https://aws.amazon.com/cloudfront/pricing/) for details.

CPU credit mode is `standard` to avoid surplus credit charges. Sustained activity
can be throttled. Logs rotate locally, and the demo uses one server without
autoscaling. [Remove the demo](#remove-the-demo) when finished.

## Inputs and outputs

The only optional input is `instance_type`, default `t3a.small`. Supported values
are `t3a.small`, `t3.small`, `t3a.medium`, and `t3.medium`. Use `t3.small` in a region
without T3a, or a medium size for a busier demonstration. ARM instances are not
supported by this implementation.

| Output | Purpose |
| --- | --- |
| `endpoint` | Public HTTPS URL for the workload |
| `admin_username` | `demo-admin` |
| `admin_credentials_parameter` | Reference to the SSM SecureString credential |
| `aws_region` | Region for credential retrieval and management |
| `instance_id` | Session Manager and troubleshooting target |

## Lifecycle and demo limits

**Creation.** The bootstrap installs Docker and Nginx, verifies the pinned Compose download,
waits for its CloudFront URL in SSM, generates a local database password, starts
the containers, creates the administrator/team, then enables public access.
Bootstrap retries transient failures and runs again after reboots. Containers
restart automatically after process exits or host restarts.

**Updates.** The [Blueprint manifest](stack-repeat-blueprint.json) declares
create and destroy only for this example. Standalone Terraform can
resize the instance while preserving the root disk. A newly released AMI alone
does not silently replace the server.
Changing the bootstrap or image pins **replaces the instance and resets demo
data**. Inspect the plan before updating. A new release is not an automatic
in-place database migration.

**Destruction.** Terraform removes the instance, all local messages, uploads
and database data, and the rest of this Blueprint's resources. There are no retained backups.

This is for short, low-traffic demonstrations. It has one failure domain,
local storage, no backups, no managed application upgrades, and no production
availability commitment. Reboots preserve data. Replacing or destroying the
instance erases it.

## Blueprint reference

This project was built from the public
[AWS Blueprint template](https://github.com/StackRepeat/aws-blueprint-template).
Its manifest describes `blueprint:mattermost-demo` with public visibility.
The [endpoint handoff](docs/runtime-integration.md) documents the original
integration contract and how the standalone readiness check works.

## Troubleshooting

Use Session Manager for the exported `instance_id`, then:

```bash
sudo journalctl -u stackrepeat-mattermost.service --no-pager -n 100
sudo systemctl restart stackrepeat-mattermost.service
sudo sh -c 'cd /opt/stackrepeat && docker compose ps'
```

If bootstrap exhausted its automatic retries, run
`sudo systemctl reset-failed stackrepeat-mattermost.service` before restarting.
A failed readiness hook leaves resources running for diagnosis; retry or destroy
them to stop charges. Avoid printing `.env`, `postgres-password`, credential
parameters or full container environment settings in shared logs.

## Validation

```bash
make test          # Manifest, format, Terraform validate, mocked plan and readiness tests
make smoke-docker # Real pinned images: bootstrap, login, registration block and restart
```

`make test` creates no AWS resources and is run by GitHub Actions. The opt-in
Docker smoke test creates and removes its own temporary containers/volumes.
These checks verify the configuration and application bootstrap. Only an
authorised standalone AWS test can validate account permissions, quotas
and CloudFront propagation. The checks confer no Workspace approval.

## License

Blueprint code is [Mozilla Public License 2.0](LICENSE), inherited from the
template. Mattermost and the other upstream images retain their own licences;
this repository deploys them and does not redistribute their source.
