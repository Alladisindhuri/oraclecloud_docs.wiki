# 🛡️ OCI Networking: 
Hub-and-Spoke Performance & RoutingThis documentation outlines the architectural behaviors of Hub-and-Spoke topologies within OCI, focusing on the DRG (Dynamic Routing Gateway) and VCN Peering.

## 1. Transit Time (TT) and Latency

In OCI, Hub-and-Spoke is typically achieved using a Dynamic Routing Gateway (DRG). Unlike simple VCN peering, all inter-spoke traffic must pass through the DRG.

i) Transit Time (TT): TT refers to the duration a packet spends traversing the Hub (DRG/Firewall). In OCI, the DRG acts as a high-speed router, but adding an NVA (Network Virtual Appliance) or OCI Network Firewall in the Hub will increase the TT due to deep packet inspection.

ii) Latency: Latency is the round-trip time between spokes. Because OCI's DRG is a software-defined component, the "hop" latency is minimal (usually $<1$ms), but total latency increases based on:
* Geographic Distance: If spokes are in different regions (Remote VCN Peering).
* Processing Overhead: Time taken by security rules or NVAs in the Hub to analyze traffic.

## 2. Asymmetric Routing 
In OCI, Asymmetric routing is a common issue in OCI Hub-and-Spoke designs when using Firewalls or NVAs in the Hub.

### The Problem
If Spoke A sends traffic to Spoke B through the Hub Firewall, the return traffic from Spoke B might try to reach Spoke A directly via the DRG, bypassing the Firewall.Stateful Filtering: OCI Security Lists and Firewalls are stateful. If the Firewall sees the outbound request but the return traffic bypasses it, the connection will be dropped because the "state" is incomplete.
### The Solution
Intra-VCN Routing & VCN Ingress RoutingTo ensure Symmetric Routing, you must configure specific Route Tables in OCI:
* Ingress Routing: Attach a route table to the DRG attachment to force incoming traffic to the Hub NVA IP.
* Egress Routing: Ensure Spoke VCNs have a default route ($0.0.0.0/0$ or specific CIDRs) pointing to the DRG.3. OCI Implementation Syntax: Route Table 

### Example

When using Terraform for OCI, you must define the oci_core_route_table to manage the traffic flow through the Hub.Terraform# Route Table for Spoke VCN to send traffic to the Hub
resource "oci_core_route_table" "spoke_route_table" {
  compartment_id = var.compartment_id
  vcn_id         = oci_core_vcn.spoke_vcn.id
  display_name   = "RT-Spoke-to-Hub"

  route_rules {
    description       = "Traffic to other spokes via Hub DRG"
    destination       = "10.0.0.0/8" # Combined Spoke CIDR Range
    destination_type  = "CIDR_BLOCK"
    network_entity_id = oci_core_drg.hub_drg.id 
  }
}

## 4. Q & A: 
OCI Network Scenarios

Q: Why is my latency higher in OCI Hub-and-Spoke compared to Local VCN Peering?

A:
In a Local VCN Peering (LPG) setup, traffic moves directly between VCNs. In a Hub-and-Spoke (DRG) setup:
Packets must move from the Spoke VCN to the DRG.
* The DRG evaluates the route and sends it to the Hub VCN.If a Firewall is present, the packet is decrypted, inspected, and re-encrypted.The packet then returns to the DRG to be sent to the destination Spoke.
* Each step adds a small amount of Transit Time, which accumulates into measurable Latency.Q: How do I fix "Connection Reset" errors between OCI Spokes?This is almost always Asymmetric Routing. 
* Check your OCI Route Tables to ensure the traffic is forced through the Firewall in both directions. 
* If the return path doesn't hit the same firewall interface, the stateful firewall will terminate the connection.

## 5. Security Checklist
* DRG Attachments: Verify all Spokes are attached to the central Hub DRG.

* Route Propagation: Ensure "Import Route Distributions" are configured on the DRG.

* Symmetry: Verify that the Hub Firewall IP is the "Next Hop" for both outbound and return CIDRs.