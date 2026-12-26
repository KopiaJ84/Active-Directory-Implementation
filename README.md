# ABC Business Solutions | Active Directory Implementation and Windows Domain Management

## Project summary

This hands-on IT infrastructure project demonstrates how a small business can centrally manage employee accounts, computers, security settings, and access to company files using Microsoft Active Directory.

I built a virtual home lab for **ABC Business Solutions**, a simulated small business, using Oracle VirtualBox, Windows Server 2022, and Windows 11 Enterprise. I configured a domain controller, DNS, departmental organizational units, employee accounts, security groups, Group Policy, and shared-folder permissions. I then joined a Windows workstation to the domain and tested employee sign-in, policy enforcement, authorized and unauthorized file access, and the health of the domain.

In a business, Active Directory gives IT staff a central place to manage who can sign in, which resources employees can access, and which computer settings they can change. Instead of managing every computer separately, IT can administer these settings from a central server.

**Project type:** Hands-on technology implementation and technical walkthrough  
**Environment:** Isolated, on-premises-style virtual home lab  
**Languages and command-line tools:** Windows PowerShell and Windows Command Prompt (CMD)  
**Intended roles:** Help Desk Technician, IT Support Specialist, and Junior Systems Administrator

### Technologies used

| Technology | Purpose |
| --- | --- |
| Oracle VirtualBox | Hosts the two virtual computers |
| Windows Server 2022 Standard Evaluation | Hosts the domain controller and company file share |
| Windows 11 Enterprise Evaluation | Simulates an employee workstation |
| Active Directory Domain Services (AD DS) | Centrally manages accounts, computers, and authentication |
| DNS Server | Translates domain and computer names into IP addresses |
| Active Directory Users and Computers (ADUC) | Organizes departments, users, and security groups |
| Group Policy Management (GPMC) | Configures and applies employee restrictions |
| SMB file sharing and NTFS | Controls access to shared company files |
| PowerShell and CMD | Verifies configuration and diagnoses connectivity and service health |
| GitHub | Documents the implementation and supporting screenshots |

### Lab architecture

```text
                        ABC Business Solutions
                    Domain: abcsolutions.local

            VirtualBox internal network: ABC-LAB
                        192.168.10.0/24
                  ┌────────────┴────────────┐
                  │                         │
              ABC-DC01                  ABC-WIN11
          Windows Server 2022        Windows 11 Enterprise
            192.168.10.10              192.168.10.20
           AD DS / DNS / GPO          Employee workstation
           CompanyShare (SMB)         DNS: 192.168.10.10
```

| Configuration | Domain controller | Workstation |
| --- | --- | --- |
| VirtualBox VM name | DC01 | ABC-WIN11 |
| Windows hostname | ABC-DC01 | ABC-WIN11 |
| Operating system | Windows Server 2022 Standard Evaluation | Windows 11 Enterprise Evaluation |
| IPv4 address | 192.168.10.10 | 192.168.10.20 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Preferred IPv4 DNS server | 127.0.0.1 (local DNS service) | 192.168.10.10 |
| Default gateway | None | None |
| VirtualBox network | Internal Network — ABC-LAB | Internal Network — ABC-LAB |
| Active Directory domain | abcsolutions.local | abcsolutions.local |

**NetBIOS domain name:** `ABCSOLUTIONS`  
**Domain controller FQDN:** `ABC-DC01.abcsolutions.local`  
**Network share:** `\\ABC-DC01\CompanyShare`

The VM label in VirtualBox and the actual Windows hostname are separate settings. This lab uses time-limited evaluation editions for learning, not a production deployment. The private network requires no internet gateway for internal communication.

## Table of contents

1. [Virtual machine setup](#1-virtual-machine-setup)
2. [Network configuration](#2-network-configuration)
3. [Active Directory installation and domain creation](#3-active-directory-installation-and-domain-creation)
4. [DNS configuration and verification](#4-dns-configuration-and-verification)
5. [Organizational units](#5-organizational-units)
6. [Employee accounts and security groups](#6-employee-accounts-and-security-groups)
7. [Windows 11 domain join](#7-windows-11-domain-join)
8. [Group Policy configuration and testing](#8-group-policy-configuration-and-testing)
9. [File sharing and permissions](#9-file-sharing-and-permissions)
10. [Troubleshooting and diagnostics](#10-troubleshooting-and-diagnostics)
11. [Final results](#final-results)
12. [Skills demonstrated and conclusion](#skills-demonstrated-and-conclusion)

---

## Written demonstration

The following walkthrough documents the lab configuration, the steps needed to reproduce it, and the observed results. The screenshots are captured from the actual lab. Passwords and product keys are intentionally not included.

## 1. Virtual machine setup

**Objective:** Create a server and an employee workstation without requiring two physical computers.

### 1.1 Create the Windows Server VM

1. Open Oracle VirtualBox Manager and click **New**.
2. Name the virtual machine `DC01`.
3. Select the Windows Server 2022 evaluation ISO and choose the matching 64-bit Windows Server operating system type.
4. Use manual installation by skipping unattended installation if the wizard offers that choice.
5. Allocate memory, processors, and a dynamically allocated virtual hard disk appropriate for the host computer. For a similar small lab, 2–4 GB RAM and a 60 GB virtual disk are a reasonable starting allocation for the server; adjust to available resources.
6. If needed, open **Settings > Storage**, select the virtual optical drive, and attach the Server ISO.
7. Start the VM. In Windows Setup, select the language and keyboard layout, click **Install now**, and select **Windows Server 2022 Standard Evaluation (Desktop Experience)**.
8. Choose **Custom: Install Windows only** and select the new, empty virtual disk. Do not select a disk from the physical host.
9. Finish the installation, set the local Administrator password, and sign in.

![VirtualBox Manager displaying the server and Windows 11 virtual machines](images/01-VirtualBox-Lab-Environment.png)

*VirtualBox lab overview. The VM label DC01 identifies the server; the Windows hostname is configured separately. The overview reflects an earlier network configuration; the final isolated network appears in Section 2.*

10. Press **Windows + R**, enter `winver`, and press Enter to verify the operating system.

![Windows Server 2022 operating system verification](images/01-Windows-Server-2022-OS-Verification.png)

*Windows Server 2022 Standard Evaluation installed successfully.*

### 1.2 Create the Windows 11 VM

1. In VirtualBox Manager, click **New** and name the second virtual machine `ABC-WIN11`.
2. Select the Windows 11 Enterprise evaluation ISO as the installation media. Choose Windows 11 (64-bit).
3. Use manual installation if necessary.
4. Configure the workstation with 4 GB RAM, two virtual CPUs, and an 80 GB virtual disk, as shown in the lab's VM configuration. Keep enough memory available for the host computer.
5. In the VM settings, use EFI, TPM 2.0, and Secure Boot for the Windows 11 installation.
6. Under **Settings > Storage**, attach the ISO to the virtual optical drive if it is not already attached.
7. Start the VM and complete Windows Setup on its empty virtual disk. Select Windows 11 Enterprise Evaluation if prompted to select an edition.
8. Complete the setup and create a local administrator account for the workstation (in this lab, `LabAdmin`).
9. After installation, remove the ISO from the virtual optical drive if it would otherwise initiate Windows Setup again.
10. Sign in and use `winver` to verify the installed Windows edition.

![Windows 11 installation in VirtualBox](images/01-Windows-11-Installation.png)

![Windows 11 Enterprise Evaluation operating system verification](images/01-Windows-11-Enterprise-Verification.png)

**Expected result:** Both virtual machines boot into their installed operating systems.  
**Observed result:** Windows Server 2022 and Windows 11 Enterprise Evaluation were installed and verified.

---

## 2. Network configuration

**Objective:** Place both computers on a private network so they can communicate and the workstation can locate the domain controller.

### 2.1 Configure the VirtualBox internal network

1. Shut down both virtual machines before changing their virtual network adapters.
2. Select `DC01` in VirtualBox Manager and open **Settings > Network > Adapter 1**.
3. Check **Enable Network Adapter**.
4. Set **Attached to** to **Internal Network** and enter `ABC-LAB` as the network name.
5. Leave **Cable Connected** selected under the adapter's advanced settings, then save.
6. Repeat the exact same configuration for `ABC-WIN11`. Both internal network names must match.

![Server attached to the ABC-LAB internal network](images/02-VirtualBox-Server-Network-Settings.png)

![Workstation attached to the same ABC-LAB internal network](images/02-VirtualBox-Client-Network-Settings.png)

### 2.2 Configure the server hostname and static IP address

1. Start the server and sign in as Administrator.
2. Open **Server Manager > Local Server** and click the computer name.
3. In **System Properties > Computer Name**, click **Change** and set the computer name to `ABC-DC01`. Click **OK** and restart.
4. Press **Windows + R**, type `ncpa.cpl`, and press Enter.
5. Right-click the active Ethernet adapter and select **Properties**.
6. Select **Internet Protocol Version 4 (TCP/IPv4) > Properties**.
7. Select **Use the following IP address** and enter:

   | Setting | Value |
   | --- | --- |
   | IP address | 192.168.10.10 |
   | Subnet mask | 255.255.255.0 |
   | Default gateway | Leave blank |
   | Preferred DNS server | 127.0.0.1 |
   | Alternate DNS server | Leave blank |

8. Click **OK > Close**. The server's loopback DNS address points to its own DNS service, which becomes available when DNS is installed with Active Directory.
9. Open Command Prompt and run:

   ```cmd
   hostname
   ipconfig /all
   ```

![Server static IPv4 settings](images/02-Server-Static-IP-Configuration.png)

![Server IP configuration verification](images/02-Server-IPConfig-Verification.png)

*The verified server address is 192.168.10.10. The server's DNS service runs locally; the final IP configuration also lists the IPv6 loopback address.*

### 2.3 Configure the workstation hostname and static IP address

1. Start the Windows 11 VM and sign in with the local administrator account.
2. Open **Settings > System > About > Rename this PC** (or use `sysdm.cpl`, then **Computer Name > Change**).
3. Enter `ABC-WIN11` and restart if prompted.
4. Press **Windows + R**, enter `ncpa.cpl`, and open the Ethernet adapter's **Properties**.
5. Open **Internet Protocol Version 4 (TCP/IPv4) > Properties**.
6. Enter the following settings:

   | Setting | Value |
   | --- | --- |
   | IP address | 192.168.10.20 |
   | Subnet mask | 255.255.255.0 |
   | Default gateway | Leave blank |
   | Preferred DNS server | 192.168.10.10 |
   | Alternate DNS server | Leave blank |

7. Save the settings and run `ipconfig /all` in Command Prompt.

![Workstation static IP address and domain DNS settings](images/02-Client-IP-and-DNS-Configuration.png)

![Workstation IP configuration verification](images/02-Client-IPConfig-Verification.png)

The workstation must use the domain controller as its DNS server so it can find Active Directory. Public DNS servers do not know the lab's private domain. Connectivity is verified in [Section 10](#10-troubleshooting-and-diagnostics).

**Expected result:** Both computers have fixed addresses on the same subnet and the workstation points to the domain controller for DNS.  
**Observed result:** Both static configurations were verified, and the later ping test returned all four replies.

---

## 3. Active Directory installation and domain creation

**Objective:** Turn the Windows Server into a domain controller that centrally manages accounts and authentication.

### 3.1 Install Active Directory Domain Services

1. Sign in to `ABC-DC01` as Administrator.
2. Open **Server Manager > Manage > Add Roles and Features**.
3. Click **Next**, choose **Role-based or feature-based installation**, then click **Next**.
4. Select the local server and click **Next**.
5. Select **Active Directory Domain Services** and click **Add Features** when prompted.
6. Continue through the remaining pages and click **Install**.
7. Wait for the role installation to finish.

### 3.2 Promote the server to a domain controller

1. In Server Manager, click the notification flag and select **Promote this server to a domain controller**.
2. Select **Add a new forest**.
3. Enter `abcsolutions.local` as the root domain name and click **Next**.
4. For this single Windows Server 2022 lab, select the Windows Server 2016 functional levels; keep **DNS Server** and **Global Catalog** selected.
5. Enter and confirm a strong Directory Services Restore Mode (DSRM) password. Do not publish this password.
6. Continue past the DNS options. Confirm the NetBIOS domain name is `ABCSOLUTIONS`.
7. Keep the default database, log, and SYSVOL paths.
8. Review the configuration, allow the prerequisite check to complete, and click **Install** when ready.
9. Allow the server to restart. Sign in using the domain Administrator account.

### 3.3 Verify the deployment

Open Windows PowerShell as Administrator and run:

```powershell
Get-WindowsFeature AD-Domain-Services,DNS
Get-ADForest | Format-List Name,RootDomain,Domains,ForestMode,GlobalCatalogs
Get-ADDomainController -Identity ABC-DC01 |
    Format-List Name,HostName,Domain,Forest,IPv4Address,IsGlobalCatalog,Enabled
```

![Active Directory Domain Services and DNS roles installed](images/03-AD-DS-Installation-Verification.png)

![Active Directory forest verification in PowerShell](images/03-AD-Forest-Verification.png)

![Domain controller details including hostname, domain, IP address and Global Catalog](images/03-Domain-Controller-Configuration.png)

**Expected result:** The server runs AD DS and DNS and becomes the first domain controller in the new forest.  
**Observed result:** The roles are installed, the forest is `abcsolutions.local` with Windows2016Forest mode, and ABC-DC01 is an enabled domain controller and Global Catalog server at 192.168.10.10.

---

## 4. DNS configuration and verification

**Objective:** Ensure that computers can find the domain controller by name rather than needing to know its IP address.

### 4.1 Inspect the forward lookup zone

1. On ABC-DC01, open **Server Manager > Tools > DNS**.
2. Expand the server, then expand **Forward Lookup Zones**.
3. Select `abcsolutions.local`.
4. Verify that the host (A) record for `abc-dc01` points to `192.168.10.10`. Verify the domain's own address record as well.
5. Review the zone and its service records. Active Directory uses DNS service location (SRV) records to help clients discover domain services.

![DNS Manager showing the abcsolutions.local zone and host A records](images/04-DNS-Host-Record-Verification.png)

### 4.2 Test name resolution and domain discovery

Once the domain and client network are configured, open Command Prompt and run:

```cmd
nslookup abcsolutions.local
nslookup ABC-DC01.abcsolutions.local
nslookup -type=SRV _ldap._tcp.dc._msdcs.abcsolutions.local
```

![Successful domain name, domain controller and LDAP SRV record lookups](images/04-DNS-Domain-Resolution-Test.png)

*The domain and domain controller resolve to 192.168.10.10, and the LDAP SRV lookup identifies the domain controller on port 389.*

**Expected result:** DNS returns the domain controller's address and the service record needed for domain discovery.  
**Observed result:** Both address lookups and domain-controller discovery succeeded.

---

## 5. Organizational units

**Objective:** Organize company resources by department so that users and computers can be managed efficiently.

An organizational unit (OU) is like a folder inside Active Directory. It helps IT group related accounts and apply administrative policies to the appropriate part of the business.

### 5.1 Create the OU structure

1. On ABC-DC01, open **Server Manager > Tools > Active Directory Users and Computers**.
2. Expand `abcsolutions.local`.
3. Right-click the domain and select **New > Organizational Unit**.
4. Enter `Employees` and click **OK**. Leave protection from accidental deletion enabled.
5. Repeat at the domain level to create `Groups` and `Workstations`.
6. Right-click **Employees > New > Organizational Unit** and create the four departmental OUs: `Finance`, `Human Resources`, `IT`, and `Sales`.

```text
abcsolutions.local
├── Domain Controllers (built-in)
├── Employees
│   ├── Finance
│   ├── Human Resources
│   ├── IT
│   └── Sales
├── Groups
└── Workstations
```

*The tree shows the relevant lab OUs, not every built-in Active Directory container.*

![Departmental organizational units in Active Directory Users and Computers](images/05-Organizational-Units-Structure.png)

### 5.2 Verify the organizational units using PowerShell

```powershell
Get-ADOrganizationalUnit -Filter * |
    Sort-Object DistinguishedName |
    Format-Table Name,DistinguishedName -AutoSize
```

![PowerShell verification of the organizational unit structure](images/05-PowerShell-OU-Verification.png)

**Expected result:** The department OUs appear beneath Employees, with separate Groups and Workstations OUs.  
**Observed result:** Active Directory and PowerShell show the organizational structure. Sales is available for future users, and Workstations is available for organizing computer accounts.

---

## 6. Employee accounts and security groups

**Objective:** Create employee identities and assign resource access based on job responsibilities.

### 6.1 Create employee accounts

| Employee | Username | Department OU |
| --- | --- | --- |
| John Smith | jsmith | IT |
| Esther Jenkins | ejenkins | Human Resources |
| Mike Davis | mdavis | Finance |

1. In **Active Directory Users and Computers**, expand **abcsolutions.local > Employees > IT**.
2. Right-click **IT > New > User**.
3. Enter John as the first name, Smith as the last name, and `jsmith` as the user logon name.
4. Click **Next**, enter a unique password that meets the domain's password policy, and choose the password-change option appropriate for the account.
5. Click **Next > Finish**. Keep the employee account a standard user rather than adding it to administrative groups.
6. Repeat in **Human Resources** for Esther Jenkins (`ejenkins`) and in **Finance** for Mike Davis (`mdavis`).

![John Smith in the IT organizational unit](images/06-IT-Department-John-Smith.png)

![Esther Jenkins in the Human Resources organizational unit](images/06-HR-Department-Esther-Jenkins.png)

![Mike Davis in the Finance organizational unit](images/06-Finance-Department-Mike-Davis.png)

### 6.2 Create role-based security groups

Security groups allow an administrator to grant permissions to a group rather than configuring access separately for each employee.

1. In Active Directory Users and Computers, select the **Groups** OU.
2. Right-click **Groups > New > Group**.
3. Enter `IT_Support` as the group name.
4. Choose **Global** for the group scope and **Security** for the group type.
5. Click **OK**.
6. Repeat the same steps to create `HR_Staff`.

![IT_Support and HR_Staff security groups in the Groups OU](images/06-Security-Groups-Creation.png)

### 6.3 Assign group membership

1. Double-click **IT_Support**, open the **Members** tab, and click **Add**.
2. Enter `jsmith`, click **Check Names**, then **OK > Apply**.
3. Open **HR_Staff > Members > Add** and enter `ejenkins`.
4. Click **Check Names > OK > Apply**.
5. Leave Mike Davis in Finance without granting access to the IT-only share.

![IT_Support group membership showing John Smith](images/06-IT-Support-Group-Membership.png)

![HR_Staff group membership showing Esther Jenkins](images/06-HR-Staff-Group-Membership.png)

| Security group | Verified member | Business purpose |
| --- | --- | --- |
| IT_Support | John Smith | Access to the IT-only CompanyShare folder |
| HR_Staff | Esther Jenkins | Separate HR role; not granted IT share permissions |

**Expected result:** Employees are organized by department, with IT and HR users assigned to their respective security groups.  
**Observed result:** All three employee accounts and the two group memberships are visible in ADUC. John and Esther were selected for the later access tests; a separate Mike sign-in was not documented.

---

## 7. Windows 11 domain join

**Objective:** Connect the Windows 11 workstation to Active Directory so employees can sign in with domain-managed accounts.

### 7.1 Join ABC-WIN11 to the domain

1. Keep ABC-DC01 running and start ABC-WIN11.
2. Sign in to ABC-WIN11 using its local administrator account.
3. Verify that its DNS server is `192.168.10.10` using `ipconfig /all`. If needed, verify domain discovery with the DNS commands in Section 4.
4. Press **Windows + R**, enter `sysdm.cpl`, and press Enter.
5. Open the **Computer Name** tab and click **Change**.
6. Confirm the computer name is `ABC-WIN11`. Under **Member of**, select **Domain** and type `abcsolutions.local`.
7. Click **OK** and enter authorized domain administrator credentials when prompted.
8. Confirm the successful welcome message and restart.

![Windows workstation successfully joined to abcsolutions.local](images/07-Successful-Domain-Join.png)

### 7.2 Verify domain membership

Open PowerShell on the workstation and run:

```powershell
Get-ComputerInfo | Select-Object CsName,OsName,CsDomain,CsPartOfDomain
```

![ABC-WIN11 domain membership verified in PowerShell](images/07-Workstation-Domain-Membership.png)

*The workstation belongs to abcsolutions.local, with CsPartOfDomain reporting True.*

### 7.3 Test domain authentication

1. Sign out of the local administrator account.
2. Select **Other user** on the Windows sign-in screen.
3. Enter `ABCSOLUTIONS\jsmith` (or `jsmith@abcsolutions.local`) and John's assigned password.
4. Open PowerShell after signing in and run:

```powershell
whoami
$env:USERDNSDOMAIN
$env:LOGONSERVER
hostname
```

![John Smith authenticated to ABCSOLUTIONS on ABC-WIN11 using ABC-DC01](images/07-Domain-Authentication-Verification.png)

**Expected result:** John can sign in to ABC-WIN11 using his domain account.  
**Observed result:** The domain join succeeded, and the authentication output identifies John Smith, the ABCSOLUTIONS.LOCAL domain, ABC-DC01 as the logon server, and ABC-WIN11 as the workstation.

---

## 8. Group Policy configuration and testing

**Objective:** Centrally restrict employee access to system settings.

Group Policy allows IT to configure rules once and apply them to the appropriate users or computers across the domain. In this lab, the policy restricts employee access to Control Panel and PC settings.

### 8.1 Create and link the Group Policy Object (GPO)

1. On ABC-DC01, open **Server Manager > Tools > Group Policy Management**.
2. Expand **Forest: abcsolutions.local > Domains > abcsolutions.local**.
3. Right-click the **Employees** OU.
4. Select **Create a GPO in this domain, and Link it here**.
5. Enter `Employee_Desktop_Policy` and click **OK**.
6. Verify that the policy appears beneath Employees and its link is enabled. Leave the normal inheritance settings in place.

![Employee_Desktop_Policy created and linked to the Employees OU](images/08-Group-Policy-Creation-and-OU-Link.png)

### 8.2 Configure the restriction

1. Right-click **Employee_Desktop_Policy** and select **Edit**.
2. Navigate to **User Configuration > Policies > Administrative Templates > Control Panel**.
3. Double-click **Prohibit access to Control Panel and PC settings**.
4. Select **Enabled**, click **Apply**, then **OK**.
5. Close the Group Policy Management Editor.

![Prohibit access to Control Panel and PC settings enabled](images/08-Control-Panel-Restriction-Enabled.png)

### 8.3 Apply and verify the policy

1. On ABC-WIN11, sign in as John Smith, a standard domain employee in the IT OU beneath Employees.
2. Open Command Prompt or PowerShell and enter:

   ```cmd
   gpupdate /force
   ```

3. Wait for the computer and user policy updates to complete successfully.

![Group Policy update completed successfully](images/08-Group-Policy-Update-Success.png)

4. Run:

   ```cmd
   gpresult /r
   ```

5. In the user settings section, verify that `Employee_Desktop_Policy` appears under **Applied Group Policy Objects**.

![Group Policy results confirming Employee_Desktop_Policy was applied](images/08-Group-Policy-Results.png)

### 8.4 Test the restriction

1. While signed in as John Smith, press **Windows + R**.
2. Enter `control.exe` and click **OK**.
3. Verify that Windows prevents access and displays a restriction message.

![Control Panel access blocked for the employee by Group Policy](images/08-Group-Policy-Restriction-Test.png)

**Expected result:** The employee policy applies to John and prevents him from opening Control Panel.  
**Observed result:** The policy refresh completed successfully, the GPO appeared in the applied policy list, and Windows blocked the Control Panel test.

---

## 9. File sharing and permissions

**Objective:** Give authorized IT employees access to a shared folder while preventing unauthorized employees from accessing it.

Share permissions control access over the network. NTFS permissions control access to the underlying files and folders. Both apply when a user connects to a network share, and effective access is limited by the more restrictive permission.

### 9.1 Create the shared folder

1. Sign in to ABC-DC01 as the domain Administrator.
2. Open **File Explorer > This PC > Local Disk (C:)**.
3. Create a new folder named `CompanyShare`, resulting in the path `C:\CompanyShare`.

![CompanyShare folder created on ABC-DC01](images/09-CompanyShare-Folder-Creation.png)

### 9.2 Configure share permissions

1. Right-click **CompanyShare > Properties > Sharing > Advanced Sharing**.
2. Check **Share this folder** and set the share name to `CompanyShare`.
3. Click **Permissions > Add**.
4. Enter `IT_Support`, click **Check Names**, and click **OK**.
5. Grant the group **Allow: Change** and **Allow: Read**. Do not grant Full Control to the IT employee group.
6. Retain appropriate administrator access, and remove the broad Everyone entry if present.
7. Click **Apply > OK** and save the sharing configuration.

![IT_Support assigned Change and Read share permissions](images/09-CompanyShare-Share-Permissions.png)

### 9.3 Configure NTFS permissions

1. Open **CompanyShare > Properties > Security > Advanced**.
2. On this lab folder only, select **Disable inheritance**. Convert inherited permissions into explicit permissions so that required administrator and system entries can be retained.
3. Review the entries and remove any broad user-access entries that would grant ordinary employees access. Retain SYSTEM and Administrators with Full Control and the appropriate CREATOR OWNER entry.
4. Click **Add > Select a principal**, enter `IT_Support`, then click **Check Names > OK**.
5. Assign **Allow: Modify** and set **Applies to** to **This folder, subfolders and files**.
6. Click **OK > Apply > OK**.

![Advanced NTFS permissions showing IT_Support Modify access](images/09-CompanyShare-NTFS-Permissions.png)

| Permission layer | IT_Support | Other standard employees |
| --- | --- | --- |
| Network share | Change and Read | No grant through IT_Support |
| NTFS | Modify | No grant to the IT-only folder |
| Effective network access | Read, create, edit and delete permitted files | Denied unless separately authorized |

### 9.4 Test authorized employee access

1. On ABC-WIN11, sign in as `ABCSOLUTIONS\jsmith`.
2. Open File Explorer and enter `\\ABC-DC01\CompanyShare` in the address bar.
3. Press Enter and confirm that John can open the shared folder.

![John Smith successfully accessing CompanyShare](images/09-Authorized-User-Access.png)

4. Inside the folder, right-click an empty area and choose **New > Text Document** (or open Notepad and save directly into the share).
5. Name the document `IT-Access-Test.txt` and enter non-sensitive test text.
6. Save the document and confirm it appears in the network folder.

![Authorized IT employee successfully created the test document](images/09-Authorized-User-Write-Test.png)

### 9.5 Test unauthorized employee access

1. Sign John out of ABC-WIN11.
2. Select **Other user** and sign in as `ABCSOLUTIONS\ejenkins`.
3. Open PowerShell and run:

   ```powershell
   whoami
   Get-ChildItem "\\ABC-DC01\CompanyShare" -ErrorAction Stop
   ```

4. Confirm that Windows refuses access to the folder.

![Esther Jenkins receives Access Denied when attempting to open the IT-only share](images/09-Unauthorized-User-Access-Denied.png)

*This Access Denied message is the intended outcome of a successful security test, not a configuration failure.*

**Expected result:** John can open the share and create a file; Esther cannot access the IT-only share.  
**Observed result:** The authorized read/write test succeeded and the unauthorized access attempt was denied.

---

## 10. Troubleshooting and diagnostics

**Objective:** Use common IT support commands to verify network connectivity, name resolution, and essential Active Directory services without introducing unnecessary configuration changes.

### 10.1 Verify workstation-to-server connectivity

On ABC-WIN11, open Command Prompt and run:

```cmd
ping 192.168.10.10
```

![Workstation connectivity test reporting four replies and zero packet loss](images/10-Network-Connectivity-Test.png)

**Observed result:** Four packets were sent and four received, with 0% packet loss.

### 10.2 Verify DNS name resolution

From the workstation, use:

```cmd
nslookup abcsolutions.local
nslookup ABC-DC01.abcsolutions.local
```

**Observed result:** The domain and domain controller resolve to 192.168.10.10. The successful output, including the LDAP service lookup, is shown in [Section 4](#4-dns-configuration-and-verification).

### 10.3 Verify critical Active Directory services

On ABC-DC01, open Windows PowerShell as Administrator and run:

```powershell
Get-Service NTDS,DNS,Netlogon,KDC,DFSR |
    Format-Table Name,Status,DisplayName -AutoSize
```

![Critical Active Directory and DNS services running on ABC-DC01](images/10-AD-Critical-Services-Verification.png)

**Observed result:** Active Directory Domain Services, DNS, Netlogon, Kerberos Key Distribution Center, and DFS Replication report Running.

### 10.4 Run targeted domain controller health checks

On ABC-DC01, open an elevated command prompt or PowerShell and run:

```cmd
dcdiag /test:Advertising /test:Services /test:SysVolCheck /test:NetLogons /test:MachineAccount /test:Replications
```

![Targeted domain controller diagnostic tests passed](images/10-Domain-Controller-Health-Check.png)

**Observed result:** The selected connectivity, advertising, services, SYSVOL, Netlogons, machine account, and replication diagnostic checks passed. The SYSVOL and Netlogons tests also provide evidence for essential domain controller share functionality.

### 10.5 Run the DNS health check

On ABC-DC01, run:

```cmd
dcdiag /test:DNS /DnsBasic /v
```

![DNS diagnostic report showing successful targeted DNS tests](images/10-DNS-Health-Verification.png)

**Observed result:** The selected DNS authentication and basic tests passed. The report also verifies the relevant DNS records.

**Expected result for Section 10:** The workstation can reach and resolve the domain controller, the critical services are running, and the selected diagnostic checks pass.  
**Observed result:** The documented tests confirm these conditions. They are targeted lab checks, not a claim that every possible domain-controller diagnostic was performed or that multi-server replication was tested.

---

## Final results

| Test or deliverable | Documented outcome |
| --- | --- |
| Virtualized Windows environment | Windows Server 2022 and Windows 11 Enterprise installed |
| Private network | Both VMs connected to ABC-LAB with static IPv4 addresses |
| Active Directory | abcsolutions.local forest and domain configured |
| DNS | Domain, hostname and LDAP service resolution successful |
| Organizational units | Employees, IT, Human Resources, Finance, Sales, Groups and Workstations created |
| Employee accounts | John Smith, Esther Jenkins and Mike Davis created |
| Security groups | IT_Support and HR_Staff with the appropriate verified members |
| Domain join | ABC-WIN11 joined to abcsolutions.local |
| Employee authentication | John authenticated using the domain account |
| Group Policy | Employee_Desktop_Policy applied; Control Panel blocked during testing |
| Shared folder | CompanyShare configured with share and NTFS permissions |
| Authorized access | John opened the share and created IT-Access-Test.txt |
| Unauthorized access | Esther was denied access to the IT-only folder |
| Diagnostics | Connectivity, critical services and targeted AD/DNS health checks verified |

## Skills demonstrated and conclusion

This project demonstrates practical experience with:

- Windows Server and Windows workstation installation and administration
- VirtualBox virtualization and private IPv4 networking
- Active Directory Domain Services, domain controller promotion, and DNS
- Organizational units, employee account creation, and role-based security groups
- Windows domain joining and domain authentication
- Group Policy configuration and verification
- SMB file sharing, NTFS permissions, and least-privilege access
- PowerShell, Command Prompt, and targeted system diagnostics
- Technical documentation and screenshot-based verification

By building the ABC Business Solutions lab, I demonstrated how IT staff can centrally manage employees, enforce consistent restrictions, and protect shared business resources. Testing both permitted and denied actions showed that the configured access controls work as intended.

The project simulates a small business using one domain controller and one workstation. It is a learning environment, not a production design: a production deployment would require an appropriate DNS namespace, licensed systems, additional security controls, backups, and resilience planning.

The skills developed in this project are directly applicable to entry-level help desk, IT support, and junior systems administration roles.

---

*All screenshots in this walkthrough are from the ABC Business Solutions virtual lab.*
