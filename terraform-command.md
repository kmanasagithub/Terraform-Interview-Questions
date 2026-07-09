# Terraform Interview Questions and Answers

# Terraform `init`

## What is `terraform init`?

`terraform init` initializes a Terraform working directory. It downloads required provider plugins, installs modules, and configures the backend.

**Example:**

```bash
terraform init
```

---

## Why do we use it?

We use it to prepare the project before running any other Terraform commands.

It performs:
- Downloads provider plugins (AWS, Azure, GCP, etc.)
- Initializes the backend (S3, Terraform Cloud, etc.)
- Downloads modules
- Creates the `.terraform` directory

---

## Can it create resources?

**No.**

`terraform init` only initializes the project. It does **not** create, modify, or delete any infrastructure.

---

# Terraform `plan`

## What is `terraform plan`?

`terraform plan` compares your Terraform configuration with the current infrastructure and state file, then generates an execution plan showing what changes Terraform intends to make.

**Example:**

```bash
terraform plan
```

---

## Why is it important?

It helps you:
- Preview infrastructure changes
- Detect configuration mistakes
- Avoid accidental deletions
- Review changes before deployment

---

## Does it modify infrastructure?

**No.**

`terraform plan` only generates an execution plan. It does not create, update, or delete resources.

---

## What symbols appear in the plan output?

| Symbol | Meaning |
|---------|---------|
| `+` | Create resource |
| `-` | Destroy resource |
| `~` | Update resource |
| `-/+` | Destroy and recreate resource |
| `<=` | Read data source |

Example:

```text
+ aws_instance.web
```

This means Terraform will create a new EC2 instance.

---

## How does Terraform generate the execution plan?

Terraform performs these steps:

1. Reads the Terraform configuration files.
2. Reads the Terraform state file.
3. Queries the cloud provider (AWS, Azure, GCP, etc.).
4. Compares the desired state with the actual infrastructure.
5. Determines the required changes.
6. Displays the execution plan.

---

## Can you save a plan?

Yes.

```bash
terraform plan -out=tfplan
```

---

## Why save a plan?

Saving a plan ensures:
- The exact reviewed plan is applied.
- No unexpected changes occur between planning and applying.
- Better CI/CD workflows.
- Team approval before deployment.

Apply the saved plan:

```bash
terraform apply tfplan
```

---

# Terraform `apply`

## What is `terraform apply`?

`terraform apply` executes the Terraform configuration and makes the infrastructure match the desired state.

**Example:**

```bash
terraform apply
```

---

## What happens internally?

Terraform:
1. Reads configuration files.
2. Reads the state file.
3. Generates an execution plan.
4. Displays the plan (unless `-auto-approve` is used).
5. Calls cloud provider APIs.
6. Creates, updates, or deletes resources.
7. Updates the Terraform state file.

---

## How does Terraform know what to create?

Terraform compares:
- Configuration files (`.tf`)
- Current state file
- Actual infrastructure

The difference between these determines what needs to be created, updated, or deleted.

---

## Does apply always create resources?

No.

Depending on the execution plan, it can:
- Create resources
- Update resources
- Delete resources
- Make no changes

---

## Can apply update existing resources?

Yes.

Example:

```hcl
instance_type = "t2.micro"
```

Changing it to:

```hcl
instance_type = "t2.small"
```

will update the EC2 instance if the provider supports in-place updates.

---

## What happens if apply fails?

If an error occurs:
- Terraform stops execution.
- Successfully created resources remain.
- Failed resources are reported.
- The state file is updated for completed changes.
- You fix the issue and run `terraform apply` again.

---

# Terraform `destroy`

## What is `terraform destroy`?

`terraform destroy` removes all infrastructure managed by Terraform.

**Example:**

```bash
terraform destroy
```

---

## Difference between destroy and delete

| Destroy | Manual Delete |
|----------|---------------|
| Uses Terraform | Uses AWS Console or CLI |
| Updates the state file | Does not update Terraform state |
| Keeps infrastructure and state consistent | Can cause state drift |

---

## Can destroy remove all resources?

Yes.

It removes all resources tracked in the Terraform state file.

---

## What happens to the state file after destroy?

The state file still exists, but it no longer contains managed resources.

---

# Terraform `show`

## What is `terraform show`?

Displays detailed information about the Terraform state or a saved execution plan.

**Example:**

```bash
terraform show
```

---

## When is it used?

Used for:
- Viewing resource details
- Inspecting saved plans
- Troubleshooting infrastructure
- Viewing state information

---

## Can it display state information?

Yes.

It displays:
- Resource IDs
- Attributes
- Outputs
- Current state information

---

# Terraform `validate`

## What is `terraform validate`?

Checks whether the Terraform configuration is syntactically correct and internally consistent.

**Example:**

```bash
terraform validate
```

---

## Does validate contact AWS?

No.

It only validates the local configuration.

---

# Terraform `fmt`

## Why use `terraform fmt`?

Formats Terraform code according to HashiCorp's standard style.

**Example:**

```bash
terraform fmt
```

---

## What changes does it make?

It automatically:
- Fixes indentation
- Aligns equal signs
- Removes unnecessary spaces
- Makes formatting consistent

It does **not** change functionality.

---

# Terraform `version`

## What is `terraform version`?

Displays the installed Terraform version and provider versions.

**Example:**

```bash
terraform version
```

---

## Why is it useful?

It helps:
- Verify the installed Terraform version
- Troubleshoot compatibility issues
- Check provider versions

---

# Terraform `output`

## What is `terraform output`?

Displays output variables defined in the Terraform configuration.

**Example:**

```bash
terraform output
```

---

## Why use outputs?

Outputs expose useful information such as:
- EC2 public IP
- Load Balancer DNS
- Database endpoint
- VPC ID

Example:

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

Output:

```text
54.91.22.100
```

---

# Terraform State Commands

## What is `terraform state list`?

Lists all resources tracked in the Terraform state.

```bash
terraform state list
```

Example output:

```text
aws_instance.web
aws_vpc.main
aws_subnet.public
```

---

## What is `terraform state show`?

Displays detailed information about a specific resource in the state.

```bash
terraform state show aws_instance.web
```

Shows:
- Instance ID
- AMI
- Public IP
- Security Groups
- Tags

---

## What is `terraform state rm`?

Removes a resource from the Terraform state **without deleting the actual infrastructure**.

```bash
terraform state rm aws_instance.web
```

The resource continues to exist in AWS, but Terraform no longer manages it.

---

## When should state commands be used?

Use state commands carefully for:
- Troubleshooting
- State migration
- Removing orphaned resources
- Importing existing resources
- Fixing state inconsistencies

---

# Miscellaneous Interview Questions

## Difference between `terraform plan` and `terraform apply`

| terraform plan | terraform apply |
|----------------|-----------------|
| Previews changes | Executes changes |
| Does not modify infrastructure | Creates, updates, or deletes resources |
| Safe to review | Makes actual infrastructure changes |

---

## Difference between `terraform show` and `terraform output`

| terraform show | terraform output |
|----------------|------------------|
| Displays full state or saved plan | Displays only output variables |
| Detailed resource information | User-defined outputs only |

---

## Difference between `terraform fmt` and `terraform validate`

| terraform fmt | terraform validate |
|---------------|--------------------|
| Formats code | Validates syntax and configuration |
| Changes formatting | Does not modify files |
| Improves readability | Checks correctness |

---

## Difference between `terraform destroy` and `terraform apply`

| terraform apply | terraform destroy |
|-----------------|-------------------|
| Creates/updates infrastructure | Deletes infrastructure |
| Builds resources | Removes resources |

---

## Which command only checks syntax?

```bash
terraform validate
```

---

## Which command formats code?

```bash
terraform fmt
```

---

## Which command creates infrastructure?

```bash
terraform apply
```

---

## Which command previews changes?

```bash
terraform plan
```

---

## Which command deletes infrastructure?

```bash
terraform destroy
```

---

## Which command displays state?

```bash
terraform show
```

---

## Which command lists resources?

```bash
terraform state list
```

---

## Which command initializes providers?

```bash
terraform init
```

---

# Terraform Workflow

A typical Terraform workflow follows these steps:

### 1. Write the configuration

Create `.tf` files that define your infrastructure.

---

### 2. Initialize the project

```bash
terraform init
```

Downloads providers, modules, and configures the backend.

---

### 3. Format the code

```bash
terraform fmt
```

Ensures consistent formatting.

---

### 4. Validate the configuration

```bash
terraform validate
```

Checks syntax and internal consistency.

---

### 5. Preview changes

```bash
terraform plan
```

Shows what Terraform will create, update, or destroy.

---

### 6. Apply the changes

```bash
terraform apply
```

Creates or updates infrastructure and records it in the state file.

---

### 7. Inspect the deployment

```bash
terraform show
terraform output
```

View resource details and output values.

---

### 8. Manage the state (if required)

```bash
terraform state list
terraform state show
terraform state rm
```

Used for troubleshooting and advanced state management.

---

### 9. Destroy infrastructure

```bash
terraform destroy
```

Deletes all resources managed by Terraform.

---

# Quick Command Reference

| Command | Purpose |
|----------|---------|
| `terraform init` | Initialize providers and backend |
| `terraform fmt` | Format Terraform code |
| `terraform validate` | Validate configuration syntax |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Create or update infrastructure |
| `terraform show` | Display state or saved plan |
| `terraform output` | Display output variables |
| `terraform state list` | List managed resources |
| `terraform state show` | Show details of a resource |
| `terraform state rm` | Remove a resource from state |
| `terraform destroy` | Delete all managed infrastructure |
| `terraform version` | Show Terraform version |
