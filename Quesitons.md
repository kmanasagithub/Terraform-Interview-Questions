Yes. Topic-wise preparation is the best way to build strong interview notes. Below is a structured list of interview questions organized by topic. **Don't memorize the answers first—try answering each question yourself, then write the answer in your notes.**

---

# Terraform Interview Questions (Topic Wise)

# 1. Terraform Basics (30 Questions)

### Introduction

1. What is Terraform?
2. Who developed Terraform?
3. Why is Terraform used?
4. What is Infrastructure as Code (IaC)?
5. Why is IaC important?
6. What problems does Terraform solve?
7. What are the advantages of Terraform?
8. What are the limitations of Terraform?
9. Which cloud providers does Terraform support?
10. What language does Terraform use?

### Architecture

11. What is HCL?
12. What is a Provider?
13. What is a Resource?
14. What is a Data Source?
15. What is a Backend?
16. What is a State File?
17. What is a Module?
18. What is a Workspace?
19. What are Variables?
20. What are Outputs?

### Concepts

21. What is Desired State?
22. What is Current State?
23. What is Infrastructure Drift?
24. What is Idempotency?
25. What is Declarative Programming?
26. How is Terraform different from scripting?
27. How does Terraform know what to create?
28. Can Terraform manage existing infrastructure?
29. What files are created after running Terraform?
30. Explain the complete Terraform architecture.

---

# 2. Terraform Installation & Initialization (25 Questions)

1. How do you install Terraform?
2. How do you verify Terraform installation?
3. What is `terraform init`?
4. Why is `terraform init` required?
5. What happens internally when you run `terraform init`?
6. Which folder is created after `terraform init`?
7. What is stored inside the `.terraform` folder?
8. Does `terraform init` create infrastructure?
9. Can you run `terraform apply` without `terraform init`?
10. Can you run `terraform init` multiple times?
11. When should you run `terraform init` again?
12. What happens if you change providers?
13. What happens if you add a module?
14. What happens if the provider version changes?
15. What is a provider plugin?
16. Where are provider plugins downloaded?
17. How does Terraform download providers?
18. What happens if the internet is unavailable during `init`?
19. What are provider version constraints?
20. How do you upgrade providers?
21. Difference between initialization and execution?
22. What is dependency installation?
23. What is provider caching?
24. Explain the complete initialization workflow.
25. Interview scenario: `terraform init` fails. What will you check?

---

# 3. Terraform Commands (50 Questions)

## terraform init

1. What is `terraform init`?
2. Why do we use it?
3. Can it create resources?

## terraform plan

4. What is `terraform plan`?
5. Why is it important?
6. Does it modify infrastructure?
7. What symbols (+, -, ~) appear in the plan output?
8. How does Terraform generate the execution plan?
9. Can you save a plan?
10. Why save a plan?

## terraform apply

11. What is `terraform apply`?
12. What happens internally?
13. How does Terraform know what to create?
14. Does apply always create resources?
15. Can apply update existing resources?
16. What happens if apply fails?

## terraform destroy

17. What is `terraform destroy`?
18. Difference between destroy and delete?
19. Can destroy remove all resources?
20. What happens to the state file after destroy?

## terraform show

21. What is `terraform show`?
22. When is it used?
23. Can it display state information?

## terraform validate

24. What is `terraform validate`?
25. Does validate contact AWS?

## terraform fmt

26. Why use `terraform fmt`?
27. What changes does it make?

## terraform version

28. What is `terraform version`?
29. Why is it useful?

## terraform output

30. What is `terraform output`?
31. Why use outputs?

## terraform graph

32. What is `terraform graph`?
33. Why is it useful?

## terraform state

34. What is `terraform state list`?
35. What is `terraform state show`?
36. What is `terraform state rm`?
37. When should state commands be used?

## Miscellaneous

38. Difference between `plan` and `apply`.
39. Difference between `show` and `output`.
40. Difference between `fmt` and `validate`.
41. Difference between `destroy` and `apply`.
42. Which command only checks syntax?
43. Which command formats code?
44. Which command creates infrastructure?
45. Which command previews changes?
46. Which command deletes infrastructure?
47. Which command displays state?
48. Which command lists resources?
49. Which command initializes providers?
50. Explain the Terraform workflow using commands.

---

# 4. Variables (40 Questions)

1. What are variables?
2. Why are variables used?
3. Types of variables?
4. What is a string variable?
5. What is a number variable?
6. What is a boolean variable?
7. What is a list?
8. What is a map?
9. What is an object?
10. What is a tuple?
11. What is a set?
12. What is a default value?
13. How do you declare variables?
14. How do you use variables?
15. What is `terraform.tfvars`?
16. What is `terraform.tfvars.json`?
17. What is `auto.tfvars`?
18. What is variable precedence?
19. How do you pass variables from the command line?
20. How do you use environment variables?
21. What is `TF_VAR_name`?
22. Difference between variables and locals.
23. Difference between variables and outputs.
24. Can variables be optional?
25. Can variables be sensitive?
26. What are validation rules?
27. What are nullable variables?
28. What is variable type checking?
29. What is input validation?
30. What happens if a variable isn't provided?
31. Can one variable reference another?
32. Best practices for variables?
33. What are complex variables?
34. What is a nested object?
35. Scenario: Missing variable value.
36. Scenario: Wrong variable type.
37. Scenario: Sensitive password variable.
38. Scenario: Multiple environments.
39. Interview coding question on variables.
40. Explain variable loading order.

---

# 5. Modules (35 Questions)

1. What is a module?
2. Why use modules?
3. Types of modules?
4. Root module?
5. Child module?
6. Remote module?
7. Local module?
8. Public module?
9. Private module?
10. Module structure?
11. Files inside a module?
12. How do you call a module?
13. How do you pass variables to modules?
14. How do you return outputs?
15. Can modules call modules?
16. Module versioning?
17. Module registry?
18. Difference between root and child modules?
19. Module dependencies?
20. Reusability?
21. Module lifecycle?
22. Best practices?
23. Folder structure?
24. Common mistakes?
25. Can modules have providers?
26. Can modules have outputs?
27. Module source types?
28. Local vs remote modules?
29. GitHub modules?
30. Registry modules?
31. Scenario: Multiple EC2 creation.
32. Scenario: Team project.
33. Scenario: Production deployment.
34. Module interview coding question.
35. Explain module architecture.

---

# 6. State File (40 Questions)

1. What is a state file?
2. Why is it important?
3. Why does Terraform maintain state?
4. Where is the state stored?
5. What is `terraform.tfstate`?
6. What is `terraform.tfstate.backup`?
7. What information is stored?
8. Can you edit the state manually?
9. Why is manual editing risky?
10. What happens if the state file is deleted?
11. How does Terraform compare states?
12. What is state refresh?
13. What is state drift?
14. How does drift occur?
15. Can Terraform detect drift?
16. Local state?
17. Remote state?
18. Advantages of remote state?
19. State migration?
20. State security?
21. State encryption?
22. Sensitive data in state?
23. State locking?
24. Backend and state?
25. State consistency?
26. State backup?
27. State recovery?
28. State versioning?
29. State list?
30. State show?
31. State move?
32. State remove?
33. State pull?
34. State push?
35. State replace-provider?
36. State import?
37. Scenario: Lost state.
38. Scenario: Corrupted state.
39. Scenario: Two developers.
40. Explain the lifecycle of a state file.

---

# 7. State Locking (25 Questions)

1. What is state locking?
2. Why is locking required?
3. How does Terraform lock the state?
4. What problems occur without locking?
5. What happens if two users run `apply`?
6. What is concurrent modification?
7. What is state corruption?
8. Which backends support locking?
9. How does remote locking work?
10. What happens when Terraform cannot obtain a lock?
11. What is `force-unlock`?
12. When should you use `force-unlock`?
13. Risks of `force-unlock`?
14. Lock timeout?
15. Lock ID?
16. Lock release?
17. Local vs remote locking?
18. Locking in AWS?
19. Locking in Azure?
20. Locking in GCP?
21. Team collaboration?
22. Best practices?
23. Common interview scenario.
24. Troubleshooting locking issues.
25. Explain the locking workflow.

---

# 8. Workspaces (30 Questions)

1. What is a workspace?
2. Why use workspaces?
3. Default workspace?
4. How do you create a workspace?
5. How do you switch workspaces?
6. How do you delete a workspace?
7. How do you list workspaces?
8. How do you show the current workspace?
9. How are state files separated?
10. Workspace directory structure?
11. Workspaces vs folders?
12. Workspaces vs modules?
13. Development workspace?
14. Production workspace?
15. Testing workspace?
16. Can variables differ per workspace?
17. Can outputs differ?
18. How do workspaces isolate resources?
19. Limitations of workspaces?
20. Best practices?
21. Naming conventions?
22. Scenario: Dev and Prod.
23. Scenario: Multiple teams.
24. Scenario: Separate databases.
25. Scenario: Shared modules.
26. Workspace commands.
27. Workspace lifecycle.
28. Workspace architecture.
29. Common interview mistakes.
30. Explain workspaces with an example.

---

# 9. Interview Scenario-Based Questions (30 Questions)

1. `terraform apply` failed halfway. What happens?
2. Someone manually deleted an EC2 instance. What will Terraform do?
3. You accidentally deleted the state file. What next?
4. Two developers run `terraform apply` simultaneously.
5. Provider download failed during `init`.
6. Module source is incorrect.
7. Variable value is missing.
8. Wrong variable type is provided.
9. Workspace selected incorrectly.
10. State file becomes corrupted.
11. Resource already exists in AWS.
12. Someone manually changed an EC2 instance type.
13. AWS credentials are invalid.
14. State lock isn't released.
15. `terraform destroy` deletes the wrong resources.
16. Provider version mismatch.
17. Module version conflict.
18. Plan shows unexpected changes.
19. Resource dependency issue.
20. Duplicate resource names.
21. Remote backend is unavailable.
22. `terraform fmt` changes many files.
23. Sensitive values appear in the state file.
24. Lost backend configuration.
25. Need to move resources to a module.
26. Need separate Dev and Prod environments.
27. Need to share outputs between projects.
28. Team collaboration best practices.
29. CI/CD pipeline with Terraform.
30. Explain the end-to-end Terraform lifecycle in a real project.

---

This question bank contains **300+ interview questions** and covers nearly every topic a **fresher or 0–2 years DevOps/Cloud Engineer** candidate is likely to be asked. After these, you can move on to advanced topics such as **providers, backends, lifecycle meta-arguments, provisioners, `count` and `for_each`, functions, expressions, dependency graphs, `import`, `taint`, remote state, and CI/CD integration with Terraform**.
