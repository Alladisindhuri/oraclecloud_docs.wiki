Safeguarding provider files in Oracle Cloud Infrastructure (OCI) is essential to ensure that sensitive credentials and configuration details remain secure, compliant, and auditable. These files often contain tenancy OCIDs, user OCIDs, API keys, and private keys, which, if exposed, could lead to unauthorized access and compromise of cloud resources. The primary objective is to:

Protect sensitive information: Prevent accidental leaks of credentials through repositories, logs, or shared environments.

Ensure compliance: Align with organizational and regulatory security standards for handling cloud authentication data.

Maintain least privilege: Enforce minimal access rights to reduce the risk of misuse or privilege escalation.

Prevent unauthorized access: Restrict file permissions and usage to authorized individuals and systems only.

Enable secure automation: Support CI/CD pipelines and infrastructure as code practices without exposing secrets.

Support key rotation and auditability: Facilitate regular credential rotation and ensure activities are traceable through OCI audit logs.

In summary, safeguarding provider files ensures that OCI credentials are managed responsibly, reducing risks while enabling secure, scalable, and compliant cloud operations.

## Best Practices for Safeguarding Provider Files in OCI
1. Avoid Hardcoding Secrets
- Never embed private keys, tenancy OCIDs, or passwords directly in the provider file.
- Instead, use environment variables or OCI Vault to store sensitive values.
2. Use Environment Variables
- Terraform supports environment variables for provider authentication
3. Do not commit sensitive files to Git Hub.

## Why we use .env files in OCI Terraform

.env files are commonly used to store environment variables, especially sensitive OCI credentials, outside Terraform code.

### Why .env is useful

✅ Keeps secrets out of Terraform files
✅ Easy to switch between environments (dev/test/prod)
✅ Works well with CI/CD pipelines
✅ Prevents accidental credential exposure in Git

⚠️ .env files should never be committed to Git
Use .gitignore

Example .env file:

<img width="1197" height="285" alt="image" src="https://github.com/user-attachments/assets/258f265c-5d07-4dc3-a5b3-9a0d8f9d78bd" />

## Why we use Terraform variables (variables.tf)
variables.tf defines inputs to your Terraform modules.

### Why variables.tf is important

✅ Makes code reusable and modular
✅ Avoids hardcoding values
✅ Improves readability and documentation
✅ Enables module-based architecture

Example Variable file:


<img width="782" height="731" alt="image" src="https://github.com/user-attachments/assets/3481987c-3492-4e00-b2aa-c52dafe9a1e1" />

Example Provider file after creating .env and variables.tf files:

<img width="1049" height="313" alt="image" src="https://github.com/user-attachments/assets/99ec5c53-2c9f-43ff-b394-a89dd2ed0b59" />

## Source . env command

When we run the terraform codes in terminal. 

use source .env command before running the current session to load environment variables.

<img width="1767" height="978" alt="image" src="https://github.com/user-attachments/assets/07851a64-a139-4fb2-80a3-686c259cd995" />


