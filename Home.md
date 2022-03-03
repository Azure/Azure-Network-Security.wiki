
## Welcome, Azure Network Security community!  
&nbsp;

<p align="center">
 <img src="https://github.com/Azure/Azure-Network-Security/blob/master/Cross%20Product/MediaFiles/Cross-Product/Net-Security-logo.png"> 
</p>

&nbsp;

Azure network security is a set of native services that can be leveraged to secure cloud and hybrid networks using the [Zero Trust approach](https://docs.microsoft.com/en-us/azure/security/fundamentals/network-best-practices#adopt-a-zero-trust-approach). 

This community will provide information on Azure Network Security artifacts that can improve your security posture: concepts, templates, workbooks, updates etc. The primary tools we will cover here are Azure Firewall and Firewall Manager, Azure DDoS Protection, and Azure Web Application Firewall.  Visit the [What's new](https://github.com/Azure/Azure-Network-Security/wiki/What's-New) timeline to see the recent artifacts.

It is pertinent to state that while we are concentrating on these core network security services, other azure security measures are encouraged- WAF tuning, Log analytics, Demos. Building a secure Azure network can involve a vast array of resources. Expect attention to also be paid to Azure Bastion, Network Watcher, NSGs, as well as core networking components ranging from Route Tables to Virtual WAN.  

The Azure Network security GitHub community provides a forum for community members to join in and submit their contributions Pull Requests, or new contribution ideas as Issues. These contributions can be based on your idea of the value your contribution provides to enterprises, it can be an artifact derived from our GitHub open issues list, or even an enhancement to existing contributions. 

&nbsp;

## Track all changes and stay updated

Get updated about changes by following our GitHub repository. Simply click the Watch button in the upper right corner and select what changes you want to be informed about.
&nbsp;

<p align="center">
 <img src="https://github.com/Azure/Azure-Network-Security/blob/master/Cross%20Product/MediaFiles/Cross-Product/watch-for-update.png">
</p>
&nbsp;

### Documentation
[Azure Firewall](https://docs.microsoft.com/en-us/azure/firewall/)  
[Firewall Manager](https://docs.microsoft.com/en-us/azure/firewall-manager/)  
[Azure DDoS Protection Standard](https://docs.microsoft.com/en-us/azure/virtual-network/ddos-protection-overview)  
[Azure WAF](https://docs.microsoft.com/en-us/azure/web-application-firewall/)  

&nbsp;
## Contributing to the Network Security community
This section provides some insight into and how to contribute to the Azure Network Security GitHub Community. This project welcomes contributions and suggestions. However, most contributions require you to agree to a Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us the rights to use your contribution. For details, please visit https://cla.microsoft.com.  

&nbsp;
### What to contribute

Network security artifacts that improve the overall customer experience in the Azure Network is welcome. ARM Templates, Monitoring workbooks, LogicApp Playbooks, Azure Policy Definitions, PowerShell scripts and automation artifacts are encouraged for submission.  
&nbsp;

| Contribution        | Purpose                                  | Get Started                        |
| :------------------| :-------------------------------------| :-------------------------------------|
| Deployment templates | Sample templates for different scenarios | [Get Started! Create a deployment template](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/quickstart-create-templates-use-the-portal) |
| Security Policies    | Create policies for role based permissions and access control |[Creating custom security policies](https://docs.microsoft.com/en-us/azure/security-center/custom-security-policies) What is [Azure Policy](https://docs.microsoft.com/en-us/azure/governance/policy/) |  

&nbsp;

Templates to be submitted for review should generally follow these guidelines:

1. Document in a readme.md file some information on what your artifact will do and provide dependency information if required
2. Please provide an ARM template that can be deployed with a click using the [**Deploy to Azure**](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-to-azure-button) button. Make sure to include the button as a clickable link to the deployment in your readme.md.
                   ![Deploy to azure](https://github.com/Azure/Azure-Network-Security/blob/master/Cross%20Product/MediaFiles/Cross-Product/deploy-to-azure.svg)  
3. Please make sure your template is generalized, which means that environment-specific information, such as resource group names, locations, storage account names, or subscription IDs should either be provided by the customer, or dynamically generated during the deployment.  
&nbsp;

### How to contribute

After you have developed and tested that your contribution works as expected, please [follow the general contribution guidelines](https://github.com/Azure/Azure-Network-Security#contributing) for the Azure Network security GitHub repository to open a Pull Request and submit your contribution. We will review your submission before merging your PR

&nbsp;
## Additional resources

There are other channels for valuable feedback where you can engage and provide the Azure network security community with resources. Questions, comments and feedback are all welcome.


| What you are looking for | Where you can go|
| :------------------| :-------------------------------------|
| General product information, Q&A, Blogs| Join in our [Azure Network Security TechCommunity conversations](https://techcommunity.microsoft.com/t5/azure-network-security/bg-p/AzureNetworkSecurityBlog)|
| Report content you would like to see in this repo| File a new GitHub Feature request issue [using our template](https://github.com/Azure/Azure-Network-Security/issues/new?assignees=&labels=&template=feature_request.md&title=) |
| Report content bugs for content in this repo / contribution bugs| File a new GitHub Issue using our [Bug template](https://github.com/Azure/Azure-Network-Security/issues/new?assignees=&labels=&template=bug_report.md&title=) |
| Product support request| Submit a product support request in [Azure support center](https://azure.microsoft.com/en-gb/support/options/)  |
| Azure Networking Feedback| Submit a feedback for the [network team](https://feedback.azure.com/forums/217313-networking) |
|FAQs and Known issues| View current status of [Azure Firewall features](https://docs.microsoft.com/en-us/azure/firewall/overview#known-issues)|

