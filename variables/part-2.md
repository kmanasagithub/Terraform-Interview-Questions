# Terraform Variables (`terraform.tfvars`, `*.auto.tfvars`) and Locals

## What is `terraform.tfvars`?

`terraform.tfvars` is a file used to assign values to input variables defined in your Terraform configuration.

Instead of entering variable values manually every time you run Terraform, you store them in this file.

### Example

#### `variables.tf`

```hcl
variable "region" {
  type = string
}

variable "instance_type" {
  type = string
}

variable "environment" {
  type = string
}
```

#### `terraform.tfvars`

```hcl
region        = "us-east-1"
instance_type = "t2.micro"
environment   = "dev"
```

#### `main.tf`

```hcl
resource "aws_instance" "web" {
  ami           = "ami-1234567890abcdef0"
  instance_type = var.instance_type

  tags = {
    Environment = var.environment
  }
}
```

When you run:

```bash
terraform plan
```

Terraform automatically loads `terraform.tfvars`, so you don't need to provide the values manually.

---

## Why use `terraform.tfvars`?

It helps you:

- Keep values separate from your Terraform code.
- Reuse the same configuration for different environments.
- Avoid typing values every time you run Terraform.
- Make the configuration easier to maintain.

---

## Without `terraform.tfvars`

Terraform prompts for required variables if they don't have default values.

```bash
$ terraform plan

var.region
  Enter a value:
```

---

## With `terraform.tfvars`

Terraform automatically uses the values.

```bash
terraform plan
```

No prompts appear.

---

## Typical Project Structure

```text
project/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
```

---

# Can you have multiple `.tfvars` files?

Yes.

For example:

```text
dev.tfvars
qa.tfvars
prod.tfvars
```

Specify one explicitly:

```bash
terraform apply -var-file=dev.tfvars
```

or

```bash
terraform apply -var-file=prod.tfvars
```

This is a common approach for managing different environments.

---

## Interview Answer (30 seconds)

> `terraform.tfvars` is a special Terraform file used to provide values for input variables. Terraform automatically loads this file during execution, so you don't need to pass variable values manually. It helps separate configuration values from the Terraform code and makes it easy to manage different environments such as development, testing, and production.

---

# Difference Between `terraform.tfvars` and `*.auto.tfvars`

This is a very common interview question.

## Comparison

| Feature | `terraform.tfvars` | `*.auto.tfvars` |
|----------|--------------------|-----------------|
| Automatically loaded | ✅ Yes | ✅ Yes |
| File name | Must be `terraform.tfvars` | Any name ending with `.auto.tfvars` |
| Number of files | Typically one | Can have multiple |
| Best use | Default project variables | Environment- or team-specific variables |
| Custom names allowed | ❌ No | ✅ Yes (`dev.auto.tfvars`, `prod.auto.tfvars`) |

---

## `terraform.tfvars`

This is the default variable file that Terraform automatically loads.

Example:

```hcl
# terraform.tfvars

region = "us-east-1"
instance_type = "t2.micro"
```

Run:

```bash
terraform plan
```

Terraform automatically uses the values from `terraform.tfvars`.

---

## `*.auto.tfvars`

Terraform also automatically loads any file whose name ends with `.auto.tfvars`.

Examples:

```text
dev.auto.tfvars
prod.auto.tfvars
network.auto.tfvars
database.auto.tfvars
```

Example:

```hcl
# dev.auto.tfvars

environment = "dev"
instance_type = "t2.micro"
```

Terraform loads it automatically without needing:

```bash
terraform apply -var-file=dev.auto.tfvars
```

---

## Example Project

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── terraform.tfvars
├── dev.auto.tfvars
├── network.auto.tfvars
```

Running:

```bash
terraform apply
```

Terraform automatically reads:

- `terraform.tfvars`
- `dev.auto.tfvars`
- `network.auto.tfvars`

If multiple `*.auto.tfvars` files exist, Terraform loads them in **lexical (alphabetical)** order.

If the same variable is defined in more than one automatically loaded file, the value from the file loaded later overrides the earlier one.

---

## When Should You Use Each?

### Use `terraform.tfvars` when:

- You have one primary set of variable values.
- You're working on a simple project.
- You want the conventional default file.

### Use `*.auto.tfvars` when:

- You want to split variables by purpose.
- Different teams manage different configuration files.
- You want multiple automatically loaded variable files.

---

## Important Interview Point

Many people think:

> `dev.auto.tfvars` means Terraform automatically selects it for the development environment.

❌ That's incorrect.

Terraform does **not** know that `dev.auto.tfvars` is for development.

It simply loads **every** file ending in `.auto.tfvars`.

If both exist:

```text
dev.auto.tfvars
prod.auto.tfvars
```

Terraform loads **both**, which can lead to unexpected overrides.

For environment-specific deployments, it's better to explicitly choose the variable file:

```bash
terraform apply -var-file=dev.tfvars
```

or

```bash
terraform apply -var-file=prod.tfvars
```

This makes it clear which environment is being used.

---

## Interview Answer (1 minute)

> `terraform.tfvars` is the default variable file that Terraform automatically loads. `*.auto.tfvars` files are also loaded automatically, but they can have any filename as long as they end with `.auto.tfvars`. The main advantage of `*.auto.tfvars` is that you can organize variables across multiple files. However, if multiple auto-loaded files define the same variable, the value from the file loaded later overrides the earlier one. For environment-specific deployments, many teams prefer using `-var-file` to explicitly select the correct configuration.

---

# Terraform Locals

`locals` in Terraform are **named values that you define once and reuse throughout your configuration**.

They are used for **calculating or simplifying values**, not for accepting user input.

Think of it this way:

- **Variables (`variable`)** → Input from the user.
- **Locals (`locals`)** → Internal values computed by Terraform.
- **Outputs (`output`)** → Values returned after Terraform runs.

---

## Syntax

```hcl
locals {
  environment  = "dev"
  instance_name = "dev-web-server"
}
```

Use them with:

```hcl
local.environment
local.instance_name
```

---

## Example 1: Simple Local

```hcl
locals {
  project = "ecommerce"
}
```

Use it:

```hcl
resource "aws_s3_bucket" "bucket" {
  bucket = local.project
}
```

---

## Example 2: Using Variables with Locals

```hcl
variable "environment" {
  type = string
}

locals {
  instance_name = "${var.environment}-web"
}
```

If:

```hcl
environment = "dev"
```

Then:

```text
local.instance_name = "dev-web"
```

Use it:

```hcl
resource "aws_instance" "web" {
  tags = {
    Name = local.instance_name
  }
}
```

---

## Example 3: Avoid Repeating Values

### Without Locals

```hcl
resource "aws_instance" "web1" {
  tags = {
    Environment = var.environment
  }
}

resource "aws_instance" "web2" {
  tags = {
    Environment = var.environment
  }
}
```

### With Locals

```hcl
locals {
  common_tags = {
    Environment = var.environment
    Owner       = "DevOps"
  }
}

resource "aws_instance" "web1" {
  tags = local.common_tags
}

resource "aws_instance" "web2" {
  tags = local.common_tags
}
```

This reduces duplication and makes updates easier.

---

# Difference Between Variables and Locals

| Variables | Locals |
|------------|--------|
| Accept input from users | Defined inside Terraform |
| Can be overridden | Cannot be overridden |
| Declared using `variable` | Declared using `locals` |
| Accessed as `var.name` | Accessed as `local.name` |

Example:

```hcl
variable "environment" {
  default = "dev"
}

locals {
  app_name = "${var.environment}-app"
}
```

Use:

```hcl
tags = {
  Name = local.app_name
}
```

---

## Can Locals Reference Variables?

✅ Yes

```hcl
variable "region" {
  default = "us-east-1"
}

locals {
  deployment_region = var.region
}
```

---

## Can Variables Reference Locals?

❌ No

Invalid:

```hcl
variable "name" {
  default = local.app_name
}
```

Terraform does not allow variables to depend on locals because variables are processed before locals are evaluated.

---

## Interview Example

```hcl
variable "environment" {
  default = "prod"
}

locals {
  bucket_name = "${var.environment}-backup-bucket"
}

resource "aws_s3_bucket" "backup" {
  bucket = local.bucket_name
}
```

If:

```text
environment = "prod"
```

The bucket name becomes:

```text
prod-backup-bucket
```

---

# Common Interview Questions

### Q1. Why do we use locals?

**Answer:**  
To avoid repeating the same values, simplify expressions, and create derived values from variables or resource attributes.

---

### Q2. Can locals be changed by users?

**Answer:**  
No. Locals are internal to the Terraform configuration and cannot be overridden by users.

---

### Q3. Can locals reference variables?

**Answer:**  
Yes.

Example:

```hcl
locals {
  full_name = "${var.environment}-server"
}
```

---

### Q4. Can locals reference other locals?

**Answer:**  
Yes.

```hcl
locals {
  env         = "dev"
  bucket_name = "${local.env}-bucket"
}
```

---

## Interview Answer (30 seconds)

> **Locals are internal named values in Terraform used to store computed or reusable expressions. They help reduce code duplication and improve readability. Unlike variables, locals are not provided by users and cannot be overridden. They are declared in a `locals` block and accessed using `local.<name>`. A common use case is building resource names or defining common tags shared across multiple resources.**
