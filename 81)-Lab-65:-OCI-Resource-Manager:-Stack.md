# OCI Resource Manager

## Create a Block Volume through Stack and attach it to the instance

Create a folder in local for blockVolume and create different files in it like

*blockVolume.tf
```
# Create Block Volume
resource "oci_core_volume" "block_volume" {
  availability_domain = var.availability_domain
  compartment_id      = var.compartment_id

  display_name = var.volume_display_name
  size_in_gbs  = var.volume_size_in_gbs
}

# Attach Volume
resource "oci_core_volume_attachment" "volume_attach" {
  attachment_type = var.attachment_type

  instance_id = var.instance_id
  volume_id   = oci_core_volume.block_volume.id

  display_name = var.attachment_display_name
}

// Data source to fetch instance details like availability domain and compartment ID to avoid hardcoding these values in terraform.tfvars
// This can we created in a separate file (e.g., data.tf).
//since practising and i am hardcoding the instance_id in terraform.tfvars, i am creating it here for simplicity.
// In production, it's better to avoid hardcoding values and use data sources or variables instead.

data "oci_core_instance" "vm" {
  instance_id = var.instance_id
}
```
* variables.tf
```
variable "availability_domain" {
  description = "The availability domain where the block volume will be created."
  type        = string

}
variable "compartment_id" {
  description = "The OCID of the compartment where the block volume will be created."
  type        = string
  
}

variable "volume_display_name" {
  description = "The display name for the block volume."
  type        = string
}

variable "volume_size_in_gbs" {
  description = "The size of the block volume in GBs."
  type        = number
}

variable "attachment_type" {
  description = "The type of attachment for the block volume (e.g., 'iscsi', 'paravirtualized')."
  type        = string
}

variable "instance_id" {
  description = "The OCID of the instance to which the block volume will be attached."
  type        = string
}

variable "attachment_display_name" {
  description = "The display name for the block volume attachment."
  type        = string
}

variable "region" {
    description = "The OCI region where resources will be created."
    type        = string
}

```
* terraform.tfvars
```
availability_domain = data.oci_core_instance.vm.availability_domain
compartment_id = data.oci_core_instance.vm.compartment_id
volume_display_name = "flipInstanceBlockVolume"
volume_size_in_gbs = 50
attachment_type = "iscsi"
instance_id = "ocid1.instance.oc1.iad.anuwcljsnzgirfacugxp5bu7hj3oii6ida3k2iqvamncgqnycczk6e3fwrda"
attachment_display_name = "flipInstanceBlockVolumeAttachment"
region = "us-ashburn-1"
```
* outputs.tf
```
output "volume_id" {
  value = oci_core_volume.block_volume.id
}

output "attachment_state" {
  value = oci_core_volume_attachment.volume_attach.state
}
```
* provider.tf
```
provider "oci" {
  region = var.region
}
```
Save all the files and compress the files.

<img width="880" height="360" alt="image" src="https://github.com/user-attachments/assets/e205fe1a-2f41-4d10-aced-12afad7e71ac" />

## Creation of Stack

1. Go to Navigational Menu -> Click on Developer Services -> Click on Resource Manager.

<img width="1924" height="582" alt="image" src="https://github.com/user-attachments/assets/6de77833-63d2-4be8-9802-29cfe0c1b0b3" />

2. Click on Stacks.

<img width="1909" height="504" alt="image" src="https://github.com/user-attachments/assets/7a4d8441-b6f5-43c9-9d86-9d4f179a23b5" />

3. Click on Create Stack. we need t upload files in My configuration.

<img width="1874" height="882" alt="image" src="https://github.com/user-attachments/assets/baa0debd-de8a-4133-afe0-741406141b40" />

4. Select MyConfiguration, Zip file and upload Zip file. Select the terraform version, Tags. Click on Next.

<img width="1820" height="1065" alt="image" src="https://github.com/user-attachments/assets/fc864a4b-2b8f-4ca0-962d-8ea98157c424" />

<img width="1913" height="868" alt="image" src="https://github.com/user-attachments/assets/47dae576-6511-4cd6-8b07-77afd90ac54f" />

5. Check the input variables. Check all the input values.

<img width="1377" height="835" alt="image" src="https://github.com/user-attachments/assets/4e2c49da-1601-4f14-be88-84d67f7772b3" />

6. Click on Next.

<img width="1507" height="1014" alt="image" src="https://github.com/user-attachments/assets/e10a3966-4586-41e8-bd77-e47c9126b590" />
<img width="1919" height="874" alt="image" src="https://github.com/user-attachments/assets/c296c664-e52c-41aa-8f2a-ef1df88b8c00" />
<img width="1919" height="839" alt="image" src="https://github.com/user-attachments/assets/991982a4-961b-4ac7-a5dd-d1cf367e9c3a" />

7. Click on Actions.

<img width="1918" height="753" alt="image" src="https://github.com/user-attachments/assets/650e71b8-de87-4918-b23f-b85481940e96" />

8. Click on Plan.

<img width="1899" height="865" alt="image" src="https://github.com/user-attachments/assets/6be2a619-8f05-4e7f-82e1-e5868579f558" />

9. Click on Plan to run and display the plan.
Plan failed.

<img width="1919" height="796" alt="image" src="https://github.com/user-attachments/assets/ed293bfe-d448-4239-b341-20e94e9c9789" />

10. Lets modify and try again.
