# Active Directory in Azure — Complete Lab Walkthrough

[← Back to the concise project overview](../README.md)

This document preserves the original deployment steps, 13 documented implementation stages, screenshots, environment details, observed outcomes, and limitations.

# Deploying Active Directory Domain Services in Azure

![Microsoft Azure and Active Directory](https://i.imgur.com/pU5A58S.png)

## Project overview

This historical lab documents an on-premises-style **Active Directory Domain Services (AD DS)** environment hosted on Azure virtual machines. The walkthrough connects a Windows client to a Windows Server domain controller, configures DNS, creates organizational units and accounts, and tests domain access.

**Skills demonstrated:** Azure VM provisioning, private networking, DNS configuration, Windows Server administration, domain membership, and identity management.

## Lab environment

| Component | Documented setup |
| --- | --- |
| Cloud platform | Microsoft Azure Virtual Machines |
| Domain controller (DC) | Windows Server 2022 |
| Client-1 | Windows 10 (21H2) |
| Identity service | Active Directory Domain Services |
| Administration | Remote Desktop and PowerShell ISE |
| Network | Shared Azure virtual network and subnet |

**Architecture at a glance:** `Client-1 (Windows 10) → Azure VNet → Domain Controller (Windows Server / AD DS / DNS)`

> **Lab security:** The accounts, permissions, remote-access rules, and example domain in this tutorial are from a test environment. Apply least privilege and approved access controls in any real deployment.

## Implementation and validation

### 1. Create the Azure virtual machines

![Azure virtual machine configuration](https://imgur.com/wUFZnxu.png)

- Create a Windows Server VM for the domain controller and a Windows 10 VM named **Client-1**.
- Place both VMs in the same Azure region and virtual network so they can communicate.
- Record their private IP addresses and review the relevant network settings.

### 2. Configure a stable private IP for the domain controller

![Azure private IP configuration](https://imgur.com/IKA26tB.png)

- In the Azure portal, open the domain controller's network interface.
- Under **IP configurations**, change the private IP allocation from dynamic to **Static**, then save.
- This provides a consistent address for clients using the domain controller as DNS.

### 3. Review the network topology

![Azure VM network topology](https://imgur.com/oJ72bf9.png)

The original lab reviewed the Azure topology to confirm that both VMs shared a virtual network and to identify their individual IP addresses and Network Security Groups (NSGs).

### 4. Validate connectivity between Client-1 and the domain controller

![Client-to-domain-controller ping test](https://imgur.com/vMMg3os.png)

- From Client-1, test connectivity to the domain controller's **private IP address** using `ping`.
- The first ICMP echo requests were blocked by Windows Firewall in the documented test.
- After allowing the relevant ICMPv4 echo-request traffic in the lab, the requests received replies.

**Validation observed:** ICMP connectivity between the two VMs after the lab firewall adjustment. This is a network test, not by itself proof that AD DS is functioning.

### 5. Install the AD DS server role

![Installing Active Directory Domain Services](https://imgur.com/DmOn0oJ.png)

Open **Server Manager → Add Roles and Features** on the Windows Server VM. Select **Active Directory Domain Services** and complete the installation wizard.

### 6. Promote the server to a domain controller

![Domain controller promotion wizard](https://imgur.com/Gx6TRrF.png)

- Use the Server Manager notification to select **Promote this server to a domain controller**.
- In the deployment configuration wizard, select **Add a new forest** and provide the lab domain name.
- Continue through the wizard, review the NetBIOS name, and complete the installation.
- Restart the domain controller when prompted.

### 7. Create organizational units and test accounts

![Active Directory organizational units](https://imgur.com/TtbI8ql.png)

In **Active Directory Users and Computers**, create the **ADMINS** and **EMPLOYEES** organizational units described in the lab. Create a test account named **Jane Doe**.

### 8. Test administrative access

![Domain administrator group membership](https://imgur.com/k31BFyT.png)

The original walkthrough added the Jane Doe test account to **Domain Admins** and used it for subsequent administrative tasks.

**Security note:** Domain Admins is a highly privileged group. This historical test configuration should not be used as the default permission model for routine users.

### 9. Point Client-1 DNS to the domain controller

![Client-1 DNS configuration in Azure](https://imgur.com/06vkRgk.png)

- Copy the domain controller's **private IP address**.
- Open Client-1's Azure network interface DNS settings.
- Select custom DNS and use the domain controller's private address.
- Apply the change and reconnect to Client-1 as described in the lab.

### 10. Join Client-1 to the domain

![Joining Windows Client-1 to the domain](https://imgur.com/Jb8ZBz4.png)

- Open Windows system properties on Client-1.
- Change the computer's membership from a workgroup to the lab domain.
- Supply authorized domain credentials when requested.
- Verify the computer appears under **Computers** in Active Directory Users and Computers.

**Validation observed:** The original lab documents Client-1 appearing in the domain controller's computer objects.

### 11. Configure remote access for lab users

![Remote Desktop user-access settings](https://imgur.com/L5jcTeg.png)

The lab added domain users to the Windows Remote Desktop access settings and tested sign-in with a non-administrative account. In production, remote access should be limited to explicitly authorized users rather than broad groups.

### 12. Create additional test accounts with PowerShell

![PowerShell ISE test-account creation](https://imgur.com/p5KB13G.png)

The original walkthrough ran a PowerShell script to create multiple users in the Employees organizational unit.

**Reproducibility note:** The script itself is **not included in this repository**. The screenshot documents the historical action, but the README cannot serve as an executable account-provisioning guide without that source.

### 13. Validate standard-user login

![Testing a non-administrative domain login](https://imgur.com/T4YkCeq.png)

After creating the accounts, the lab signed into Client-1 using a regular domain user to check that non-administrative domain access worked.

## Documented outcomes

| Check | Observation from the original lab |
| --- | --- |
| Private networking | Both VMs were shown in the Azure network topology |
| ICMP reachability | Client-1 pinged the DC after the test firewall rule changed |
| Domain setup | Windows Server was promoted to a domain controller |
| Client membership | Client-1 appeared in Active Directory computer objects |
| User access | Administrative and standard-user sign-ins were demonstrated |

## Lessons and limitations

This project connects Azure networking, DNS, and Active Directory into one Windows identity workflow. The original README provides screenshots and narrative steps, but does **not** include infrastructure-as-code, the PowerShell account-creation script, automated tests, or detailed security configuration exports. Those would be useful follow-up portfolio artifacts if they are available from the original lab.

**Cleanup:** Remove unused Azure test resources when the lab is complete to avoid unnecessary charges.
