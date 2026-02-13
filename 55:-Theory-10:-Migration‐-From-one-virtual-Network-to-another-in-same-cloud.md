# Migration Goal

Move workloads from Old Virtual Network → New Virtual Network safely across environments without service interruption.

## Assessment (Before Starting Migration)

Perform good analysis:

1) Inventory Everything in Existing Network

Collect complete list of 

* Compute & Services:List of VMs / instances, Databases, App services

* Network Configuration: Subnets & CIDRs, Route tables, Security rules / NSG

* Gateways

* Application Dependencies

Check:

Which apps talk to which services?

* Database connections

* API endpoints

* External integrations

* Third-party services

2) Plan IP Addressing Carefully

Verify:

* New CIDR size is future-proof

* No overlap with:

* On-prem network

* Peered networks

**Note:** IP conflicts break migration.

4) Identify Migration Risk: 

* Downtime risk

* Traffic switch complexity

## New Network Build

Create new network with planned IP CIDR.

Build in New Network

✔ VNet/VPC/VCN
✔ Subnets
✔ Route tables
✔ Security rules
✔ Gateways

New environment should be fully ready before moving workloads.

### Environment Migration Strategy

Always migrate lower environments first.

> Migration Order

* Dev

* QA

* UAT

* Production

Never start with production.

### Dev Migration

* Move test workloads

* Validate connectivity

* Fix issues

* Update scripts and automation

Once the dev migration is done. work on the dev migrated servers for atleat 30days to 45 days. Check in this period if there ary issues in dev environment. Integrations, accessing the VMs, check the flow of traffic, APIs. Give a thorough testing on the dev environment. If no issues observed continue migration in higher environments. Otherwise fix issues or roll back to old Virtual network.

Once Dev migration is successful after stabilization period, the legacy virtual network and its associated resources must be safely decommissioned to avoid unnecessary cost, operational risk, and configuration confusion.

The goal is to remove old infrastructure without impacting active workloads running in the new virtual network.
 
### QA Migration

* Run test cases

* Performance testing

* Integration testing

Note: Decomission after stabilization period.

### UAT Migration

* Business validation

* User acceptance testing

* Final architecture validation

## Production Migration (Critical Phase)

Goal: No downtime or minimal downtime

**Use one of these strategies:**

1. Option A — Blue-Green Migration (Recommended)

Old network = Blue
New network = Green

Steps:

* Deploy apps in new network.

* Sync databases.

* Test quietly.

* Switch traffic 

* Monitor.

* Keep old network as rollback.

2. Option B — Gradual Traffic Shift

* Move traffic slowly (10% → 50% → 100%)

* Monitor errors.

Phase 4 — Critical Checks Before Production Cutover

Check:

* Connectivity

* App → DB connectivity

* Internal communication

* External integrations

* Security

* Firewall rules updated

* No open exposure

* Performance

* Latency acceptable

* No packet drops

* Monitoring

* Logging active

* Alerts configured

Phase 5 — Migration Execution Checklist
Before Cutover

✔ Backups ready
✔ Rollback plan ready
✔ Stakeholders informed
✔ Monitoring active

During Migration

✔ Move workloads
✔ Update routing/DNS
✔ Validate services

After Migration

✔ Monitor errors
✔ Confirm traffic flow
✔ Validate user access

## Phase 6 — Rollback Plan (Mandatory)

Always keep rollback ready:

If failure:

* Route traffic back

* Restore backups

* Use old network

Rollback must be fast.

### Phase 7 — Post Migration Cleanup

## After stability:

* Remove unused resources

* Update documentation

* Update automation scripts

* Update network diagrams

* Real-World Production Safety Rules

Never:

* Change network during peak hours

* Migrate DB without sync

* Migrate without rollback

* Change DNS blindly

Always:

* Test in lower env first

* Monitor traffic live

* Keep rollback option

# Old Virtual Network Decommissioning Procedure

The goal is to remove old infrastructure without impacting active workloads running in the new virtual network.

## Preconditions Before Decommissioning

The following conditions must be verified:

* All workloads are running in the new virtual network.

* No production traffic is using old network resources.

* Application and integration testing is complete.

* Monitoring confirms stable operation.

* No rollback requirement remains.

* Stakeholders approve decommissioning.

* Backup and snapshots are available if needed.

* Decommissioning must never start without validation.

### Step 1 – Dependency Validation

* Confirm that no services still depend on the old network.

* Check:

* Virtual machines

* Databases

* Load balancers

* Storage mounts

* Private endpoints

* DNS records

* VPN or private connectivity

* Peering connections

* Firewall rules

* Automation scripts

* Monitoring tools

* Ensure traffic is not flowing to the old network.

### Step 2 – Traffic and DNS Cleanup

Verify:

* DNS records now point to new infrastructure.

* Load balancers reference new backend resources.

* No static IP references remain.

* No routing rules use old network paths.

* Wait for DNS propagation if changes were recent.

### Step 3 – Backup and Snapshot Creation

* Before deletion:

* Take final VM snapshots.

* Backup databases if still present.

* Export configuration details if needed.

* Save network configurations for audit purposes.

* This provides rollback capability if unexpected issues appear.

### Step 4 – Remove Workloads in Old Network

* Delete or migrate any remaining resources:

* Compute instances

* Databases

* Containers or services

* Bastion hosts

* Jump servers

* Confirm no workloads remain active.

### Step 5 – Remove Network Dependencies

* Remove components connected to the old network:

* Load balancers

* NAT or Internet gateways

* VPN connections

* Peering connections

* Private endpoints

* Route tables

* Security groups/firewall rules

* Detach resources before deleting the network.

### Step 6 – Delete Subnets

* After resources are removed:

* Delete application subnets

* Delete database subnets

* Delete management subnets

* Ensure subnets are empty before removal.

### Step 7 – Delete Old Virtual Network

* Once all dependencies are removed:

* Delete the virtual network.

* Confirm no resource references remain.

### Step 8 – Post-Decommission Validation

* Perform final checks:

* Confirm applications remain accessible.

* Validate monitoring and alerts.

* Confirm network connectivity.

* Ensure no services reference old network components.

### Step 9 – Documentation and Cost Cleanup

Update:

* Network diagrams

* Architecture documentation

* Automation scripts

* Disaster recovery plans

* Confirm cost reduction after removal.

### Best Practices

* Perform decommissioning during low-usage hours.

* Delete resources gradually, not all at once.

* Monitor after each step.

* Keep rollback backups temporarily.

* Inform stakeholders before and after completion.