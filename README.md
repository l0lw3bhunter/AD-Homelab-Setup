# AD-Homelab-Setup
Post on how to setup a self-hosted Active Directory set to practice attack vectors in a safe environment.

Below is a cleaned-up and expanded draft. I kept your voice, fixed the typos, and filled in the gaps. I also added consistent image placeholders — keep your filenames or change them later.

---

**How to create an Active Directory homelab (locally hosted)**

Today I’m building a locally hosted Active Directory environment to test attacks that need user interaction or specific misconfigurations without paying for cloud. Full control over VM configs, snapshots, and network. Easy to break and reset.

### Prerequisites

- VMware Workstation Pro or VMware Player
    
- Minimum 16 GB RAM (works, but tight). 4 GB for DC, 2–4 GB for each Win10 VM.
    
- ~120 GB free storage (100 GB is possible, but you’ll feel it fast)
    
- Windows Server 2022 (or 2019) evaluation ISO
    
- Windows 10 Enterprise evaluation ISO
    
- (Optional) Kali VM on the same virtual network
    

> Tip: Take a snapshot at the end of each major step. Saves hours later.

---

## Grab the ISOs

1. **Windows 10 Enterprise ISO**  
    Go here and fill out the form:  
    [https://info.microsoft.com/ww-landing-windows-10-enterprise.html](https://info.microsoft.com/ww-landing-windows-10-enterprise.html)  

<a href="https://postimg.cc/JyXZnN9h" target="_blank"><img src="https://i.postimg.cc/yNQPLnj0/Image1.png" alt="Image1"/></a>

Pick language → **64-bit**.  
<a href="https://postimg.cc/182DsC7T" target="_blank"><img src="https://i.postimg.cc/R0Vd127M/image2.png" alt="image2"/></a>

2. **Windows Server 2022 (or 2019) ISO**  
    [https://info.microsoft.com/ww-landing-windows-server-2022.html](https://info.microsoft.com/ww-landing-windows-server-2022.html)  
    Fill out the form → Download.  

<a href="https://postimg.cc/k6d8tVmv" target="_blank"><img src="https://i.postimg.cc/C1R4XDrX/image3.png" alt="image3"/></a>

Pick language and **64-bit**.  
<a href="https://postimg.cc/hXf9FWsT" target="_blank"><img src="https://i.postimg.cc/MpYtQzjP/image4.png" alt="image4"/></a>
Downloads are ~10 GB total.

---

## Create the Domain Controller VM (DC01)

**File → New Virtual Machine → Custom.**  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/Znr6zL87/image16.png" alt="image16"/></a>

Leave default hardware compatibility.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/66RrZBkr/image17.png" alt="image17"/></a>

**I will install the operating system later.**  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/zXrnS9N9/image18.png" alt="image18"/></a>

Guest OS: **Microsoft Windows**.  
Version: **Windows Server 2022** (or 2019 if that’s the ISO you grabbed).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/bN9163Nd/image19.png" alt="image19"/></a>

Firmware: **UEFI**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/SxQCHCJd/image20.png" alt="image20"/></a>

Processors: **1 vCPU**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/13WwSXFQ/image21.png" alt="image21"/></a>

Memory: **4096 MB** (4 GB).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/cJ23KzTk/image22.png" alt="image22"/></a>

Network: **NAT** (works with internet and keeps it simple).

> If you want complete isolation, use **Host-only** and add a second NIC later for internet.  
> <a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/ZqC35mPy/image23.png" alt="image23"/></a>

I/O controller: default.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/7hyT9TFg/image24.png" alt="image24"/></a>

Disk type: recommended (NVMe is fine if offered).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/d1CyG9xs/image25.png" alt="image25"/></a>

**Create a new virtual disk.**  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/qqX65vrW/image26.png" alt="image26"/></a>

Size: **60 GB** for the DC is comfortable. **Split into multiple files**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/HWQMxBM3/image27.png" alt="image27"/></a>

Name the disk file and choose storage location.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/5NbCFLqJ/image28.png" alt="image28"/></a>

**Before power-on:** Edit VM → **CD/DVD (SATA)** → **Use ISO image file** → select the **Windows Server ISO**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/VLnKzqsc/image-15.png" alt="image-15"/></a>

> Note: Don’t add a Floppy device.

---

## Install Windows Server on DC01

Boot the VM, **Press any key** to boot from ISO.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/g20LgpTB/image29.png" alt="image29"/></a>

Language, time, keyboard → Next.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/8znJ338k/image30.png" alt="image30"/></a>

Install.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/9fRRjpVd/image31.png" alt="image31"/></a>

Edition: **Windows Server 2022 Standard Evaluation (Desktop Experience)**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/43DK49Nr/image32.png" alt="image32"/></a>

Accept license → Next.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/cHfvvLv6/image33.png" alt="image33"/></a>

**Custom: Install Windows only**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/kG9BKPSs/image34.png" alt="image34"/></a>

Select the drive → Next.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/prZyBcYH/image35.png" alt="image35"/></a>

Install runs.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/66L7wTsm/image36.png" alt="image36"/></a>

Set Administrator password (ex: **Steve123!**).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/c4xvJZ04/image37.png" alt="image37"/></a>

Log in. Server Manager opens.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/T3S1QDmp/image38.png" alt="image38"/></a>

**Snapshot here** (baseline OS).
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/1344pH8k/image39.png" alt="image39"/></a>

---

## Give DC01 a static IP and correct DNS

Kerberos needs time + DNS right or nothing works.

- For NAT: set the **Default Gateway** to your NAT network gateway (VMnet NAT IP), and **DNS** to the DC’s own IP once DNS is installed (for now you can leave DNS blank or temporary to the VMnet gateway; we’ll fix after promotion).
    
- For Host-only: no gateway needed unless you add a second NIC.
    

Control Panel → Network → Adapter → Properties → IPv4:

- **IP**: 192.168.222.131 (example; use your NAT/Host-only subnet)
    
- **Mask**: 255.255.255.0
    
- **Gateway**: 192.168.222.2 (example VMnet NAT gateway)
    
- **DNS**: leave blank for now, we’ll switch to **192.168.222.131** after DNS is installed
    


> Keep the DC’s clock in sync. If your host is correct, you’re fine. Time skew breaks logons.

---

## Promote DC01 to a Domain Controller (adds AD DS + DNS)

Open **PowerShell as Administrator**:

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName corp.test -DomainNetbiosName CORP -InstallDNS `
  -SafeModeAdministratorPassword (Read-Host -AsSecureString "DSRM") -Force
```

When asked for the DSRM password, use something you’ll actually remember (can match the local admin you set earlier).

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/6Q0Std0Q/image78.png" alt="image78"/></a>

Server will reboot. After reboot, sign in with **CORP\Administrator**.

**Now switch the DC’s primary DNS to itself** (192.168.222.131 in the example) and remove any other DNS.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/T3S1QDmp/image38.png" alt="image38"/></a>

---

## Create two domain users (Skeleton, Spider)

Open **dsa.msc** (Active Directory Users and Computers).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/1307rpbK/image86.png" alt="image86"/></a>

`corp.test` → **Users** → Right click → **New → User**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/CKFPPRgp/image87.png" alt="image87"/></a>

Create **Skeleton** (user logon name: `skeleton`).  

Set password (example: **Password1!**) and check **Password never expires** (lab only).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/fbBH6Mzt/image88.png" alt="image88"/></a>


Repeat for **Spider**.

(Optional but smart) Create OUs: `CORP\Workstations`, `CORP\Users`, and move objects accordingly.  

---

## Create the Windows 10 workstations (MS01, MS02)

**New VM → Custom**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/SKMsPx7V/image40.png" alt="image40"/></a>

Compatibility default → **I will install later**.

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/rm2m22fT/image41.png" alt="image41"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/2y28Wbrj/image42.png" alt="image42"/></a>

Guest OS: **Microsoft Windows** → **Windows 10 and later x64**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/761LxtR2/image43.png" alt="image43"/></a>

Name: **MS01**. Choose location.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/KjZ84rXs/image44.png" alt="image44"/></a>

Firmware: **UEFI**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/8kHC93M8/image45.png" alt="image45"/></a>

CPU: **1**, RAM: **2 GB** is okay; **4 GB** is nicer.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/DywzTgPS/image46.png" alt="image46"/></a>

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/GhgmhyXq/image47.png" alt="image47"/></a>

Network: **NAT** (same virtual network as DC).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/DwWyWwDF/image48.png" alt="image48"/></a>

I/O controller default. Disk: **NVMe** (default).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/rpxVJYMP/image50.png" alt="image50"/></a>

**Create a new virtual disk** (not “network” disk).  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/85G1nBCP/image51.png" alt="image51"/></a>

Disk size: **40–60 GB**, **Split into multiple files**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/xCP0rJkG/image52.png" alt="image52"/></a>

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/QCxjj852/image53.png" alt="image53"/></a>

Customize Hardware → **CD/DVD (SATA)** → **Use ISO image** → **Windows 10 ISO**.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/Zn74RGxC/image54.png" alt="image54"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/X7qnhvnF/image55.png" alt="image55"/></a>

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/gcNYNhbm/image56.png" alt="image56"/></a>


Finish.

**Clone for MS02**  
Right-click MS01 → **Manage → Clone** → **From current state** → **Create a full clone** → name it **MS02**
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/0249qqN4/image57.png" alt="image57"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/nLbZCYBY/image58.png" alt="image58"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/NMQcxsNK/image59.png" alt="image59"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/hGLnxz0F/image60.png" alt="image60"/></a>





---

## Install Windows 10 on MS01/MS02

Boot MS01 → **Press any key** → Windows Setup.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/QtSr42P0/image61.png" alt="image61"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/NFMvWNvY/image62.png" alt="image62"/></a>


Install now → Accept license → **Custom** → select drive → Next.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/3NcQ7g3G/image63.png" alt="image63"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/3rSTgH2w/image64.png" alt="image64"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/Gh41KSjx/image65.png" alt="image65"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/bwbfcDWG/image66.png" alt="image66"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/W4vL2pc5/image67.png" alt="image67"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/d0jMDMqw/image68.png" alt="image68"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/nzFyDdz7/image69.png" alt="image69"/></a>




OOBE screens (region, keyboard, privacy). For domain testing, **don’t use Microsoft account**. Use the **“Domain join instead”** link if it shows, otherwise create a local user and we’ll join later.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/XJsTcwGP/image70.png" alt="image70"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/x8qBscL1/image71.png" alt="image71"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/T1SFBfcq/image72.png" alt="image72"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/dQSbhjKk/image73.png" alt="image73"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/VkXpHy0n/image74.png" alt="image74"/></a>


Repeat the same on **MS02**.

Install VMware Tools on both (VM → Install VMware Tools → Typical). Reboot later if you want. 

**Rename** the computers before join:  
`MS01` and `MS02` (System Properties → Computer Name → Change). Reboot.  

**Snapshot here** (clean Win10, pre-join).

---

## Point the workstations at the DC for DNS

On **MS01** (as local admin), open **PowerShell (Admin)** and set DNS to the DC:

```powershell
Get-DnsClientServerAddress | ft InterfaceAlias,InterfaceIndex,ServerAddresses

# choose the right interface; examples below:
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.222.131
# or, if you prefer by index:
Set-DnsClientServerAddress -InterfaceIndex 3 -ServerAddresses 192.168.222.131
```

Use the **actual IP** of DC01. Repeat on **MS02**.  

> If DNS doesn’t point to the DC, domain join will fail. Always fix DNS first.

---

## Join MS01 and MS02 to the domain

**Settings → Accounts → Access work or school → Connect → Join this device to a local Active Directory domain**.  
Domain: **corp.test** (NetBIOS: **CORP**).  
Use **CORP\Administrator** or another domain user with join rights. Reboot when asked.  
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/9F6spX0c/image75.png" alt="image75"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/wTySLR6W/image76.png" alt="image76"/></a>
<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/Xv3hR29h/image77.png" alt="image77"/></a>
Note: Use the DC Administrator credentials you created when setting up the DC.

<a href="https://postimages.org/" target="_blank"><img src="https://i.postimg.cc/9MkLQ1qc/image90.png" alt="image90"/></a>

Repeat on **MS02**.

**First domain logon test**  
On MS01 login screen: **Other user → CORP\Skeleton** (enter password you set).  
On MS02: **CORP\Spider**.  

If you get “The trust relationship…” errors, check time sync and DNS.

---

## Quick validation

- On DC01, run `Active Directory Users and Computers` and verify both computer objects exist under **Computers** (or your Workstations OU if you moved them).
    
- On MS01/MS02, run:
    

```powershell
whoami
nltest /dsgetdc:corp.test
klist
```

You should see the domain and a Kerberos TGT. 

---

## Optional hardening/loosening (lab flavor)

- Disable **WPS** and change Wi-Fi if you’re using wireless bridging (lab stability).
    
- Turn **Windows Defender real-time** off on a lab box if you’re testing malware behaviors (leave it on if you’re testing detection).
    
- Enable **RDP** on MS01/MS02 and allow domain users.
    
- Create a few **shares** (CIFS), stand up **IIS** or **SQL** service accounts, etc.
    
- Build a basic OU/GPO structure and push some common misconfigs (LLMNR/NetBIOS settings, weak local admin password policy, unconstrained/RC4 for a service user, printer bug conditions). 
---

## Topology I’m using (example)

- **DC01** – Windows Server 2022, `192.168.222.131`, DNS + AD DS, Domain: `corp.test` (NetBIOS: `CORP`)
    
- **MS01** – Windows 10 Enterprise, joined to `CORP`, user: `Skeleton`
    
- **MS02** – Windows 10 Enterprise, joined to `CORP`, user: `Spider`
    
- **Network** – VMware NAT (vmnet8 in many installs). If you isolate with Host-only, add Kali to the same segment.
    

---

## Done

You now have 1 DC + 2 workstations, two low-priv users, clean domain. From here, wire up whatever you want and break it safely. If your Kali VM lives on the same NAT/Host-only network, you’re ready to test enumeration, lateral movement, printer bug, relays, credential abuse, etc. Take snapshots before each experiment and after each “good state”.
