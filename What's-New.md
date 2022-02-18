# What's new in the Azure Network Security GitHub community?  


This page is a timeline of automation artifacts that have recently been added to the Azure Network security repository. For blog posts relating to Azure Network security, please visit the [Azure Network Security Blog](aka.ms/aznetsecblog) 
&nbsp;

For information about our Github repository, go [here](aka.ms/aznetsec)  
For information about TechCommunity, go [here](aka.ms/aznetsecblog)  


## Acknowledgements

Thank you to all network security contributors for submitting samples and sharing your artifacts to improve the Network security experience.  
&nbsp;

## Recent additions  

Find the latest additions, best practices and interesting techniques, in the table below. Ordered by date.  

&nbsp;


| Artifact	| Description	| Author(s)	| Date |
| :------------------| :-------------------------------------| :-------------------------------------|:-------------------------------------| 
|||||
|[View Protected IPs Tool](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20DDoS%20Protection/Script%20-%20View%20Protected%20Public%20IPs%20tool)|This script will generate a CSV file containing the DDoS protection standard information for each Public IP Address in your subscription|[Camila Martins](https://github.com/ccmartins), [Corey Callaway](https://github.com/cocallaw)|2/16/2022|
|[Runbook to manage Azure Firewall Back ups](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Runbook%20-%20Back%20Up%20Azure%20Firewall)|Run back-ups and create schedules/task for your Azure Firewall. Follow the tutorial in our [TechCommunity Blogpost](https://techcommunity.microsoft.com/t5/azure-network-security-blog/runbook-to-manage-azure-firewall-back-ups/ba-p/3066035) for more information on how this script works|[Tobi Otolorin](https://github.com/tobystic)|01/19/2022|
|[Azure Network Security Lab Environment Deployment Template v2.1](https://github.com/Azure/Azure-Network-Security/tree/master/Lab%20Templates/Lab%20Template%20-%20NetSec%20Demo%20Lab)|Update to the demo lab to test Azure Network Security components including the new Azure Firewall Premium. If you are looking to test out a migration, please use the old lab with Azure firewall standard.|[Tobi Otolorin](https://github.com/tobystic)|10/28/2021|
|[Workbook - AppGw WAF Triage Workbook](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20WAF/Workbook%20-%20AppGw%20WAF%20Triage%20Workbook)|This workbook visualizes Application Gateway WAF rule violations and helps with triaging the violations in order to facilitate tuning the WAF against valid traffic|[Christof Claessens](https://github.com/xstof)|09/24/2021|
|[Network Security Dashboard for Security Center](https://github.com/Azure/Azure-Security-Center/tree/main/Workbooks/Network%20Security%20Dashboard)|Network security dashboard for Security Center provides you a unified view and full visibility to your network security and networking resources in Azure|[Mohit Kumar](https://github.com/mohitkusecurity), [Lior Arviv](https://github.com/liorarviv)|08/24/2021|
|[Firewall as DNS Proxy in Hub & Spoke topology](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Template%20-%20Azure%20Firewall%20as%20a%20DNS%20Proxy%20in%20Hub%20and%20Spoke%20topology)| DNS proxy puts Azure Firewall in the path of the client requests to avoid inconsistency. You can enable DNS proxy in Azure Firewall and Firewall Policy settings|[Paolo Salvatori](https://github.com/paolosalvatori)|4/19/2021|
| [Firewall Premium Monitor Workbook](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Workbook%20-%20Azure%20Firewall%20Monitor%20Workbook)| Azure Monitor Workbook optimized for Firewall Premium SKU with IDPS features etc. | [Chris Boehm](https://github.com/chboeh)| 04/07/2021|
| [WVD Firewall Templates sample](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Template%20-%20Premium%20Firewall%20Policy%20for%20WVD%20hostpools%20protect%20with%20AzFW)|Protect your WVD Host Pools using Firewall Policy Sample with Azure Firewall Premium|[Nathan Swift](https://github.com/swiftsolves-msft)|02/24/2021|
| [Role Based Access Control (RBAC) for Azure Firewall](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Template%20-%20Role%20Based%20Access%20Control%20(RBAC)%20for%20Azure%20Firewall)| Find RBAC templates and create custom RBAC roles for Firewall admins|[Tobi Otolorin](https://github.com/tobystic)|2/8/2021|
| [Azure WAF Attack Testing Lab Environment Deployment Template](https://github.com/Azure/Azure-Network-Security/tree/master/Lab%20Templates/Lab%20Template%20-%20WAF%20Attack%20Testing%20Lab)| This ARM deployment includes everything needed to test and validate Azure WAF Security components|[Mohit Kumar](https://github.com/mohitkusecurity)|1/4/2021|
| [WAF Custom Rule Examples](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20WAF/Automation%20-%20WAF%20Custom%20Rule%20Examples)| These templates contain various examples of custom rules for use with Azure WAF on either Application Gateway or Front Door. | [Anthony Roman](https://github.com/anthony-roman) | 12/22/2020 |
| [DDoS Mitigation Alert Enrichment](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20DDoS%20Protection/Automation%20-%20DDoS%20Mitigation%20Alert%20Enrichment)| Deploy this template for enriched DDoS mitigation alert: Azure Monitor alert rule, action group, and Logic App| [Anthony Roman](https://github.com/anthony-roman)| 11/24/2020|
| [Policy to ensure Virtual networks are associated to DDoS standard protection plan](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20DDoS%20Protection/Policy%20-%20DDOS%20Virtual%20Networks%20should%20be%20associated%20with%20an%20Azure%20DDoS%20Protection%20Standard%20plan)| This policy will detect any virtual networks that do not have DDoS Protection Standard enabled and optionally create a remediation task which will associate the specified DDoS Protection Plan| [Anthony Roman](https://github.com/anthony-roman)| 11/22/2020|
| [List port status via Azure Resource Graph Query](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Queries%20and%20Alerts/Query%20-%20NSG%20List%20Ports%20Allowed%20and%20Denied%20on%20NSGs)| Query to quickly identify network security attack surface by listing ports status| [Mohit Kumar](https://github.com/mohitkusecurity)| 11/11/2020|
| [Map Public IPs to Azure Assets](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20Firewall/Queries%20and%20Alerts/Query%20-%20ARG%20Mapping%20Public%20IPs%20to%20Azure%20Assets)| Azure Resource Graph query that provides details of all public IPs and the assets associated with them in the selected Azure subscriptions.| [Mohit Kumar](https://github.com/mohitkusecurity)| 09/29/2020|
| [Find Dangling DNS records](https://github.com/Azure/Azure-Network-Security/tree/master/Cross%20Product/DNS%20-%20Find%20Dangling%20DNS%20Records)| Tool to generate dangling domains in a tenant| [AzureDanglingDNS](https://github.com/Arun-Mudiraj) | 09/23/2020|
| [Policy to manage Enabling of DDoS standard on VNets](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20DDoS%20Protection/Policy%20-%20DDOS%20Restrict%20creation%20of%20Azure%20DDoS%20Protection%20Standard%20Plans%20with%20Azure%20Policy) | Restrict creation of Azure DDoS Protection Standard plans with Azure Policy| [Camila Martins](https://github.com/ccmartins)| 09/17/2020|
| [Get Protected Public IPs](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20DDoS%20Protection/Query%20-%20DDOS%20Protected%20IPs)| Loop through all VNets for a list of subscriptions and determine which public IP addresses are protected by DDoS standard protection| [Azure DDoS](https://docs.microsoft.com/en-us/azure/virtual-network/ddos-protection-overview) | 09/02/2020|
| [Sentinel Playbook - Block IP](https://github.com/Azure/Azure-Network-Security/tree/master/Azure%20WAF/Playbook%20-%20WAF%20Sentinel%20Playbook%20Block%20IP)| This Logic App Playbook for Sentinel will add the source IP address passed from the Sentinel Incident to a custom WAF rule blocking the IP| [Anthony Roman](https://github.com/anthony-roman)| 08/21/2020|
| [Network Security Demo Environment](https://github.com/Azure/Azure-Network-Security/tree/master/Lab%20Templates/Lab%20Template%20-%20%20NetSec%20Demo%20lab)| Demo Environment for Azure Network security environment ready for deployment for Proof of Concepts | [Chris Boehm](https://github.com/chboeh), [Ashish Kapila](https://github.com/ashish-kapila)| 07/09/2020|