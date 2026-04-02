---


copyright:
  years: 2026
lastupdated: "2026-04-02"

keywords: # Not typically populated

subcollection: pattern-powervs-internet-access-nlb

# The release that the reference architecture describes
version: 1.0

content-type: reference-architecture


production: false

---


{{site.data.keyword.attribute-definition-list}}



# Architecture Summary
{: #architecture}
{: toc-content-type="reference-architecture"}



Before beginning this deployment, the following resources must already exist:
•	IBM Cloud PowerVS workspace (provisioned in the target region)

This deployment covers two traffic directions:

## Outbound (Egress)
{: #egress_traffic}



![Outbound (Egress) traffic](/images/outbound.png "Egress architecture"){: caption="Egress architecture" caption-side="bottom"}{: external download="outbound.svg"}

In the egresss architecture:
- A PowerVS instance generates outbound traffic destined for the internet.
- Traffic is routed across the Transit Gateway connection into the egress VPC.
- A custom VPC routing table advertises a default route (0.0.0.0/0) back to the Transit Gateway, directing PowerVS traffic to the Private NLB.
- The Private NLB (Routing Mode enabled) forwards packets to the back-end pool using the Bypass failsafe policy.
- The subnet’s Public Gateway applies source NAT and forwards traffic to the internet.

## Inbound (Ingress)
{: #ingress_traffic}



![Inbound (Ingress) traffic](/images/in_and_out.png "Ingress architecture"){: caption="Ingress architecture" caption-side="bottom"}{: external download="in_and_out.svg"}

In the ingresss architecture:
- A Public Address Range (PAR) is bound to the VPC and zone hosting the NLB, providing a publicly routable IP address.
- An internet-facing VPC routing table directs traffic destined for the PAR address to the NLB.
- The VPC default routing table delegates PAR-destined traffic to the VPC for resolution.
- A static route in the PowerVS workspace maps the PAR address to a specific PowerVS VSI.

Traffic initiated from a PowerVS VSI does NOT egress using the Public Address Range IP. Outbound traffic uses the Public Gateway address. Only return traffic for inbound connections initiated from the internet uses the PAR address. See Caveat Section in deployment section for more details.
{: note}
