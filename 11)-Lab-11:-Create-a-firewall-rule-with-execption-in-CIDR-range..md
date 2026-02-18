# Create a firewall rule with execption in CIDR range.

Create a Security List Policy which allow  1. OCI - incoming traffic from 172.16.0.0/16 on port 8080/TCP excluding 172.16.1.0/24

## Key Considerations in OCI

1)**Security Lists use a default deny posture.**: All inbound traffic is denied unless explicitly allowed.

2)**OCI Security Lists do not support explicit deny rules.**: You cannot create a rule that blocks a specific subnet while allowing the broader network.

3)**To exclude a subnet, you must explicitly allow all other CIDR ranges within the parent block.**: Since explicit deny is not available, the only workaround is to break the larger CIDR (172.16.0.0/16) into smaller CIDRs that collectively exclude 172.16.1.0/24, and add allow rules for each of them.

🔎 CIDR Breakdown
- Target range: 172.16.0.0/16 → 172.16.0.0 – 172.16.255.255
- Excluded range: 172.16.1.0/24 → 172.16.1.0 – 172.16.1.255

## Subnet Splitting Logic Breakdown:

## Goal 
We want to allow 172.16.0.0/16 (which covers 65,536 IPs: 172.16.0.0 – 172.16.255.255)
but exclude 172.16.1.0/24 (256 IPs: 172.16.1.0 – 172.16.1.255).

### Step 1: Understand CIDR boundaries
- /16 → covers blocks of 256 contiguous /24s (from 172.16.0.0/24 up to 172.16.255.0/24).
- /24 → covers 256 IPs.
- Larger masks (like /23, /22, /21) group multiple /24s together:
- /23 = 2 × /24 blocks (512 IPs)
- /22 = 4 × /24 blocks (1024 IPs)
- /21 = 8 × /24 blocks (2048 IPs)
So, by combining ranges, we minimize the number of rules.

### Step 2: Exclude 172.16.1.0/24
We split the /16 into:
- Before the excluded block → 172.16.0.0/24
- After the excluded block → 172.16.2.0 – 172.16.255.255

### Step 3: Cover the “after” range efficiently

Subnet Calculator shows the total no.of IP for each subnet selected.

<img width="1872" height="842" alt="image" src="https://github.com/user-attachments/assets/c40acfdc-dc96-4752-9c46-76ba2dff86e8" />

23

- 172.16.2.0/23 → covers 172.16.2.0 – 172.16.3.255
- 172.16.4.0/22 → covers 172.16.4.0 – 172.16.7.255
- 172.16.8.0/21 → covers 172.16.8.0 – 172.16.15.255
- 172.16.16.0/20 → covers 172.16.16.0 – 172.16.31.255
- … and so on, doubling each time until we reach near the end of the /16.
 
✅ Allowed CIDRs
The minimal set of CIDRs covering the desired range is:
- 172.16.0.0/24
- 172.16.2.0/23
- 172.16.4.0/22
- 172.16.8.0/21
- 172.16.16.0/20
- 172.16.32.0/19
- 172.16.64.0/18
- 172.16.128.0/17

Now Create Ingress Rule for Each of the above CIDR Sets.

Now Lets us create the Ingress rules for the above mentioned Ranges.

1. Open Security List in OCI

<img width="1889" height="866" alt="image" src="https://github.com/user-attachments/assets/9994572e-975f-4b0d-bf58-dadbb546b615" />

<img width="1894" height="867" alt="image" src="https://github.com/user-attachments/assets/13266d1c-6c07-4f29-b2ff-1c000610e0ec" />

<img width="1903" height="848" alt="image" src="https://github.com/user-attachments/assets/6c11409e-d68a-480e-9fd4-f1a1db1fb23e" />

2. Click on Add Ingress Rules

We can add multiple ingress rules

<img width="1916" height="848" alt="image" src="https://github.com/user-attachments/assets/69bf6dcd-e208-4d80-95fe-155ab31f80fd" />

<img width="1909" height="863" alt="image" src="https://github.com/user-attachments/assets/9afa8f21-b4ec-4a85-b1dd-8b47e5cac474" />

<img width="1919" height="872" alt="image" src="https://github.com/user-attachments/assets/c64fddff-e89c-4bb4-910b-24c6f4653bac" />

<img width="1915" height="844" alt="image" src="https://github.com/user-attachments/assets/15d39348-7cad-43ba-ad41-34fa0f18bbf8" />

3. Click on Add Ingress Rules

<img width="1897" height="821" alt="image" src="https://github.com/user-attachments/assets/2cebd0d0-d50d-42a2-9a5e-a23e938f98a9" />
