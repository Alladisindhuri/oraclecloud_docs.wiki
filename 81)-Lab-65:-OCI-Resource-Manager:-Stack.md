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

Note: Lets modify and try again.
Modify the code

10. Go to the created stack and click on actions and click on edit.

<img width="1919" height="741" alt="image" src="https://github.com/user-attachments/assets/ed41fc71-f65a-4441-87cb-62a21cb3da93" />

<img width="1919" height="848" alt="image" src="https://github.com/user-attachments/assets/0b1d9533-261d-412b-9f41-405ad53d8089" />

11. Select the Zip file with latest changes.

<img width="1430" height="863" alt="image" src="https://github.com/user-attachments/assets/4e4e9831-9c56-4cfe-8023-95a3980e8d6f" />

<img width="1230" height="849" alt="image" src="https://github.com/user-attachments/assets/ee4118c2-f0bf-4d8d-bf7f-1fac1058ee87" />

12. Click Next and Save changes. Again create a plan. and execute it.

<img width="1916" height="778" alt="image" src="https://github.com/user-attachments/assets/e567a806-7aec-47ed-b5ec-fa370e6774b9" />

```
<html>
<body>
<!--StartFragment-->
2026/04/25 12:10:13 | [INFO] | Terraform will perform the following actions:
-- | -- | --
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | # oci_core_volume.block_volume will be created
2026/04/25 12:10:13 | [INFO] | + resource "oci_core_volume" "block_volume" {
2026/04/25 12:10:13 | [INFO] | + auto_tuned_vpus_per_gb     = (known after apply)
2026/04/25 12:10:13 | [INFO] | + availability_domain        = "ruuY:US-ASHBURN-AD-1"
2026/04/25 12:10:13 | [INFO] | + backup_policy_id           = (known after apply)
2026/04/25 12:10:13 | [INFO] | + cluster_placement_group_id = (known after apply)
2026/04/25 12:10:13 | [INFO] | + compartment_id             = "ocid1.compartment.oc1..aaaaaaaanncwbcqlrihixoae4bhgkln3lusxggwjtircfiafl3obuot7q4hq"
2026/04/25 12:10:13 | [INFO] | + defined_tags               = (known after apply)
2026/04/25 12:10:13 | [INFO] | + display_name               = "flipInstanceBlockVolume"
2026/04/25 12:10:13 | [INFO] | + freeform_tags              = (known after apply)
2026/04/25 12:10:13 | [INFO] | + id                         = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_auto_tune_enabled       = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_hydrated                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_reservations_enabled    = (known after apply)
2026/04/25 12:10:13 | [INFO] | + kms_key_id                 = (known after apply)
2026/04/25 12:10:13 | [INFO] | + size_in_gbs                = "50"
2026/04/25 12:10:13 | [INFO] | + size_in_mbs                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + state                      = (known after apply)
2026/04/25 12:10:13 | [INFO] | + system_tags                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + time_created               = (known after apply)
2026/04/25 12:10:13 | [INFO] | + volume_backup_id           = (known after apply)
2026/04/25 12:10:13 | [INFO] | + volume_group_id            = (known after apply)
2026/04/25 12:10:13 | [INFO] | + vpus_per_gb                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + xrc_kms_key_id             = (known after apply)
2026/04/25 12:10:13 | [INFO] | }
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | # oci_core_volume_attachment.volume_attach will be created
2026/04/25 12:10:13 | [INFO] | + resource "oci_core_volume_attachment" "volume_attach" {
2026/04/25 12:10:13 | [INFO] | + attachment_type                     = "iscsi"
2026/04/25 12:10:13 | [INFO] | + availability_domain                 = (known after apply)
2026/04/25 12:10:13 | [INFO] | + chap_secret                         = (known after apply)
2026/04/25 12:10:13 | [INFO] | + chap_username                       = (known after apply)
2026/04/25 12:10:13 | [INFO] | + compartment_id                      = (known after apply)
2026/04/25 12:10:13 | [INFO] | + device                              = (known after apply)
2026/04/25 12:10:13 | [INFO] | + display_name                        = "flipInstanceBlockVolumeAttachment"
2026/04/25 12:10:13 | [INFO] | + encryption_in_transit_type          = (known after apply)
2026/04/25 12:10:13 | [INFO] | + id                                  = (known after apply)
2026/04/25 12:10:13 | [INFO] | + instance_id                         = "ocid1.instance.oc1.iad.anuwcljsnzgirfacugxp5bu7hj3oii6ida3k2iqvamncgqnycczk6e3fwrda"
2026/04/25 12:10:13 | [INFO] | + ipv4                                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + ipv6                                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + iqn                                 = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_agent_auto_iscsi_login_enabled   = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_multipath                        = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_pv_encryption_in_transit_enabled = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_read_only                        = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_shareable                        = (known after apply)
2026/04/25 12:10:13 | [INFO] | + is_volume_created_during_launch     = (known after apply)
2026/04/25 12:10:13 | [INFO] | + iscsi_login_state                   = (known after apply)
2026/04/25 12:10:13 | [INFO] | + multipath_devices                   = (known after apply)
2026/04/25 12:10:13 | [INFO] | + port                                = (known after apply)
2026/04/25 12:10:13 | [INFO] | + state                               = (known after apply)
2026/04/25 12:10:13 | [INFO] | + time_created                        = (known after apply)
2026/04/25 12:10:13 | [INFO] | + use_chap                            = (known after apply)
2026/04/25 12:10:13 | [INFO] | + volume_id                           = (known after apply)
2026/04/25 12:10:13 | [INFO] | }
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | Plan: 2 to add, 0 to change, 0 to destroy.
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | Changes to Outputs:
2026/04/25 12:10:13 | [INFO] | + attachment_state = (known after apply)
2026/04/25 12:10:13 | [INFO] | + volume_id        = (known after apply)
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | ─────────────────────────────────────────────────────────────────────────────
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | Saved the plan to: <path hidden>
2026/04/25 12:10:13 | [INFO] |  
2026/04/25 12:10:13 | [INFO] | To perform exactly these actions, run the following command to apply:
2026/04/25 12:10:13 | [INFO] | terraform apply "<path hidden>"

<!--EndFragment-->
</body>
</html>
```
<img width="706" height="201" alt="image" src="https://github.com/user-attachments/assets/71f1d495-fc9b-4674-b4c5-d473cfefdcee" />

<img width="793" height="196" alt="image" src="https://github.com/user-attachments/assets/b4111afe-3cc1-4a0f-b1e2-f30adc4c7df3" />

<img width="607" height="54" alt="image" src="https://github.com/user-attachments/assets/5ae489f0-09d7-4b0a-aaaa-56eb6bb6e3f9" />

13. Now we can see plan is succeeded.

<img width="1396" height="723" alt="image" src="https://github.com/user-attachments/assets/b1edb896-60c5-4422-9b59-5cde1c728e7a" />

14. Open Stack details. Click on Actions and Click on Apply.

<img width="1893" height="835" alt="image" src="https://github.com/user-attachments/assets/59070324-af68-43d0-b305-6aebd57e72b7" />

<img width="1917" height="840" alt="image" src="https://github.com/user-attachments/assets/dbfdb111-4975-48eb-bdab-f9ff056e1f78" />

<img width="1605" height="198" alt="image" src="https://github.com/user-attachments/assets/6ab61b24-ad39-4652-bb7b-9bee7ce97a0b" />

The dropdown showing approved plans only. You can select anyone if there are no changes to the stack after successful plans.

Select one option and click on Apply.

<img width="1912" height="856" alt="image" src="https://github.com/user-attachments/assets/0c092b7f-acf1-49b9-92c6-cecfce5e415f" />
<img width="1644" height="641" alt="image" src="https://github.com/user-attachments/assets/dfbd93c1-1f7b-40ce-8af7-230a61da1e9c" />

15. Check the Block Storage and Instance. If it is created and attached to the instance.

* Created Block Volume.

<img width="1912" height="743" alt="image" src="https://github.com/user-attachments/assets/7532bbf8-fcb9-493b-8965-be754d87ac08" />
<img width="1685" height="783" alt="image" src="https://github.com/user-attachments/assets/2fedfa2f-ae12-4831-9239-1c02b8f16d1f" />

Attached to the instance.
<img width="1687" height="755" alt="image" src="https://github.com/user-attachments/assets/dda055dd-5987-41f9-af8c-6c5370ad8471" />
<img width="1683" height="774" alt="image" src="https://github.com/user-attachments/assets/61a85e4e-1592-41b1-85bb-f44b4a4ac0ef" />
Note: I didn't harcoded thevalues of AD and compartment, got this from data block of instance.

16. Through Stack we have successfully created and attached Block volume to the instance.

17. After Apply. Stack Resources shows resources it created. Also the State File.

<img width="1917" height="812" alt="image" src="https://github.com/user-attachments/assets/0dedffb1-5878-4cbb-b38b-d887c3d9ba9c" />

<img width="1919" height="834" alt="image" src="https://github.com/user-attachments/assets/cdc65fb2-5e96-4fb5-9c84-73a839d07f8b" />

18. Lets delete the resources with Destroy.

<img width="1908" height="853" alt="image" src="https://github.com/user-attachments/assets/25c31f22-fe0c-431a-8552-51f8194963f2" />

19. Click on Destroy. Click on Destroy again to destroy the resources.

<img width="1918" height="858" alt="image" src="https://github.com/user-attachments/assets/1a6fea1a-e97e-4058-a6b4-ec66737aadb3" />

<img width="1919" height="818" alt="image" src="https://github.com/user-attachments/assets/7bec440b-1744-4ad8-97f5-8ac968820541" />

<img width="1290" height="358" alt="image" src="https://github.com/user-attachments/assets/7c92de4b-e28e-4caa-9081-95f3e76d136e" />

<img width="1184" height="717" alt="image" src="https://github.com/user-attachments/assets/0397af34-fa90-4692-90da-1aca69de78bd" />

Successfully destroyed.
<img width="1913" height="830" alt="image" src="https://github.com/user-attachments/assets/6970dc16-ccde-4c54-bea7-641f4fa5af4f" />

<img width="1919" height="585" alt="image" src="https://github.com/user-attachments/assets/a01f1f20-68d0-409c-85a5-76a553238e8f" />


