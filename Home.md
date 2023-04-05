Welcome to the Create-a-private-lcuster-with-custom-DNS-configuation wiki!
![image](https://user-images.githubusercontent.com/68605966/230110174-87678ca7-c4bb-43ca-8ff6-ec143e8a79c8.png)

HUB and SPOKE - Configuring Custom DNS Server on Azure VM >> Excellent example

Modify the DNS Settings of the VNet and set a DNS forwarder to Azure DNS.
[Custom DNS Configuration: AKS/Kubernetes | by Rishabh Singh | Level Up Coding (gitconnected.com)](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Flevelup.gitconnected.com%2Fcustom-dns-configuration-aks-kubernetes-360e481afc1&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581097654%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=7abAGJAHFXHwKrzvN01utsjy2JLDl22TwVhaIWFt%2Fwo%3D&reserved=0)
[Install and Configure DNS Server on Windows Server 2019 | ComputingForGeeks](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcomputingforgeeks.com%2Finstall-and-configure-dns-server-in-windows-server%2F&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581097654%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=6mE90Ij1A%2BzsDJ2zsCw7zoagmeRollsNKK4RQ%2BO5mcE%3D&reserved=0)
[https://computingforgeeks.com/how-to-add-dns-reverse-lookup-zone-in-windows-server/](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcomputingforgeeks.com%2Fhow-to-add-dns-reverse-lookup-zone-in-windows-server%2F&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581097654%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=9ExzmEbeW1wnhVdARD7V5Jp1T%2FUhpAD4gqOdlvcJ4nA%3D&reserved=0)
[How To add DNS A/PTR Record in Windows Server 2019 | ComputingForGeeks](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fcomputingforgeeks.com%2Fhow-to-add-dns-a-ptr-record-in-windows-server%2F&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=9DG8nSAI%2Ff7OQOIk5lI4SZW8SAMBClaGwa6qnI0bjiY%3D&reserved=0)



In this article, I am going to cover how to modify the CoreDNS to use Custom DNS Servers.
[Custom DNS Configuration with CoreDNS: AKS/Kubernetes | by Rishabh Singh | Medium](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmedium.com%2F%40rishasi%2Fcustom-dns-configuration-with-coredns-aks-kubernetes-599ecfb46b94&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=z%2FcN6ugDU8uv9jfzqkJMnPMoqqfml6lg1qxloaB3imM%3D&reserved=0)

Note: Modifying CoreDNS in AKS requires creation of a ConfigMap with a specific name ‘coredns-custom’ in the kube-system namespace.

Custom Forward Server  MS documentation:
[Customize CoreDNS for Azure Kubernetes Service (AKS) - Azure Kubernetes Service | Microsoft Docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Fcoredns-custom%23custom-forward-server&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=pWmyG46t4LXPch6wZ0AGEwaqTDQUWrBEWc0gbabIlXo%3D&reserved=0)

Hub and spoke with custom DNS
[Create a private Azure Kubernetes Service cluster - Azure Kubernetes Service | Microsoft Docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Fprivate-clusters%23hub-and-spoke-with-custom-dns&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=aCthWgMsBEYNhr9UgS8IuVwNqcFabXTt2QgtSkZdH4Q%3D&reserved=0)


3 DNS Servers limitation known issues : [Debugging DNS Resolution | Kubernetes](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fkubernetes.io%2Fdocs%2Ftasks%2Fadminister-cluster%2Fdns-debugging-resolution%2F%23known-issues&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=x1ujYE8V2uiNOuCf1zIFSuovA9smBYmvgULSrQVb7sQ%3D&reserved=0)


[Create a private Azure Kubernetes Service cluster - Azure Kubernetes Service | Microsoft Docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Fprivate-clusters%23hub-and-spoke-with-custom-dns&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=aCthWgMsBEYNhr9UgS8IuVwNqcFabXTt2QgtSkZdH4Q%3D&reserved=0)

 




Summary:
To configure the Hub and Spoke technology to integrate AKS with the CUSTOM DNS servers we have 2 scenarios which will explain below.
a-	When the DNS Server is running on Azure
b-	When the DNS server is running on Prem

Note: When Not using Custom DNS servers the resolution is done using the Default Azure DNS server since the AKS VNET is automatically linked to the Private  DNS zone by default (cluster VNET) and this can be resolved.

In these scenarios we can use a FORWARDER on the DNS server (anything that the DNS does not know how to resolve will be sent to the Forwarder server) or we can use a CONDITIONAL FORWADER (this is a rule-based condition created from a Domain name portion like  privatelink.westus3.azmk8s.io, so any request to this domain will be sent to the DNS server set on this conditional forwarder rule).

Option A: When the DNS Server is running on Azure

1.	Make sure the DNS Server VNET is PEERED with the AKS VNET for regular network connectivity (Nodes to reach the DNS Server).
2.	Make sure that the Private DNS Zone has a VIRTUAL LINK to the VNET for the DNS Server to be able to resolve the *.privatelink.$REGION.azmk8s.io
3.	Add the Azure DNS server 168.63.129.16  OR  conditional forwarder on the CUSTOM DNS server, this will be enough to resolve since this is liked to the private DNS zone.



Option B: When the DNS Server is running ONPREMISE Azure

1.	Link the PRIV AKS VNET to the DNS Server if this is on Prem this needs to be done with EXPRESS ROUTE or VPN.
2.	Create a BIND DNS Server on Azure as a Conditional Forwarder (this DOES Not have to use the Azure Default DNS, the magic here is just the DNS FORWARDER 168.63.129.16).

HOW TO CONFIGURE A BIND CONDITIONAL FORWARDER.
Local File 
[How To Configure Bind as a Caching or Forwarding DNS Server on Ubuntu 14.04 | DigitalOcean](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.digitalocean.com%2Fcommunity%2Ftutorials%2Fhow-to-configure-bind-as-a-caching-or-forwarding-dns-server-on-ubuntu-14-04&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=ZT6Wkr2t3r00%2BDr3pX06z338cHnG%2FzgkMwlpDx0%2BUaY%3D&reserved=0)
[How to Setup Forward Only DNS Server on Ubuntu & Debian (tecadmin.net)](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Ftecadmin.net%2Fsetup-forward-only-dns-server-on-ubuntu-linuxmint%2F&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=tOuNprvMONPvLoTPmxMxetRH5lmtKHXnoCjpYcMHTr4%3D&reserved=0)

3.	Linked the VNET for the Bind Conditional Forwarder to the Private DNS Zone using a virtual link.
4.	Link the OnPrem DNS Server to the Bind Conditional Forwarder VNET in order for Customer DNS server to reach the Bind Server, this needs to be done with EXPRESS ROUTE or VPN connections.
5.	Make sure the Bind DNS Server uses the 168.63.129.16 as the forwarder, here I am using the allow query as 0.0.0.0/0 to accept all requests for testing purposes.

 

6.	Edit the CUSTOM DNS on PREM and add this Conditional Forwarder on the DNS settings. 
 

7.	The AKS VNET should have the OnPrem Custom DNS Server as the 1st server on the list, the request will go out to the Custom DNS Server OnPrem, the DNS Server will forward that to the BIND server, then the bind Server will forward that to the Azure DNS Server, in this case since the BIND DNS VNET is linked to the Private DNS Zone, the Azure 168.63.129.16 server will be able to resolve the private endpoint.

[Create a private Azure Kubernetes Service cluster - Azure Kubernetes Service | Microsoft Docs](https://nam06.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdocs.microsoft.com%2Fen-us%2Fazure%2Faks%2Fprivate-clusters%23hub-and-spoke-with-custom-dns&data=04%7C01%7CRandall.Gatgens%40microsoft.com%7C85175a975b57452e89db08d9ecf4d608%7C72f988bf86f141af91ab2d7cd011db47%7C1%7C0%7C637801358581147645%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000&sdata=aCthWgMsBEYNhr9UgS8IuVwNqcFabXTt2QgtSkZdH4Q%3D&reserved=0)

 

==================================================


