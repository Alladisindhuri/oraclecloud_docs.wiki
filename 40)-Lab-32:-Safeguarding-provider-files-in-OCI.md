Here is the comprehensive documentation for Oracle Cloud Infrastructure (OCI), formatted specifically for a GitHub Wiki. It includes the logic, the code blocks, and the specific security Q&A scenario tailored for OCI.

🛡️ Safeguarding OCI Infrastructure with Terraform
This documentation outlines the professional standards for managing Oracle Cloud Infrastructure (OCI) credentials securely using the Three-File Architecture.

1. Objective: The "API Key Isolation" Principle
The primary goal of safeguarding OCI provider details is to protect the API Signing Key (RSA) and the Account Identifiers (OCIDs).

Key Protection: The .pem private key provides full programmatic access to your cloud; it must never be committed to Version Control.

Identity Isolation: Using variables ensures that your code is not tied to a single user or tenancy.

Audit Readiness: Keeping secrets out of the code allows for cleaner security audits and easier rotation of keys.

2. Why We Use These Files
📂 .env (The Credential Loader)
OCI requires five specific pieces of metadata to authenticate. The .env file stores these as environment variables. It specifically points to the local file path where your private key resides, rather than including the key's text in the code.

📂 variables.tf (The Blueprint)
This file defines the project-specific variables. It ensures Terraform validates that the Tenancy, User, Fingerprint, Region, and Key Path are all provided before attempting to connect to Oracle's APIs.

📂 provider.tf (The OCI Connector)
This file bridges your local environment to the OCI API. It uses the variables to define where to build resources and how to authenticate the session.

3. Implementation & Code Syntax
📂 File 1: .env

Note: Ensure your .pem key file is also added to .gitignore.

# .env - DO NOT COMMIT TO GIT

export TF_VAR_tenancy_ocid="ocid1.tenancy.oc1..aaaaaa..."

export TF_VAR_user_ocid="ocid1.user.oc1..aaaaaa..."

export TF_VAR_fingerprint="xx:xx:xx:xx:xx:xx:xx:xx"

export TF_VAR_region="us-ashburn-1"

export TF_VAR_private_key_path="path"

📂 File 2: variables.tf

variable "tenancy_ocid" {
  description = "OCI Tenancy OCID"
  type        = string
}

variable "user_ocid" {
  description = "OCI User OCID"
  type        = string
}

variable "fingerprint" {
  description = "Fingerprint of the OCI API Key"
  type        = string
}

variable "region" {
  description = "OCI Region"
  type        = string
}

variable "private_key_path" {
  description = "Local path to the OCI Private Key (.pem)"
  type        = string
}
📂 File 3: provider.tf

provider "oci" {
  tenancy_ocid     = var.tenancy_ocid
  user_ocid        = var.user_ocid
  fingerprint      = var.fingerprint
  region           = var.region
  private_key_path = var.private_key_path
}
4. Q & A Scenario: Security & Key Management
Q: Since the path to my RSA key is already hidden in the ignored .env file, why must I also add *.pem to my .gitignore?
The Answer:
This is a Defense in Depth strategy designed to prevent catastrophic security leaks caused by human error.

The "Map" vs. The "Treasure": The .env file is just a "map" that tells Terraform where to look for your key. The .pem file is the actual "treasure"—it is the secret key itself. If you only ignore .env, you have hidden the address, but the key is still "visible" to Git.

The "Accidental Move" Risk: Developers often move keys into the project folder temporarily for troubleshooting. If *.pem is not in your .gitignore, running git add . will immediately stage that private key for upload.

Git History Persistence: Once a .pem key is pushed to GitHub, it is compromised forever. Even if you delete it in a later commit, it remains in the Git history. Wildcard ignores (like *.pem) act as an automatic safety net to ensure this never happens.

5. Summary Workflow
To execute this setup, follow these steps in your terminal:

Load Secrets: source .env

Initialize: terraform init

Preview: terraform plan

⚠️ Final .gitignore Checklist
Plaintext

.env
*.pem
.terraform/
*.tfstate
*.tfstate.backup

Example Variable file:


<img width="782" height="731" alt="image" src="https://github.com/user-attachments/assets/3481987c-3492-4e00-b2aa-c52dafe9a1e1" />

Example Provider file after creating .env and variables.tf files:

<img width="1049" height="313" alt="image" src="https://github.com/user-attachments/assets/99ec5c53-2c9f-43ff-b394-a89dd2ed0b59" />

## Source . env command

When we run the terraform codes in terminal. 

use source .env command before running the current session to load environment variables.

<img width="1767" height="978" alt="image" src="https://github.com/user-attachments/assets/07851a64-a139-4fb2-80a3-686c259cd995" />


