---

copyright:
  years: 2026
lastupdated: "2026-04-01"

keywords:

subcollection: pattern-powervs-internet-access-nlb

---

{{site.data.keyword.attribute-definition-list}}


# Deploy Outbound and Inbound Internet Access
{: #deploy}

This section provides the deployment steps, first for the Egress infrastructure and second for the Ingress infrastructure
{: shortdesc}


## Core Egress Infrastructure
{: #deploy_egress}

Complete the following steps to establish outbound internet access from PowerVS. These steps are also required prerequisites for inbound internet access.


### Create a Dedicated VPC
{: #transit_vpc}

Create a new VPC that will serve as the network hub for both inbound and outbound internet traffic for the PowerVS workspace. Keeping this VPC separate from workload VPCs simplifies routing and reduces the risk of address conflicts.
•	Navigate to VPC Infrastructure > VPCs and select Create.
•	Provide a descriptive name (e.g., powervs-internet-vpc).
•	Uncheck Create a default prefix — prefixes will be created manually in the next step.
•	(Optional) Under Default security group, enable Allow SSH and Allow ping to simplify initial troubleshooting.
•	Accept the remaining defaults and create the VPC.

### Create a VPC Address Prefix
{: #vpc_cidr}

Define a CIDR prefix for the subnet that will host the NLB. This prefix must be unique across all networks visible to the PowerVS Workspace to prevent routing conflicts once the Transit Gateway connection is established.
•	In the newly created VPC, navigate to Address prefixes and select Create.
•	Select any availability zone — only a single zone will be used throughout this deployment.
•	Enter a CIDR block that does not overlap with the PowerVS network, other VPCs, or any on-premises networks reachable via Transit Gateway. Minimum prefix size: /28.

A /28 provides 16 addresses, which is sufficient for the NLB. Size up if additional capacity is anticipated.
{: note}

### Create a Subnet
{: #create_subnet}

Create a subnet from the prefix defined above. The subnet will host the NLB and provide the path to the Public Gateway for internet egress.
•	Navigate to Subnets and select Create.
•	Associate the subnet with the VPC and zone chosen in Step 4.2.
•	Set the IP range to match the full prefix from Step 4.2 (use the entire prefix for simplicity).
•	Check the box to attach a Public Gateway to the subnet — this is required for outbound internet access.
•	Create the subnet.

### Update the Security Group
{: #update_sg}

Update the security group that the NLB will be placed in to allow traffic from the PowerVS subnet. Without this rule, traffic from PowerVS instances will be dropped at the security group before it can reach the NLB.

The security group for the NLB must be configured to allow traffic from both the PowerVS subnet direction (egress) and from the internet direction (ingress). The rule below covers the egress direction. Inbound security group rules should be added to match the specific services hosted on the PowerVS VSIs (e.g., TCP port 22 for SSH).
{: note}

•	Find the security group that the NLB is (or will be) in — this is the default security group for the VPC created in Step 4.1.
•	Open the security group and navigate to the Rules section.
•	Select Create rule and configure it as follows:
◦	(Optional) Provide a descriptive name for the rule.
◦	Set the Protocol to ICMP-TCP-UDP to permit all traffic types.
◦	Set the Source type to “IP or CIDR”.
◦	Enter the CIDR range for the PowerVS subnet in the source IP/CIDR field.
◦	Leave the Destination set to Any.
•	Save the rule.

This rule permits PowerVS servers within the specified subnet to reach any internet destination via the NLB and Public Gateway. Additional inbound rules should be created to allow internet-initiated traffic to reach hosted services on the PowerVS VSIs.
{: note}

### Create the Network Load Balancer
{: #create_nlb}

The Private NLB with Routing Mode enabled acts as the centralized routing point for both inbound and outbound internet traffic. Routing mode ensures the NLB forwards packets transparently rather than performing its own source NAT.
•	Navigate to VPC Infrastructure > Load balancers and select Create.
•	Select Network Load Balancer (NLB) as the load balancer type.
•	Set the Type to Private.
•	Enable Routing mode for VNFs.
•	Select the VPC and subnet created in Steps 4.1 and 4.3.
•	Leave the following at their defaults for initial creation:
◦	DNS type: Public
◦	Back-end pools: none (configured in Step 4.6)
◦	Front-end listeners: none (configured in Step 4.6)
◦	Security group: default (updated in Step 4.4)
•	Create the load balancer and wait for it to reach Active status.

### Configure the Load Balancer
{: #config_nlb}

Once the load balancer is Active, configure the back-end pool and front-end listener.

#### Create a Back-End Pool
{: #create_back-end_pool}

•	Open the load balancer and navigate to the Back-end pools tab. Select Create pool.
•	Provide any descriptive name for the pool.
•	Check the box to enable the Failsafe policy.
•	Change the Failsafe action from Drop to Bypass.
•	Accept the defaults for all remaining settings and save the pool.

#### Create a Front-End Listener
{: #front-end_listener}

•	Navigate to the Front-end listeners tab and select Create listener.
•	Accept all defaults and save the listener.

#### Record the Load Balancer Private IP Addresses
{: #nlb_private_ip}

•	Navigate to the load balancer Overview tab and note all private IP addresses assigned to the NLB.
•	The first private IP address will be used as the Next hop in the routing tables created in Steps 4.7 and 5.2.

The NLB may have more than one private IP address. Use the first IP address when setting next hop values in the routing tables.
{: note}

### Create a Custom VPC Routing Table (Egress)
{: #custom_route_table}

A custom routing table with a default route (0.0.0.0/0) pointing to the NLB directs traffic arriving from the Transit Gateway toward the load balancer. The routing table must also be configured to accept Transit Gateway traffic and advertise routes back through it.
•	Navigate to VPC Infrastructure > Routing tables and select Create.
•	Enter a descriptive name (e.g., tgw-nlb-default-route).
•	Ensure the correct VPC (created in Step 4.1) is selected.
•	Enable the Transit Gateway toggle to accept traffic from a Transit Gateway.
•	Enable the Advertise to toggle.
•	In the Routes section, click Create +:
   ◦	Enter a descriptive name (e.g., default-route).
   ◦	Set the Destination CIDR to 0.0.0.0/0.
   ◦	Set the Action to Deliver.
   ◦	Set the Next hop IP address to the first private IP of the NLB noted in Step 4.6.
   ◦	Enable the Advertise toggle for this route.
•	Save the route and create the routing table.

### Create a Local Transit Gateway
{: #transit_gw}

A Local Transit Gateway connects the egress VPC to the PowerVS workspace within the same IBM Cloud region, enabling private routing between the two environments.
•	Navigate to Transit Gateway and select Create.
•	Provide a descriptive name (e.g., internet-tgw).
•	Set the Routing type to Local routing.
•	Set the Location to the same region as the VPC and PowerVS workspace.

#### Connection 1 — PowerVS Workspace
{: #conn1}

•	For the first connection, select Power Systems Virtual Server as the network type.
•	Set the location to the data center in the region containing the PowerVS workspace.
•	Select the correct PowerVS workspace from the list.

#### Connection 2 — Egress VPC
{: #conn2}

•	Click Add Connection.
•	Select VPC as the network type.
•	Set the region to match the egress VPC region.
•	Select the VPC created in Step 4.1.
•	Accept the defaults for all remaining settings and create the Transit Gateway.
•	Confirm both connections reach Active status before proceeding.


### Add a Secondary IP to PowerVS VSIs
{: #second_ip}

For each PowerVS VSI that will have a Public Address Range address associated with it, the primary network interface must be configured with a secondary IP address. The secondary IP address should match the Public Address Range IP assigned to that server.
•	Log into the PowerVS server.
•	Configure the secondary IP address on the primary interface (OS specific configuration).
•	Repeat for each VSI that requires a Public Address Range IP address.

## Inbound Internet Access (Public Address Range)
{: #ingress}

The following steps enable inbound internet access to PowerVS workloads using a Public Address Range (PAR). A PAR provides a publicly routable IP address that is bound to the VPC and can be mapped to specific PowerVS VSIs via static routes. Complete Section 4 before proceeding.

### Create a Public Address Range
{: #create_par}

A Public Address Range allocates a publicly routable IP address and binds it to the VPC and zone hosting the NLB.
•	Navigate to VPC Infrastructure > Public Address Ranges and select Create.
•	(Optional) Provide a descriptive name for the range.
•	Keep the size set to /32 (a single public IP address).
•	Enable the Bind toggle.
•	Select the VPC created in Step 4.1.
•	Select the zone used when deploying the NLB subnet in Step 4.3.
•	Create the Public Address Range and note the allocated public IP address — this will be referred to as the PAR CIDR throughout the remaining steps.

### Create an Internet Ingress VPC Routing Table
{: #ingress_route_table}

Create a routing table that handles traffic arriving from the public internet and directs it to the NLB.
•	Navigate to VPC Infrastructure > Routing tables and select Create.
•	Enter a descriptive name (e.g., internet-ingress).
•	Ensure the correct VPC (created in Step 4.1) is selected.
•	Enable the Public internet toggle.
•	In the Routes section, click Create +:
◦	Enter a descriptive name (e.g., par-ingress).
◦	Set the Destination CIDR to the PAR CIDR noted in Step 5.1.
◦	Set the Action to Deliver.
◦	Set the Next hop IP address to the first private IP of the NLB noted in Step 4.6.
◦	Leave all other fields at their defaults.
•	Save the route and create the routing table.

### Modify the VPC Default Routing Table
{: #modify_route_table}

The VPC default routing table must be updated to delegate PAR-destined traffic to the VPC so it can be resolved by the internet ingress routing table created in Step 5.2.
•	Navigate to VPC Infrastructure > Routing tables.
•	Locate the routing table marked VPC default for the VPC created in Step 4.1.
•	In the Routes section, select Create +:
◦	Enter a descriptive name (e.g., par-vpc-delegate).
◦	Set the Destination CIDR to the PAR CIDR noted in Step 5.1.
◦	Set the Action to Delegate-VPC.
•	Save the route.

### Add a Static Route in the PowerVS Workspace
{: #static_route}

Static routes in the PowerVS workspace map each public IP address in the PAR to a specific PowerVS VSI. This directs inbound traffic from the internet to the correct internal PowerVS instance.
•	Navigate to the PowerVS workspace and open the Network > Static routes section.
•	Select Create and configure a route for each IP address in the Public Address Range:
◦	Enter a descriptive name for the static route.
◦	Set the Destination to the PAR CIDR (e.g., the /32 public IP address).
◦	Set the Next hop to the IP address of the PowerVS VSI that should receive traffic for this public address.
◦	Ensure both Advertise and State are enabled.
•	Repeat for each additional IP address in the PAR if a larger range was allocated.

## Post-Deployment Verification
{: #verify}

After completing all deployment steps, perform the following checks to validate the configuration:
**Egress Verification**
•	Confirm the Transit Gateway shows Active connections to both the PowerVS workspace and the VPC.
•	Verify that routes for the VPC prefix are visible in the PowerVS network routing table.
•	Verify that the 0.0.0.0/0 default route is being advertised from the VPC routing table back through the Transit Gateway to PowerVS.
•	Confirm the NLB back-end pool and front-end listener are in an Active/Operational state.
•	Confirm the security group rule created in Step 4.4 is present and shows the correct PowerVS source CIDR.
•	From a PowerVS instance, attempt to reach a known external endpoint (e.g., ping 8.8.8.8 or curl https://example.com) to confirm outbound connectivity.

**Ingress Verification**
•	Confirm the Public Address Range shows as Bound to the correct VPC and zone.
•	Verify the internet-ingress routing table has a route for the PAR CIDR pointing to the NLB.
•	Verify the VPC default routing table has a Delegate-VPC route for the PAR CIDR.
•	Confirm the PowerVS static route is present and Active for each PAR IP.
•	From an external internet host, attempt to connect to the PAR public IP address on the expected port to confirm inbound connectivity reaches the PowerVS VSI.

## Caveats
{: #caveats}

Be aware of the following limitations and behavioral characteristics of this deployment pattern:
**Asymmetric outbound addressing:** Traffic initiated from a PowerVS VSI does not egress using the Public Address Range IP. Outbound traffic uses the IP address of the Public Gateway attached to the VPC subnet. Only return traffic for connections initiated from the internet will use the PAR address.
**Security Group configuration:** The security group for the NLB must be configured to allow traffic from both the PowerVS subnet direction (egress) and from the internet direction (ingress). The egress rule is documented in Step 4.4. Additional inbound rules should be added to match the specific ports and protocols required by the services hosted on the PowerVS VSIs.

## Notes and Considerations
{: #notes}

•	IP address uniqueness is critical. The VPC prefix created in Step 4.2 must not overlap with any network reachable by the PowerVS workspace, including on-premises networks connected via Direct Link or other Transit Gateway connections.
•	A single availability zone is used throughout this deployment.
•	The Public Gateway attached in Step 4.3 provides source NAT for outbound traffic. Only one Public Gateway is required per zone.
•	The Failsafe Bypass policy configured in Step 4.6 ensures that traffic continues to flow even if no healthy back-end pool members are available, which is important for uninterrupted egress routing.
•	The security group rule for outbound traffic (Step 4.4) is intentionally broad (any destination). Restrict the destination CIDR once the deployment is validated if a tighter security posture is required.
•	A /32 PAR provides a single public IP address. If multiple PowerVS VSIs require distinct public IPs, provision a larger PAR and create one static route in PowerVS per IP address.


## References
{: #references}

•	[IBM Cloud VPC documentation](/docs/vpc)
•	[IBM Cloud Transit Gateway documentation] https://cloud.ibm.com/docs/transit-gateway
•	[IBM Cloud Power Virtual Server documentation](/docs/power-iaas)
•	[IBM Cloud Public Address Ranges](/docs/vpc?topic=vpc-public-address-ranges)
•	[IBM Cloud Network Load Balancer — Routing Mode](/docs/vpc?topic=vpc-nlb-vs-elb)
