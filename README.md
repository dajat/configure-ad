# Deploying Active Directory Domain Services in Azure

![Azure Active Directory lab](https://i.imgur.com/pU5A58S.png)

**Azure VMs · Windows Server 2022 · AD DS · DNS · PowerShell · Identity Management**

## Business problem

Managing employees, devices, and authentication separately can create inconsistent access and additional administrative work. This **Azure lab** explores how a centralized Active Directory domain can organize identities and connect Windows computers.

**Objective:** Deploy a working test domain controller, join a Windows client to the domain, and verify basic user access.

## Why I chose this approach

I wanted to understand how **cloud networking, DNS, and identity services** depend on one another. Rather than testing authentication alone, I first established VM connectivity, configured a consistent private IP for the domain controller, and pointed the client at its DNS service.

## Solution and validation

I created a **Windows Server domain controller** and **Windows 10 client (Client-1)** within an Azure virtual network. I installed Active Directory Domain Services, created organizational units and test accounts, configured DNS, and joined Client-1 to the domain.

| Validation point | Documented observation |
| --- | --- |
| Network connectivity | Client-to-DC ping succeeded after a lab firewall adjustment |
| Domain membership | Client-1 appeared in Active Directory computer objects |
| Identity access | Administrative and standard-user sign-in tests were demonstrated |

The walkthrough also documents a PowerShell user-creation exercise, but its script is not included in this repository.

## Business value and lessons

The lab shows the foundations of **centralized user management, domain authentication, and infrastructure troubleshooting**. It reinforced that successful connectivity is necessary but not sufficient to validate identity services.

**What I'd improve next:** Automate provisioning and repeatable access checks, document least-privilege permissions, and version infrastructure configuration. These are future improvements.

## Full lab documentation

**[View all 13 implementation steps, screenshots, environment details, and validation notes](docs/lab-walkthrough.md).**

*This was a historical learning lab, not a production identity deployment. Its test permissions and remote-access settings are not security recommendations.*
