---
tags: [terraform, aws, multi-cloud, iam, oidc, vpc, ec2, eks, lambda, s3, devops, learning]
created: 2026-12-24
updated: 2026-12-24
source:
  - "Mark Tinderholt, Mastering Terraform, Part 3 (AWS workloads) and Part 5 (multi-cloud patterns), Packt Publishing"
  - "Yevgeniy Brikman, Terraform: Up and Running, 3rd ed., O'Reilly Media"
  - "M. Begoug, A. Ouni, and J. Khelifi (2025), Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study, IEEE Transactions on Services Computing — DOI: https://doi.org/10.1109/TSC.2025.3601051"
  - "S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020), Zero Trust Architecture (NIST SP 800-207) — DOI: https://doi.org/10.6028/NIST.SP.800-207"
  - "B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016), Borg, Omega, and Kubernetes, Communications of the ACM 59(5) — DOI: https://doi.org/10.1145/2890784"
  - "E. Jonas, J. Schleier-Smith, V. Sreekanti, et al. (2019), Cloud Programming Simplified: A Berkeley View on Serverless Computing — arXiv:1902.03383"
  - "HashiCorp Terraform Documentation: https://developer.hashicorp.com/terraform/docs"
  - "HashiCorp aws Provider Registry: https://registry.terraform.io/providers/hashicorp/aws/latest"
---

# 01. AWS Terraform architecture: IAM, OIDC, VPC, EC2, EKS, Lambda, and S3 native locking

> Up: [[DevOps/Terraform/Terraform|Terraform index]] · Theme: [[DevOps/Terraform/Terraform#Theme 8 — Multi-Cloud Production Patterns (AWS and GCP)|Theme 8 — Multi-Cloud Production Patterns (AWS and GCP)]] · Prev: [[DevOps/Terraform/07_Enterprise_Scale_And_Internals/04_OpenTofu_Deep_Dive_State_Encryption_Provider_For_Each_And_Migration|04 — OpenTofu deep dive: state encryption, provider for_each, and migration]] · Next: [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/02_GCP_Terraform_Architecture_IAM_VPC_GCE_GKE_Cloud_Run_And_GCS_State|02 — GCP Terraform architecture: IAM, WIF, VPC, GCE, GKE, Cloud Run, and GCS state]]

> [!abstract] Abstract
> Amazon Web Services organizes identity, networking, and compute around regional APIs guarded by IAM policies, which makes the Terraform provider's region-and-account scoping the first architectural decision a multi-cloud team must internalize [1], [2]. This note traces the production AWS Terraform stack from `hashicorp/aws ~> 5.0` provider design and passwordless GitHub Actions OIDC federation through S3 native state locking (`use_lockfile = true`), multi-AZ VPC segmentation with `cidrsubnet`, immutable EC2 Auto Scaling Groups, the two-root Amazon EKS pattern with Pod Identity, Lambda plus API Gateway HTTP APIs, and AWS Organizations landing-zone layering. Empirical analysis of AWS provider dependency updates shows that provider and module churn is a leading source of breaking changes in real repositories, so pinning, `default_tags`, and explicit IAM data sources are reliability controls rather than style preferences [3]. The security posture follows zero trust: no long-lived access keys, least-privilege roles, private subnets by default, and every trust boundary expressed as code [4].

**In one sentence:** AWS Terraform is a regional, IAM-mediated graph in which provider aliases select both region and account, S3 native locking replaces DynamoDB for state, and every compute service is wired through an assumable role rather than a stored credential.

**If you remember only one thing:** Never put an access key in a pipeline; federate CI with OIDC into a narrowly scoped IAM role and scope every provider alias to one account and one region.

> [!info] New to AWS?
> Think of an AWS account as a secure office building, a region as a city where that building stands, IAM as the badge office, and every service as a locked door. A Terraform provider alias is your keycard: it says which city and which building you are entering, and the badge office decides which doors open.

## 1. AWS provider model: regions, accounts, and default tags

The `hashicorp/aws` provider is configured per region and, when credentials come from an assumed role, per account. Unlike Azure's subscription-scoped `azurerm` provider, where the subscription ID is an explicit provider argument, AWS derives the account from the caller identity of the credential chain and takes the region from the provider block or `AWS_REGION`. Provider 6.x adds region-per-resource awareness for selected services, but the production default remains one provider block per region and account pair.

```hcl
terraform {
  required_version = ">= 1.10.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
provider "aws" {
  region = var.region
  default_tags {
    tags = {
      Application = var.application
      Environment = var.environment
      ManagedBy   = "terraform"
    }
  }
}
```

The `default_tags` block applies governance tags to every taggable resource and most taggable data sources, removing the most common FinOps defect: a resource created without a cost-allocation tag. An individual resource overrides a default tag by declaring the same key in its own `tags` map, and `tags_all` exposes the merged result. Keep `default_tags` on the provider instead of repeating `merge(local.tags, ...)` in every resource. To span regions or accounts, declare aliased providers. An alias with a different region targets the same account elsewhere; an alias with `assume_role` targets another account, often with a separate region.

```hcl
provider "aws" {
  alias  = "us_east_1"
  region = "us-east-1"
  default_tags {
    tags = local.common_tags
  }
}
provider "aws" {
  alias  = "shared_services"
  region = var.region
  assume_role {
    role_arn     = "arn:aws:iam::${var.shared_account_id}:role/TerraformExecutionRole"
    session_name = "terraform-${var.environment}"
  }
}
```

*Table 1: Provider scoping differences that trip teams migrating from Azure Terraform.*

| Concern | Azure `azurerm` | AWS `hashicorp/aws` |
|---|---|---|
| Tenant boundary | Explicit `subscription_id` and `tenant_id` | Implicit in caller identity; account ID is a data source |
| Region selection | `location` per resource | `region` per provider; 6.x adds selective per-resource regions |
| Cross-boundary aliasing | Alias with another subscription | Alias with `assume_role.role_arn` and/or `region` |
| Global default labels | Tags repeated or module-injected | `default_tags` at provider level plus `tags_all` |

> [!question]- Think first: A team sets `default_tags` on one provider and then adds an aliased provider for a second region without the block. Why do resources in the second region miss cost tags?
> **Solution:** `default_tags` is per provider configuration, not global to the provider binary. Aliased providers inherit nothing, so the second block must repeat `default_tags` (usually via shared `local.common_tags`) or its resources will be untagged.

## 2. Passwordless CI/CD with GitHub Actions OIDC

Long-lived `AWS_ACCESS_KEY_ID` secrets are the AWS equivalent of Azure client secrets: they leak through logs, forks, and compromised runners. GitHub Actions presents a short-lived OIDC token, and AWS STS exchanges it for temporary credentials through `sts:AssumeRoleWithWebIdentity`. Terraform declares both halves: the OIDC provider and a role whose trust policy pins one repository environment.

```hcl
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = [var.github_thumbprint]
}
resource "aws_iam_role" "terraform_ci" {
  name               = "${var.application}-terraform-ci-${var.environment}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRoleWithWebIdentity"
      Principal = { Federated = aws_iam_openid_connect_provider.github.arn }
      Condition = {
        StringEquals = { "token.actions.githubusercontent.com:aud" = "sts.amazonaws.com" }
        StringLike   = { "token.actions.githubusercontent.com:sub" = "repo:${var.github_org}/${var.github_repo}:environment:production" }
      }
    }]
  })
}
```

The `sub` condition is the security boundary. A trust policy that checks only the audience lets any repository in the world assume the role, which is the classic OIDC misconfiguration. Pin the repository and environment or branch, and keep the role's permission policy scoped to the state bucket, lockfile, and services the pipeline applies.

```yaml
name: terraform-apply
on: { push: { branches: [main] } }
permissions: { id-token: write, contents: read }
jobs:
  apply:
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/app-terraform-ci-production
          aws-region: eu-central-1
      - run: terraform init && terraform plan -out=tfplan && terraform apply -auto-approve tfplan
```

**Bad:** You store `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` as repository secrets and reuse one IAM user across all repositories.
**Good:** You federate GitHub Actions through a web-identity provider, constrain `sub` to one repository environment, and let STS issue credentials that expire within the job.

> [!warning] Production / exam trap
> The `tls_certificate` thumbprint is optional in newer provider versions because AWS can retrieve the root CA itself, but a hardcoded stale thumbprint breaks authentication at certificate rotation. Prefer the computed data source, and remember that replacing the OIDC provider changes its ARN and invalidates existing role trust policies that reference it.

## 3. Remote state on S3 with native locking

For Terraform 1.10 and later, the S3 backend performs conditional-write state locking natively when `use_lockfile = true` is set. Terraform writes a small lock object beside the state key using a conditional `PutObject`, so S3 itself arbitrates ownership without DynamoDB. Earlier Terraform versions, and OpenTofu configurations that have not adopted the lockfile workflow, still require `dynamodb_table` for locking, which is why platforms run both during a migration window.

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tfstate-eu-central-1"
    key          = "app/network/terraform.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

```hcl
resource "aws_s3_bucket" "tfstate" {
  bucket = "acme-tfstate-${var.region}"
}
resource "aws_s3_bucket_versioning" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  versioning_configuration {
    status = "Enabled"
  }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "tfstate" {
  bucket = aws_s3_bucket.tfstate.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.tfstate.arn
    }
  }
}
```

*Table 2: S3 state locking options across engine versions.*

| Feature | DynamoDB lock table | S3 native lockfile (`use_lockfile = true`) |
|---|---|---|
| Engine support | Terraform 0.11+ and OpenTofu | Terraform 1.10+ (OpenTofu varies by release) |
| Extra infrastructure | DynamoDB table with `LockID` hash key | None beyond the state bucket |
| Cost model | On-demand read/write requests | Conditional S3 PUT/GET requests |
| Failure mode | Stale entry after crashed apply | Stale lock object after crashed apply |
| Migration | Keep table until all writers upgrade | Remove `dynamodb_table` only after fleet upgrade |

**Bad:** You keep state in a bucket with versioning disabled, SSE-S3 encryption, and a bucket policy that allows `s3:*` to `Principal: "*"`.
**Good:** You enable versioning, KMS encryption with a bucket key, public access block, a TLS-only bucket policy, and `use_lockfile = true` with a dedicated state key per component.

> [!tip] Expert corner
> A stale lock object names the operation and session that created it. With lockfile locking, inspect the object metadata to identify the dead run, confirm no apply is active in CI, and delete only that lock object; never disable locking to unblock a deployment.

## 4. Multi-AZ VPC networking

AWS virtual private clouds are regional and subnets are zonal. A production VPC spans three availability zones with one public subnet for load balancers and NAT gateways, one private subnet for application compute, and one isolated subnet for databases and caches. The `cidrsubnet` function derives each block deterministically from a parent prefix:

$$c_k = \mathrm{cidrsubnet}(C,\ a,\ k) = C + k \cdot 2^{\,32 - p - a} \pmod{2^{\,32-p}}$$

where $C$ is the base network address of prefix length $p$, $a$ is the number of additional subnet bits, $k$ is the subnet index in $[0, 2^{a})$, and $c_k$ is the resulting network address with prefix length $p + a$. For example, `cidrsubnet("10.20.0.0/16", 8, 2)` yields `10.20.2.0/24`.

```hcl
locals {
  azs              = slice(data.aws_availability_zones.available.names, 0, 3)
  vpc_cidr         = "10.20.0.0/16"
  public_subnets   = [for i, az in local.azs : cidrsubnet(local.vpc_cidr, 8, i)]
  private_subnets  = [for i, az in local.azs : cidrsubnet(local.vpc_cidr, 8, i + 10)]
}
resource "aws_vpc" "main" {
  cidr_block = local.vpc_cidr
}
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}
resource "aws_subnet" "public" {
  count                   = length(local.azs)
  vpc_id                  = aws_vpc.main.id
  availability_zone       = local.azs[count.index]
  cidr_block              = local.public_subnets[count.index]
  map_public_ip_on_launch = false
}
resource "aws_subnet" "private" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = local.azs[count.index]
  cidr_block        = local.private_subnets[count.index]
}
resource "aws_eip" "nat" {
  count  = var.single_nat_gateway ? 1 : length(local.azs)
  domain = "vpc"
}
resource "aws_nat_gateway" "main" {
  count         = var.single_nat_gateway ? 1 : length(local.azs)
  allocation_id = aws_eip.nat[count.index].id
  subnet_id     = aws_subnet.public[count.index].id
  depends_on    = [aws_internet_gateway.main]
}
```

One NAT gateway per availability zone removes a zonal single point of failure and avoids cross-AZ data charges, at the cost of one hourly fee and one elastic IP per zone. A single NAT gateway is acceptable only for development or when traffic is tiny and cross-AZ latency is irrelevant. Private traffic to AWS services should leave through VPC endpoints instead: gateway endpoints for S3 and DynamoDB are free and route-table based, while interface endpoints for ECR, STS, KMS, and Secrets Manager use PrivateLink and carry an hourly per-interface charge.

```mermaid
flowchart TD
    IGW["Internet Gateway"] --> ALB["ALB (public subnets)"]
    ALB --> TG["Target Group"] --> APP["EC2 or EKS pods (private subnets)"]
    APP --> DB["RDS or cache (isolated subnets)"]
    APP --> NAT["NAT Gateway per AZ"] --> IGW
    APP --> GWEP["S3 and DynamoDB Gateway Endpoints"]
    APP --> IFEP["ECR and STS Interface Endpoints"]
```

*Figure 1: Multi-AZ VPC topology. Public subnets host load balancers and NAT gateways, private subnets host compute, isolated subnets host data stores, and endpoint-aware route tables keep AWS API traffic off the public internet.*

Security groups are stateful per-interface firewalls, while network ACLs are stateless subnet filters. Modern AWS provider practice avoids inline `ingress` and `egress` blocks inside `aws_security_group`, because inline rules are authoritative and conflict with separate rule resources, producing perpetual diffs and accidental rule deletion when modules overlap.

**Bad:** You declare `aws_security_group` with inline `ingress` blocks in the networking module and add another inline rule from the compute module; both modules overwrite each other's rules.
**Good:** You declare the security group shell once, then add separate `aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule` resources keyed by `for_each` [7].

```hcl
resource "aws_security_group" "app" {
  name   = "${var.application}-app-${var.environment}"
  vpc_id = aws_vpc.main.id
}
resource "aws_vpc_security_group_ingress_rule" "app_from_alb" {
  for_each                     = toset(var.app_ports)
  security_group_id            = aws_security_group.app.id
  referenced_security_group_id = aws_security_group.alb.id
  from_port                    = each.value
  to_port                      = each.value
  ip_protocol                  = "tcp"
}
resource "aws_vpc_security_group_egress_rule" "app_to_db" {
  security_group_id            = aws_security_group.app.id
  referenced_security_group_id = aws_security_group.db.id
  from_port                    = 5432
  to_port                      = 5432
  ip_protocol                  = "tcp"
}
```

> [!question]- Think first: A security group created with inline rules is modified by two Terraform modules. Why does one module's rule disappear, and what replaces the pattern?
> **Solution:** Inline `ingress` and `egress` blocks are authoritative: the last apply writes the complete rule set it knows about, deleting anything added elsewhere. Use separate `aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule` resources with `for_each` so each rule has its own address and lifecycle.

## 5. Immutable EC2 with launch templates and Auto Scaling Groups

Mutable servers accumulate drift, so production bakes or boots an immutable image and replaces instances instead of patching in place. An `aws_launch_template` defines the AMI, instance type, user data, and security groups; an `aws_autoscaling_group` consumes it and refreshes instances when the template version changes.

```hcl
resource "aws_launch_template" "app" {
  name_prefix                 = "${var.application}-"
  image_id                    = data.aws_ami.app.id
  instance_type               = var.instance_type
  vpc_security_group_ids      = [aws_security_group.app.id]
  user_data_replace_on_change = true
  user_data = base64encode(templatefile("${path.module}/user_data.sh.tftpl", {
    environment = var.environment
  }))
}
resource "aws_autoscaling_group" "app" {
  name                = "${var.application}-${var.environment}"
  min_size            = 2
  max_size            = 6
  vpc_zone_identifier = aws_subnet.private[*].id
  target_group_arns   = [aws_lb_target_group.app.arn]
  launch_template {
    id      = aws_launch_template.app.id
    version = "$Latest"
  }
  instance_refresh {
    strategy = "Rolling"
  }
  lifecycle {
    create_before_destroy = true
  }
}
```

`instance_refresh` replaces instances in batches while keeping at least `min_healthy_percentage` in service, the AWS analogue of Azure VM scale set rolling upgrades. Couple it with `create_before_destroy` on the launch template so a new template version exists before refresh begins, and use `version = "$Latest"` only when CI applies template and group together; in split roots, pin the numeric `latest_version` to make the refresh trigger explicit.

> [!warning] Production / exam trap
> `user_data` changes do not replace an EC2 instance unless `user_data_replace_on_change = true` is set on the launch template. Without it, a template update can leave running instances booted from old startup scripts even after an instance refresh, which is a silent configuration drift seam.

## 6. Amazon EKS two-root architecture and Pod Identity

Kubernetes separates the desired-state API from controllers that reconcile observed state toward it, a lineage running from Borg and Omega to modern managed clusters [5]. Amazon EKS makes that separation concrete: the control plane is managed, but VPC networking, node groups, add-ons, and identity bindings are customer-owned. A single root that both creates the cluster and installs Kubernetes resources hits the unknown-endpoint problem, because the Kubernetes and Helm providers need a live API endpoint and token at plan time. The production answer is two roots. Root A creates the EKS cluster, IAM roles, OIDC provider, node groups, and managed add-ons, publishing endpoint, CA, and cluster name as outputs. Root B consumes those outputs through remote state or data sources and configures only cluster-side objects such as namespaces, RBAC, and Helm releases.

```mermaid
flowchart LR
    RootA["Root A: EKS platform (VPC, cluster, IAM, node groups)"]
    StateA["S3 state: eks/platform"]
    RootB["Root B: bootstrap (Helm, RBAC)"]
    API["EKS control plane API"]
    Pods["Workload pods"] --> PodId["EKS Pod Identity Agent"] -->|"AssumeRole"| Role["IAM role per service account"]
    RootA --> StateA --> RootB
    RootA --> API --> Pods
    RootB -->|"Kubernetes and Helm providers"| API
```

*Figure 2: Two-root EKS architecture. Root A owns the cluster and AWS identity wiring, publishes outputs through remote state, and Root B applies Kubernetes-scoped resources against the live API while pods obtain AWS credentials through Pod Identity.*

EKS Pod Identity, introduced in late 2023, lets a Kubernetes service account assume an IAM role through the EKS Pod Identity Agent and an `aws_eks_pod_identity_association` resource. It replaces IAM Roles for Service Accounts (IRSA) for most workloads because it removes per-cluster OIDC trust boilerplate and lets one role be shared across clusters.

*Table 3: Ways pods obtain AWS credentials on EKS.*

| Mechanism | Trust anchor | Terraform resources | Trade-off |
|---|---|---|---|
| Node instance role | EC2 instance profile on nodes | `aws_iam_role` plus `aws_iam_instance_profile` | Every pod inherits node permissions; avoid for least privilege |
| IRSA | Cluster OIDC issuer with `sub` condition | `aws_iam_openid_connect_provider`, role trust policy, service account annotation | Per-cluster OIDC provider and verbose trust policies |
| EKS Pod Identity | EKS auth service principal | `aws_eks_pod_identity_association` and role trust for `pods.eks.amazonaws.com` | Simpler cross-cluster reuse; requires Pod Identity Agent add-on |

```hcl
data "aws_eks_cluster_auth" "this" {
  name = var.cluster_name
}
provider "kubernetes" {
  host                   = var.cluster_endpoint
  cluster_ca_certificate = base64decode(var.cluster_ca_data)
  token                  = data.aws_eks_cluster_auth.this.token
}
resource "aws_eks_pod_identity_association" "app" {
  cluster_name    = var.cluster_name
  namespace       = "payments"
  service_account = "payments-api"
  role_arn        = aws_iam_role.payments_app.arn
}
```

The `aws_eks_cluster_auth` data source mints a short-lived token at plan or apply time, so it must never be cached into a variable file or persisted outside state. Keeping Root B separate also means a Helm failure does not taint the cluster identity layer, and the cluster can be rebuilt without re-running workload bootstraps.

> [!question]- Think first: Why does a single Terraform root that creates `aws_eks_cluster` and a `helm_release` often fail on first apply, and how does the two-root split fix it?
> **Solution:** The Helm and Kubernetes providers must be configured during plan, but the cluster endpoint and CA are unknown until the cluster exists, so provider configuration cannot resolve. Splitting the cluster into Root A and cluster-side resources into Root B lets Root B read published outputs in a later run, when the endpoint is known.

## 7. Serverless: Lambda and API Gateway HTTP APIs

Serverless computing removes server management while retaining event-driven scaling and pay-per-use billing, a model analyzed in the Berkeley view of serverless computing [6]. On AWS the primitive is Lambda, invoked by an event source such as API Gateway or EventBridge and authorized by an IAM execution role. Terraform declares the function, least-privilege role, log group with retention, and HTTP API with a Lambda proxy integration.

```hcl
resource "aws_iam_role" "lambda" {
  name               = "${var.application}-api-${var.environment}"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Action    = "sts:AssumeRole"
      Principal = { Service = "lambda.amazonaws.com" }
    }]
  })
}
resource "aws_lambda_function" "api" {
  function_name                  = "${var.application}-api-${var.environment}"
  role                           = aws_iam_role.lambda.arn
  runtime                        = "python3.12"
  handler                        = "handler.main"
  filename                       = "${path.module}/build/api.zip"
  source_code_hash               = filebase64sha256("${path.module}/build/api.zip")
  reserved_concurrent_executions = 50
}
resource "aws_apigatewayv2_api" "http" {
  name          = "${var.application}-http-${var.environment}"
  protocol_type = "HTTP"
}
resource "aws_apigatewayv2_integration" "lambda" {
  api_id                 = aws_apigatewayv2_api.http.id
  integration_type       = "AWS_PROXY"
  integration_uri        = aws_lambda_function.api.invoke_arn
  payload_format_version = "2.0"
}
resource "aws_apigatewayv2_route" "get_items" {
  api_id    = aws_apigatewayv2_api.http.id
  route_key = "GET /items"
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}
resource "aws_apigatewayv2_stage" "default" {
  api_id      = aws_apigatewayv2_api.http.id
  name        = "$default"
  auto_deploy = true
}
resource "aws_lambda_permission" "api_gateway" {
  statement_id  = "AllowAPIGatewayInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.api.function_name
  principal     = "apigateway.amazonaws.com"
  source_arn    = "${aws_apigatewayv2_api.http.execution_arn}/*/*"
}
```

Three details separate production Lambda roots from examples. Create the log group explicitly with retention and customer-managed KMS so the function does not create an unbounded never-expiring group. Derive `source_code_hash` from the artifact so code changes trigger updates. Set reserved concurrency in module inputs, because an unbounded API Lambda can exhaust downstream database connections during a traffic spike.

**Bad:** You attach `AWSLambda_FullAccess` or `AdministratorAccess` to the execution role and let it log to an unmanaged log group with infinite retention.
**Good:** You generate a policy document granting only the DynamoDB actions on the specific table ARN, write logs to a KMS-encrypted group with retention, and cap concurrency per environment.

## 8. Landing zones: AWS Organizations, Control Tower, and account vending

At enterprise scale, AWS isolates accounts as the primary blast-radius boundary. AWS Organizations groups accounts into organizational units, service control policies set maximum permissions across those units, and Control Tower applies a landing-zone baseline with guardrails, centralized logging, and an account factory. Terraform usually sits alongside Control Tower rather than replacing it: one root manages the organization and OUs, another vends accounts through `aws_organizations_account`, and a third bootstraps each vended account with IAM roles, baseline VPCs, and centralized logging.

```hcl
data "aws_organizations_organization" "root" {}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = data.aws_organizations_organization.root.roots[0].id
}
resource "aws_organizations_account" "app_prod" {
  name      = "app-prod"
  email     = "aws-app-prod@example.com"
  parent_id = aws_organizations_organizational_unit.workloads.id
  role_name = "OrganizationAccountAccessRole"
}
```

The bucket lives in a bootstrap root with versioning, KMS encryption, public access block, and a TLS-only policy, and tag defaults apply to every taggable resource through `tags_all`.

> [!warning] Production / exam trap
> `aws_organizations_account` cannot be deleted while it has member resources, and closing an account is irreversible for 90 days. Guard accounts with `prevent_destroy = true` and keep account vending in a root that is applied rarely and reviewed carefully.

The AWS provider changes frequently; an empirical study of provider dependency updates finds breaking updates across major versions common enough that renewal should be planned and tested rather than triggered automatically by a floating constraint within a major line [3]. Pin minor versions in the lock file, read the provider upgrade guide, and run plan-only pipelines against a sandbox account before widening the constraint.

## 9. Direct Azure to AWS Terraform translation matrix

Teams moving between Azure and AWS Terraform reuse the architectural vocabulary but must remap primitives one by one. Table 4 maps the concepts used earlier in this track to their AWS equivalents and notes where mechanics differ.

*Table 4: Azure to AWS Terraform translation.*

| Azure concept | AWS equivalent | Terraform mapping note |
|---|---|---|
| Resource group | Account plus tags and naming | No resource group; use account boundaries, `default_tags`, and name prefixes |
| Virtual network and subnet | VPC and subnet | VPC is regional, subnets are zonal; plan AZ spread explicitly |
| Network security group | Security group and network ACL | Security groups are stateful and interface-attached; use separate rule resources |
| Private endpoint | Interface endpoint (PrivateLink) | Interface endpoints cost per hour; S3 and DynamoDB gateway endpoints are free |
| Managed identity | IAM role plus Pod Identity or instance profile | Trust policy replaces federated credential; Pod Identity for EKS pods |
| Key Vault | Secrets Manager and KMS | Rotation and encryption split across two services; access via IAM policy |
| Storage Blob lease lock | S3 `use_lockfile = true` | Terraform 1.10+ native lockfile replaces DynamoDB lock table |
| Subscription-scoped provider | Region-and-role-scoped provider alias | Account comes from credentials; pass `assume_role.role_arn` per alias |

> [!question]- Think first: You map an Azure private endpoint for blob storage to an AWS interface endpoint and the monthly bill jumps. Which endpoint type should you have used?
> **Solution:** S3 gateway endpoints attach to route tables and have no hourly charge. Interface endpoints are required for services without gateway support, such as ECR, STS, KMS, and Secrets Manager, but S3 and DynamoDB should normally use gateway endpoints.

## Key takeaways

- The AWS provider is scoped per region and per assumed role; aliased providers inherit no credentials or `default_tags`, so configure each alias deliberately.
- Passwordless CI uses GitHub Actions OIDC, an `aws_iam_openid_connect_provider`, and a trust policy whose `sub` condition pins one repository environment.
- Terraform 1.10+ locks S3 state natively with `use_lockfile = true`; keep DynamoDB only for older engines during a controlled migration.
- Derive multi-AZ subnets with `cidrsubnet`, treat NAT gateway count as an availability-versus-cost decision, and prefer gateway endpoints for S3 and DynamoDB.
- Avoid inline security group rules; use `aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule` keyed by `for_each`.

## Chapter exam

**Question 1.** A CI pipeline authenticates to AWS with GitHub OIDC, but a security review finds any repository in the organization can assume the role. Which part of the trust policy is wrong, and how do you fix it?

> [!success]- Show solution
> **Answer:** The trust policy's `token.actions.githubusercontent.com:sub` condition is missing or uses a wildcard across repositories. Change it to `StringLike` with `repo:org/repo:environment:production` and keep the `StringEquals` audience check on `sts.amazonaws.com`.
>
> **Why:** The OIDC provider trusts GitHub as an issuer for every repository; only the `sub` claim binds a token to a specific repository and environment.

**Question 2.** Your team upgrades to Terraform 1.10 and wants to drop the DynamoDB lock table. What sequence avoids concurrent applies during the migration?

> [!success]- Show solution
> **Answer:** Upgrade every writer to Terraform 1.10+, add `use_lockfile = true` while keeping `dynamodb_table` for one release if mixed versions exist, verify lock objects appear in S3, then remove `dynamodb_table` and delete the table.
>
> **Why:** Older clients ignore the lockfile and honor only the DynamoDB table, so removing the table first creates a window with no shared lock.

**Question 3.** A module creates a security group with inline `ingress` blocks, and a second module appends its own rule with an inline block. After each apply the rules alternate. Explain the mechanism and the rewrite.

> [!success]- Show solution
> **Answer:** Inline rules are authoritative: each apply sets the complete rule list to the module's version, deleting the other module's rules. Rewrite the security group shell without inline blocks and add `aws_vpc_security_group_ingress_rule` and `aws_vpc_security_group_egress_rule` resources per rule.
>
> **Why:** Separate rule resources each own one rule address in state, so apply changes do not overwrite unrelated rules.

**Question 4.** An Auto Scaling Group uses a launch template, and a new AMI ID is applied, but instances still run the old startup script. Which three settings do you check?

> [!success]- Show solution
> **Answer:** Check that the ASG references the updated template version (`$Latest` or a new `latest_version`), that `instance_refresh` is configured so existing instances are replaced, and that `user_data_replace_on_change = true` is set if startup script changes must force replacement.
>
> **Why:** Updating a launch template alone does not replace running instances or guarantee user data changes force a new instance.

**Question 5.** A team creates an EKS cluster and a Helm chart in one root and first apply fails with an unknown endpoint error. What is the architectural fix?

> [!success]- Show solution
> **Answer:** Split into Root A (VPC, EKS cluster, IAM, node groups, outputs) and Root B (Kubernetes and Helm providers configured from Root A's remote state outputs). Apply Root A first, then Root B.
>
> **Why:** Kubernetes and Helm providers need a live API endpoint at plan time, which is unknown while the cluster is being created in the same plan.

**Question 6.** Pods in a private subnet cannot reach ECR or STS, and NAT gateway data processing charges are high. Summarize the remediation for both services and their billing behavior.

> [!success]- Show solution
> **Answer:** Add interface endpoints for ECR (API and Docker) and STS, attach them to private subnets, and allow port 443 in the endpoint security group. Keep S3 on a free gateway endpoint. Interface endpoints add hourly and per-GB charges but avoid NAT processing and public exposure.
>
> **Why:** ECR and STS do not offer gateway endpoints, so PrivateLink interface endpoints are the private path; S3 and DynamoDB gateway endpoints are free and route-table based.

**Question 7.** A Lambda API suddenly opens hundreds of concurrent connections to RDS during spikes. Which two Terraform settings on the function and API reduce this without changing application code?

> [!success]- Show solution
> **Answer:** Set `reserved_concurrent_executions` on `aws_lambda_function` to cap concurrency, and consider provisioned concurrency for latency-sensitive paths; set throttling on the API Gateway stage. Pair with a connection pool or RDS Proxy at the application layer.
>
> **Why:** Lambda scales concurrency unbounded by default, so every cold instance can open a database connection until the database exhausts connection slots.

**Pass bar:** Score 6 of 7 correct, including Questions 1, 3, and 5, and explain each mechanism without looking up provider documentation. Track your result in [[DevOps/Terraform/00_Study_Plan|00_Study_Plan]].

## References

1. Mark Tinderholt (2024). *Mastering Terraform: A Practical Guide to Building and Deploying Infrastructure*, Part 3 (AWS workloads) and Part 5 (multi-cloud patterns). Packt Publishing.
2. Yevgeniy Brikman (2022). *Terraform: Up and Running: Writing Infrastructure as Code*, 3rd ed. O'Reilly Media.
3. M. Begoug, A. Ouni, and J. Khelifi (2025). *Understanding AWS Provider Dependency Updates in Infrastructure-as-Code: Empirical Study.* IEEE Transactions on Services Computing. https://doi.org/10.1109/TSC.2025.3601051
4. S. Rose, O. Borchert, S. Mitchell, and S. Connelly (2020). *Zero Trust Architecture.* NIST Special Publication 800-207. https://doi.org/10.6028/NIST.SP.800-207
5. B. Burns, B. Grant, D. Oppenheimer, E. Brewer, and J. Wilkes (2016). *Borg, Omega, and Kubernetes.* Communications of the ACM 59(5), 50-57. https://doi.org/10.1145/2890784
6. E. Jonas, J. Schleier-Smith, V. Sreekanti, et al. (2019). *Cloud Programming Simplified: A Berkeley View on Serverless Computing.* arXiv:1902.03383. https://arxiv.org/abs/1902.03383
7. HashiCorp. *Terraform Documentation* and *`aws` Provider Registry.* https://developer.hashicorp.com/terraform/docs and https://registry.terraform.io/providers/hashicorp/aws/latest

**Next chapter:** [[DevOps/Terraform/08_Multi_Cloud_AWS_And_GCP/02_GCP_Terraform_Architecture_IAM_VPC_GCE_GKE_Cloud_Run_And_GCS_State|02 — GCP Terraform architecture: IAM, WIF, VPC, GCE, GKE, Cloud Run, and GCS state]] translates the same production stack to Google Cloud's resource hierarchy, Workload Identity Federation, and IAM member discipline.
