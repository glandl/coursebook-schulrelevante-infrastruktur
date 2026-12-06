# School-related IT Infrastructure (course)

Language used in the coursebook and its planning for a teacher-training course on running school IT. Sessions 3-4 build a shared school network out of server roles on the lecturer's Proxmox server.

## Server-roles block

**Server role**:
One service a school network needs (e.g. DHCP, DNS, directory, file shares), seen independently of the product that provides it.
_Avoid_: feature, service (when meaning the role), server (when meaning the role)

**Lab VLAN**:
The single network on the lecturer's Proxmox server that all lab VMs and containers share, with internet access and separated from the lecturer's production network.
_Avoid_: lab network, school network (when meaning the Proxmox setup)

**Windows world**:
The set of Windows Server 2025 VMs in the lab VLAN that provide every server role the Windows way.
_Avoid_: Windows lab, Windows side

**Linux world**:
The set of Debian 13 LXC containers in the same lab VLAN that provide every server role with open-source Linux tools.
_Avoid_: Linux lab, Linux side, open-source world

**Role team**:
A pair of students (one trio) that owns one server role and builds it in both the Windows world and the Linux world.
_Avoid_: group, pair (when meaning the team's responsibility)

**Role presentation**:
The short talk at the end of the block where a role team shows its server role in both worlds and compares them for the others.
_Avoid_: demo (reserved for what the lecturer shows), showcase

**Test client**:
A client machine (one Windows, one Linux) in the lab VLAN, provided by the lecturer, that proves a server role works from the user's point of view.
_Avoid_: client VM, workstation

**Lab router**:
The lecturer-owned gateway of the lab VLAN that gives internet access and forwards DNS; no role team configures it.
_Avoid_: gateway (when meaning this machine), firewall

## BMB services block

**BMB service**:
A central IT service the Austrian Ministry of Education (BMB) runs or funds for all schools, which the school IT team connects to instead of building it.
_Avoid_: ministry project, federal tool

**Bildungsportal**:
The BMB's mandatory identity hub and single entry point for schools; every other BMB service and partner app logs users in through it.
_Avoid_: BiP (in running text), portal (when unqualified)

**Datenverbund Schulen**:
The government register layer behind the Bildungsportal that holds who is a pupil or teacher at which school, fed from the school administration software.
_Avoid_: Sokrates (when meaning the register), database

**ID Push**:
An optional Bildungsportal feature a school may switch on that writes the central identities into its own local directory, so users log in at school with their Bildungsportal credentials. Schools without it maintain their accounts themselves.
_Avoid_: IDPUSH, identity sync (when meaning this product)

**Digitale Prüfungsumgebung (DPU)**:
The BMB programme for running exams on locked-down student devices; Next-Exam is the software that provides it.
_Avoid_: Next-Exam (when meaning the programme), exam mode

**Technischer Kinderschutz**:
The technical measures (web filter, blocked app installation) enforced through MDM on devices from the device initiative. Guardians can opt their child out: automatically in the Bildungsportal if the school set up the automatic path, otherwise by a mail to the school, after which the school's IT manager removes the child from the Kinderschutz group by hand.
_Avoid_: Jugendschutzfilter, child safety (when meaning pedagogical or legal child protection)

## Rights and documentation block

**Berechtigungskonzept**:
The plan of which group gets which access to which resource (folder, file share, printer); the permission matrix documents it.
_Avoid_: rights management, Rechteverwaltung

**Berechtigung**:
A single access entry on one resource: an NTFS entry, a share permission or a printer permission.
_Avoid_: right, ACL (when meaning one entry)

**Schul-IT-Dokumentation**:
A school's IT documentation following the BMB "Vorgaben zur IT-Dokumentation" (general, network, domain services, hardware), which the Bildungsdirektion can demand.
_Avoid_: IT-Doku, network documentation (when meaning the whole)

**Referat für IT-Systembetreuung**:
The department of a Bildungsdirektion that sets configuration standards for school IT, approves larger IT purchases and must be told of security incidents.
_Avoid_: Bildungsdirektion (when meaning this department), IT support

**Demo**:
Something the lecturer shows and students watch, because it cannot be run in the lab (ID Push, Intune, cloud tenants).
_Avoid_: lab (when students only watch)

**Kontobereitstellung**:
How an account comes into a directory or cloud tenant (script from the school administration export, ID Push, directory sync to the cloud, CSV upload).
_Avoid_: provisioning (in German text), sync (when meaning sign-in)

**Anmeldung über das Bildungsportal**:
How a person signs in to a partner service through the Bildungsportal; it does not create the account in that service.
_Avoid_: SSO account, Bildungsportal account (when meaning the account in the tenant)
