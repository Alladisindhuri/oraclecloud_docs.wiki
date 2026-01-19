# 🛡️ OCI Best Practices: Removing Resource ID Hardcoding
This guide explains how to replace static OCIDs with dynamic references in Terraform to make your OCI infrastructure modular, secure, and portable.

## 1. The Strategy: Variables, Data Sources, and Attributes
To eliminate hardcoding, we use a three-tier approach:

* Variables: For values that change between environments (e.g., Tenancy OCID).

* Data Sources: To fetch existing OCI metadata (e.g., Availability Domains).

* Attributes: To link resources created within the same script (e.g., VCN to Subnet).

## 2. Tier 1: Input Variables
Instead of pasting an OCID directly into a resource block, define it in variables.tf.

❌ Incorrect (Hardcoded)
Terraform

resource "oci_core_vcn" "web_vcn" {

  # Hardcoded OCID - Code will fail in a different compartment

  compartment_id = "ocid1.compartment.oc1..aaaaaaaaxxx..." 

  cidr_block     = "10.0.0.0/16"

}

✅ Correct (Dynamic)

variables.tf

Terraform

variable "compartment_ocid" {
  type        = string
  description = "The OCID of the compartment where resources will be created"
}
main.tf

Terraform

resource "oci_core_vcn" "web_vcn" {
  compartment_id = var.compartment_ocid
  cidr_block     = "10.0.0.0/16"
}

## 3. Tier 2: Data Sources (Dynamic Lookups)

Use Data Sources to find IDs that already exist in your OCI Tenancy. This is the best way to handle Availability Domains and Images, which have different IDs in every region.

Example: Fetching Availability Domains

Terraform

# Automatically finds the ADs in your current region
data "oci_identity_availability_domains" "ads" {
  compartment_id = var.tenancy_ocid
}

resource "oci_core_instance" "web_server" {

  # References the first AD found in the list dynamically

  availability_domain = data.oci_identity_availability_domains.ads.availability_domains[0].name

  compartment_id      = var.compartment_ocid

  # ... rest of config

}

## 4. Tier 3: Implicit Dependencies (Attribute Reference)

When creating a network, never type the VCN OCID into the Subnet block. Reference the resource name instead.

Example: Connecting Subnet to VCN

Terraform

resource "oci_core_vcn" "prod_vcn" {

  cidr_block     = "10.0.0.0/16"

  compartment_id = var.compartment_ocid

  display_name   = "production-vcn"

}


resource "oci_core_subnet" "public_subnet" {

  # DYNAMIC REFERENCE: Uses the ID generated during the run

  vcn_id         = oci_core_vcn.prod_vcn.id

  cidr_block     = "10.0.1.0/24"

  compartment_id = var.compartment_ocid

}

## 5. Q & A Scenario: The "Why" and "How"

Q: Why shouldn't I just copy-paste the OCID from the OCI Console into my code?

A:
Copy-pasting leads to three major failures:

* Orphaned Resources: Terraform cannot track the relationship between resources if you use strings. If you delete the VCN, Terraform won't know it needs to delete the Subnet first.

* Environment Locking: Your code becomes "locked" to your specific OCI account. If a teammate tries to run it in their compartment, it will fail with a 404 Not Found error.

* Maintenance Nightmare: If you rotate your compartment or recreate a VCN, you have to find and replace that OCID string in dozens of files. With variables, you change it in one place (the .env or .tfvars file).

## 6. Security Checklist for Wiki

* No OCIDs in main.tf: All IDs should be var.name or data.name.

* Use file() for keys: Reference .pem paths in .env, not the key content in the code.

* Sensitive Flags: Mark OCID variables as sensitive = true in variables.tf to keep logs clean.