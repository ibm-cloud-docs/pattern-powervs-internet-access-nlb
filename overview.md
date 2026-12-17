---

copyright:
  years: 2026
lastupdated: "2026-12-17"

keywords:

subcollection: pattern-powervs-internet-access-nlb

content-type: reference-architecture

---


{{site.data.keyword.attribute-definition-list}}


# Guide to enable internet connectivity from PowerVS workspace
{: #Overview}


Step-by-step deployment guide for enabling internet connectivity from a PowerVS workspace using a Private Network Load Balancer with Routing Mode and Public Address Ranges.
{: shortdesc}

This guide describes the steps required to enable both outbound and inbound internet access for workloads running in an IBM Cloud Power Virtual Server (PowerVS) workspace. The solution routes egress traffic through a dedicated VPC using a Private Network Load Balancer (NLB) configured in Routing Mode for Virtual Network Functions (VNFs), connected to the PowerVS workspace via a Local Transit Gateway. Inbound internet access is enabled through the use of a Public Address Range (PAR) bound to the VPC.
Use cases for this pattern include: pulling OS packages and security updates, reaching external APIs, and hosting services on PowerVS that are accessible from the public internet.
