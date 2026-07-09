# Terraform Variables - Complete Interview Guide

## 1. What are Variables?

Variables are placeholders used to store values that Terraform can use during execution.

Instead of hardcoding values, we define variables.

### Example

```hcl
variable "instance_type" {
  type = string
}
```

### Usage

```hcl
resource "aws_instance" "web" {
  instance_type = var.instance_type
}
```

---

# 2. Why are Variables Used?

Variables make Terraform code:

- Reusable
- Flexible
- Easier to maintain
- Environment independent

### Without variables

```hcl
instance_type = "t2.micro"
```

### With variables

```hcl
instance_type = var.instance_type
```

Now different environments can use different values.

---

# 3. Types of Variables

Terraform supports:

- String
- Number
- Boolean
- List
- Map
- Object
- Tuple
- Set

---

# 4. What is a String Variable?

Stores text.

```hcl
variable "region" {
  type = string
}
```

### Value

```hcl
region = "us-east-1"
```

---

# 5. What is a Number Variable?

Stores numeric values.

```hcl
variable "disk_size" {
  type = number
}
```

### Example

```hcl
disk_size = 100
```

---

# 6. What is a Boolean Variable?

Stores `true` or `false`.

```hcl
variable "enable_monitoring" {
  type = bool
}
```

### Example

```hcl
enable_monitoring = true
```

---

# 7. What is a List?

Stores multiple ordered values.

```hcl
variable "subnets" {
  type = list(string)
}
```

### Example

```hcl
subnets = [
  "subnet-1",
  "subnet-2"
]
```

### Access

```hcl
var.subnets[0]
```

---

# 8. What is a Map?

Stores key-value pairs.

```hcl
variable "tags" {
  type = map(string)
}
```

### Example

```hcl
tags = {
  Name = "WebServer"
  Env  = "Dev"
}
```

### Access

```hcl
var.tags["Name"]
```

---

# 9. What is an Object?

Stores multiple attributes of different types.

```hcl
variable "server" {
  type = object({
    name = string
    cpu  = number
  })
}
```

### Example

```hcl
server = {
  name = "web"
  cpu  = 2
}
```

### Access

```hcl
var.server.name
```

---

# 10. What is a Tuple?

Ordered collection with fixed types.

```hcl
tuple([
  string,
  number,
  bool
])
```

### Example

```hcl
["web", 2, true]
```

---

# 11. What is a Set?

Stores unique values.

Duplicates are removed.

```hcl
variable "ports" {
  type = set(number)
}
```

### Example

Input:

```hcl
[80, 443, 80]
```

Terraform stores:

```text
80
443
```

---

# 12. What is a Default Value?

Used when no value is provided.

```hcl
variable "instance_type" {
  default = "t2.micro"
}
```

---

# 13. How do you Declare Variables?

```hcl
variable "region" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}
```

---

# 14. How do you Use Variables?

```hcl
var.region

var.instance_type
```

Inside resources:

```hcl
ami = var.ami_id
```

---

# 15. What is `terraform.tfvars`?

Stores values for variables.

### Example

```hcl
region        = "us-east-1"
instance_type = "t2.micro"
```

Terraform automatically loads it.

---

# 16. What is `terraform.tfvars.json`?

JSON version of `terraform.tfvars`.

### Example

```json
{
  "region": "us-east-1",
  "instance_type": "t2.micro"
}
```

---

# 17. What is `*.auto.tfvars`?

Any file ending with:

```text
*.auto.tfvars
```

is automatically loaded.

### Example

```text
dev.auto.tfvars
prod.auto.tfvars
```

---

# 18. What is Variable Precedence?

Terraform resolves variable values using the following order (highest precedence first):

1. `-var`
2. `-var-file`
3. `TF_VAR_*` environment variables
4. `terraform.tfvars`
5. `terraform.tfvars.json`
6. `*.auto.tfvars` / `*.auto.tfvars.json`
7. Default values

> **Interview Tip:** Higher-precedence values override lower-precedence values.

---

# 19. How do you Pass Variables from the Command Line?

```bash
terraform apply -var="region=us-east-1"
```

### Multiple variables

```bash
terraform apply \
  -var="region=us-east-1" \
  -var="instance_type=t2.micro"
```

---

# 20. How do you Use Environment Variables?

### Linux/macOS

```bash
export TF_VAR_region=us-east-1
```

### Windows PowerShell

```powershell
$env:TF_VAR_region="us-east-1"
```

Terraform automatically picks them up.

---

# 21. What is `TF_VAR_name`?

Terraform reads any environment variable starting with:

```text
TF_VAR_
```

### Example

```bash
export TF_VAR_username=admin
```

Terraform variable:

```hcl
variable "username" {}
```

Terraform receives:

```text
admin
```

---

# 22. Difference Between Variables and Locals

| Variables | Locals |
|-----------|--------|
| Input values | Internal values |
| User provides values | Calculated inside Terraform |
| Can be overridden | Cannot be overridden |

### Example

```hcl
locals {
  full_name = "${var.env}-server"
}
```

---

# 23. Difference Between Variables and Outputs

### Variables

Input values.

```hcl
variable "region" {}
```

### Outputs

Return values after Terraform completes.

```hcl
output "instance_ip" {
  value = aws_instance.web.public_ip
}
```

---

# 24. Can Variables be Optional?

Yes.

By providing default values.

```hcl
default = "t2.micro"
```

---

# 25. Can Variables be Sensitive?

Yes.

```hcl
variable "password" {
  sensitive = true
}
```

Terraform hides sensitive values in CLI output where possible.

---

# 26. What are Validation Rules?

Validation ensures valid input.

```hcl
variable "age" {
  type = number

  validation {
    condition     = var.age > 18
    error_message = "Age must be above 18."
  }
}
```

---

# 27. What are Nullable Variables?

Allow variables to accept `null`.

```hcl
nullable = true
```

Default:

```text
true
```

---

# 28. What is Variable Type Checking?

Terraform verifies that provided values match the declared type.

Example:

```hcl
variable "cpu" {
  type = number
}
```

Wrong:

```hcl
cpu = "two"
```

Terraform returns a type error.

---

# 29. What is Input Validation?

Checks whether input satisfies custom rules.

```hcl
validation {
  condition     = contains(["dev", "qa", "prod"], var.environment)
  error_message = "Invalid environment."
}
```

---

# 30. What Happens if a Variable Isn't Provided?

If there is:

- No default value
- No `terraform.tfvars`
- No environment variable
- No command-line value

Terraform prompts:

```text
var.region

Enter value:
```

In non-interactive environments, Terraform fails with an error.

---

# 31. Can One Variable Reference Another?

No.

This is **not allowed**:

```hcl
variable "env" {
  default = var.environment
}
```

Instead, use `locals`.

```hcl
locals {
  env = var.environment
}
```

---

# 32. Best Practices

- Always define the variable type.
- Add descriptions.
- Use validation where appropriate.
- Mark passwords as `sensitive`.
- Use `tfvars` files for environments.
- Never hardcode secrets.
- Use `locals` for computed values.
- Use meaningful variable names.

---

# 33. What are Complex Variables?

Variables containing multiple data types.

Example:

```hcl
variable "servers" {
  type = list(object({
    name = string
    cpu  = number
  }))
}
```

---

# 34. What is a Nested Object?

An object inside another object.

```hcl
variable "network" {
  type = object({
    vpc = object({
      cidr = string
      name = string
    })
  })
}
```

---

# 35. Scenario: Missing Variable Value

Variable:

```hcl
variable "region" {}
```

Run:

```bash
terraform apply
```

Terraform asks:

```text
Enter value:
```

Or fails in automation.

### Solutions

- Use `terraform.tfvars`
- Provide a default value
- Use `-var`
- Use `TF_VAR_*`

---

# 36. Scenario: Wrong Variable Type

Variable:

```hcl
type = number
```

Input:

```hcl
disk = "100GB"
```

Terraform returns:

```text
Invalid value for variable
```

---

# 37. Scenario: Sensitive Password Variable

```hcl
variable "db_password" {
  sensitive = true
}
```

Pass using:

```bash
export TF_VAR_db_password="Secret123"
```

Terraform hides the value in output where supported.

---

# 38. Scenario: Multiple Environments

Directory:

```text
terraform.tfvars
dev.tfvars
qa.tfvars
prod.tfvars
```

Deploy development:

```bash
terraform apply -var-file=dev.tfvars
```

Deploy production:

```bash
terraform apply -var-file=prod.tfvars
```

---

# 39. Interview Coding Question

## Question

Create variables for:

- Region
- Instance Type
- Tags
- Enable Monitoring

### Solution

```hcl
variable "region" {
  type = string
}

variable "instance_type" {
  type    = string
  default = "t2.micro"
}

variable "enable_monitoring" {
  type    = bool
  default = true
}

variable "tags" {
  type = map(string)

  default = {
    Name = "Web"
    Env  = "Dev"
  }
}
```

### Usage

```hcl
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = var.instance_type

  monitoring = var.enable_monitoring

  tags = var.tags
}
```

---

# 40. Explain Variable Loading Order

Terraform resolves variable values in the following order (highest precedence first):

| Priority | Source |
|----------|--------|
| 1 | `-var` command-line option |
| 2 | `-var-file` |
| 3 | `TF_VAR_*` environment variables |
| 4 | `terraform.tfvars` |
| 5 | `terraform.tfvars.json` |
| 6 | `*.auto.tfvars` / `*.auto.tfvars.json` (loaded automatically; multiple files are processed in lexical order) |
| 7 | `default` value in the variable block |

If the same variable is defined in multiple places, Terraform uses the value from the **highest-precedence source**.
