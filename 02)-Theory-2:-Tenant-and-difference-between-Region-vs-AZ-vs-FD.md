# Tenant and difference between Region vs AZ vs FD

## 1) Tenancy

A Tenancy is the root container for your organization in OCI.

It includes:

* All cloud resources

* Users and groups

* Compartments

* Policies

* Billing

✅ One company usually has one tenancy.

## 2) Region

A Region is a geographical area where OCI has data centers.

Examples: Mumbai, Ashburn, Frankfurt.

Purpose:

* Deploy resources closer to users

* Support disaster recovery across regions

## 3) Availability Domain (AD)

An Availability Domain is a separate data center inside a region.

Each AD has:

* Independent power

* Independent cooling

* Independent network

Purpose:

* Protect workloads if one data center fails.

* A region can have 1 or more ADs.

## 4) Fault Domain (FD)

A Fault Domain is a group of hardware inside an Availability Domain.

Each FD has:

* Separate racks

* Separate power

* Separate network hardware

Purpose:

* Prevent failure of one rack affecting all resources.

* Each Availability Domain typically has 3 Fault Domains.


## In Short
Tenancy → Region → Availability Domain → Fault Domain

* Tenancy = Organization account

* Region = Geographic location

* Availability Domain = Data center

* Fault Domain = Hardware group inside data center