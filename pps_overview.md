---

copyright:
  years:  2023, 2026
lastupdated: "2026-12-30"

keywords:

subcollection: private-path

---

{{site.data.keyword.attribute-definition-list}}

# Securely deliver services with {{site.data.keyword.cloud_notm}} Private Path
{: #overview}

{{site.data.keyword.cloud}} Private Path solves security, privacy, and complexity problems for service providers and consumers, ensuring secure and private interactions over the {{site.data.keyword.cloud_notm}} private network backbone. Providers can offer their services to {{site.data.keyword.cloud_notm}} customers over Private Path using {{site.data.keyword.cloud_notm}} infrastructure. Private Path components connect to {{site.data.keyword.cloud_notm}} services and third-party applications and services.
{: shortdesc}

The Private Path solution has the following advantages:

Increased security and privacy
:   Private Path allows targeted and directional connectivity between VPCs and accounts, allowing only consumers to initiate connections to the provider's service endpoint.

Granular control
:   Explicit authorization gives providers full control over who can access their services.

Scaling out managed services
:   Point-to-point connectivity, with no other shared resource dependencies between consumer and producer VPC networks, simplifies deployment and enables providers to easily scale managed services.

Decreased complexity
:   Simplify cloud network management and consume services directly in virtual networks without needing complex setups. Set up access policy enforcement and quickly expose and consume services across different networks and organizations.

High performance and scalability
:   The Private Path network load balancer transparently scales out to provide extremely high throughput and low latency.

High Availability
:   Private Path network load balancer is a regional load balancer and is resilient to a zone failing.

Host managed services on IBM Cloud or on-premises
:   Quickly deploy managed services on IBM Cloud or on-premises and deliver policy-driven access to your consumers.

The Private Path solution incorporates various products that IBM Cloud customers are already familiar with, such as VPC and network load balancers. It also incorporates any configured Virtual Private Endpoint (VPE) gateways and DNS Services, ensuring that the entire point-to-point data path is private across IBM Cloud.

![Private Path service overview](images/private_path_overview.svg "Private Path service overview"){: caption="A consumer VPE using a Private Path to connect to a service" caption-side="bottom"}

To use IBM Cloud Private Path, you must first have an IBM Cloud account. To learn more, see [Setting up your IBM Cloud account](/docs/account?topic=account-account-getting-started).
{: note}

{{../vpc/pps-about.md#pps-getting-started}}

{{../vpc/pps-about.md#pps-use-cases}}

## Next steps
{: #private-path-next-steps}

The following links provide additional information about the Private Path solution:

- [Private Path service architecture](/docs/private-path?topic=private-path-private-path-service-architecture)
- [About Private Path services](/docs/vpc?topic=vpc-private-path-service-intro&interface=ui)
- [Creating a Private Path network load balancer](/docs/vpc?topic=vpc-ppnlb-ui-creating-private-path-network-load-balancer&interface=ui)
- [Creating a Private Path service](/docs/vpc?topic=vpc-private-path-service-about&interface=ui)
