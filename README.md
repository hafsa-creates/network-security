# Network Security Lab Series — Modules 1–5

**Author:** Hafsa Mahek (243696) | Air University — Department of Cyber Security
**Programs:** Network Security Lab Series (Modules 1–5) & Certified Network Defender (CND) coursework

This repository documents a progressive, hands-on network security lab series. Module 1 establishes the offensive baseline — attacking a vulnerable web application to understand common exploitation techniques. Modules 2–5 then build a single evolving virtualized enterprise environment (`crack.local` / `corp.local`), layering administrative, technical, perimeter, and endpoint security controls on top of one another — each validated against live attack simulation.

## Lab Series Progression

| Module | Focus | Key Deliverable |
|---|---|---|
| **Module 1** | Web Application Penetration Testing | SQL injection, XSS, and brute-force attacks against a vulnerable web app via Kali Linux |
| **Module 2** | Administrative Network Security | Active Directory domain, Group Policy baseline, asset discovery, PAM, activity monitoring |
| **Module 3** | Technical Network Security Controls (CND) | Firewall segmentation, protocol hardening, PKI, VPN, IDS, enhanced logging |
| **Module 4** | Perimeter Network Security | pfSense edge firewall/gateway, firewall rules, Suricata rule updates, full attack validation |
| **Module 5** | Endpoint Security: Windows Systems | RBAC file sharing, Microsoft Security Compliance Toolkit, patch management, Wazuh SIEM + auto-response |

---

## Module 1 — Web Application Penetration Testing

**Course:** Network Security (CYS-B) | **Environment:** Oracle VM VirtualBox — Kali Linux (attacker), pfSense (router), Windows Server 2019 (vulnerable web app)

A controlled penetration test simulating a real-world attack against a vulnerable web application, establishing the offensive foundation for the defensive controls built in later modules:

1. **Network setup** — pfSense bridges the attacker network (Kali) and victim network (Windows Server web app) across two host-only interfaces
2. **Reconnaissance** — `nmap -sS -sV -p-` against the target revealed IIS HTTP (80), MS RPC, NetBIOS, and related Windows services
3. **SQL Injection** — authentication bypass on the login form using `admin' AND 1=1 --`, returning a "Login Successful" response
4. **Cross-Site Scripting (XSS)** — unsanitized comment field allowed a stored XSS payload to execute in the browser, confirmed via a JavaScript alert popup
5. **Traffic interception** — Burp Suite used to intercept and inspect HTTP requests/parameters (username, comment fields) for tampering
6. **Brute-force attack** — THC Hydra against the login form using custom username/password wordlists; recovered valid credentials (`admin:admin123`, `admin:john123`, `admin:hafsah`)

**Conclusion:** the exercise confirmed that improper input validation enables both SQL injection and XSS, and that weak passwords are trivially broken by automated brute-force tools — reinforcing the need for input sanitization, strong password policies, and intrusion detection systems (the exact controls implemented in Modules 2–5).

## Module 2 — Administrative Network Security Implementation

**Domain:** `crack.local` | **Hypervisor:** VirtualBox | **Server:** Windows Server 2019 | **Client:** Windows 10 | **Subnet:** 192.168.100.0/24

A three-machine domain (DC01, ADM01, CLI01) was built and secured across five phases:

1. **Active Directory Domain Services** — domain controller promotion, Organisational Unit (OU) structure, role-based user accounts
2. **Group Policy Security Baseline** — password policy, account lockout policy, audit policy, verified via Event Viewer (EventCodes 4624/4625)
3. **Lansweeper Asset Discovery** — network scanning and full device inventory integrated with AD
4. **ManageEngine PAM360** — privileged access management with an encrypted credential vault
5. **SpyAgent Activity Monitoring** — keystroke logging, application usage, and web browsing capture for insider-threat visibility

**Outcome:** a layered administrative security framework combining identity management, policy enforcement, asset visibility, credential protection, and behavioural monitoring.

## Module 3 — Network Security Controls: Implementation & Validation (CND)

Builds directly on the Module 2 AD environment, adding VPN01 (Windows Server 2019), IDS01 (Kali Linux), and ATTACK01 (Kali Linux). Domain: `corp.local`.

- **AD hardening** — service accounts (`svc.backup`), new security groups
- **Network segmentation** — Windows Firewall rules blocking ICMP/RDP from CL01, allowing only required AD services, with logging enabled
- **Insecure protocol removal** — SMBv1, LLMNR, NetBIOS, and mDNS disabled
- **TLS hardening** — TLS 1.0/1.1 disabled, TLS 1.2 enforced, RC4 cipher disabled
- **PKI** — Enterprise Certificate Authority (CORP-Root-CA) deployed with GPO auto-enrollment
- **VPN** — SoftEther VPN server on VPN01 with L2TP/IPSec and SecureNAT
- **IDS** — Suricata on IDS01 with custom detection rules
- **Enhanced logging** — Sysmon on DC01/ADMIN01, Windows Admin Center for secure HTTPS management

**Attack validation (from ATTACK01):** network recon, SMBv1/EternalBlue check, Hydra brute force, Responder LLMNR poisoning, VPN access test, TLS version check — all controls confirmed effective.

**Key finding:** security controls must be applied uniformly across every machine — Responder captured hashes only while NetBIOS/mDNS remained active on one unpatched client (CL01), and the attack failed completely once that endpoint was hardened too.

## Module 4 — Perimeter Network Security

Extends Modules 2–3 by adding **pfSense** as the network edge firewall/gateway, replacing the default gateway on all existing VMs (DC01, ADMIN01, CL01, VPN01, IDS01, ATTACK01).

- Firewall rules: block ICMP/RDP from CL01, allow AD services from the internal network, logging enabled on all rules
- Suricata rule updates on IDS01 for SQL injection, XSS, brute force, and LLMNR/NBT-NS poisoning detection
- Verified AD, GPOs (SMBv1, account lockout, TLS 1.0, LLMNR), and VPN01 all continued functioning correctly after the gateway change
- **Full 8-attack simulation** from ATTACK01: recon, SMBv1/EternalBlue check, brute force, LLMNR poisoning, SQL injection, XSS, VPN access, TLS verification
- Monitoring verified via Sysmon, Windows Admin Center, pfSense logs, and IDS logs during live attacks

**Outcome:** traffic policy enforcement moved to the network perimeter, completing defense-in-depth across administrative, technical, and perimeter layers.

## Module 5 — Endpoint Security: Windows Systems

Full endpoint security lifecycle across 11 phases, adding SRV01 and CL02 to the `corp.local` domain:

- **Phase 1–2:** VM provisioning, static IPs, domain join, AD RBAC (OU structure, FinanceData security group)
- **Phase 3:** Secure file sharing — share + NTFS permissions, Access-Based Enumeration, RBAC access testing (john granted access, martin correctly denied)
- **Phase 4:** Microsoft Security Compliance Toolkit (MSCT) — Policy Analyzer identified 5 critical misconfigurations, remediated via an LGPO baseline script
- **Phase 5:** BatchPatch — centralized remote patch scanning, installation, and scheduled automated weekly patching
- **Phase 6:** Advanced hardening — NTLM disabled (NTLMv2 enforced), SMB-specific Windows Firewall rules, advanced audit policies
- **Phase 7:** Wazuh SIEM deployment — agents on Windows and Linux hosts, Sysmon integration
- **Phase 9:** MITRE ATT&CK mapping — 10 custom detection rules mapped to specific techniques
- **Phase 10:** Attack simulation from Kali — network recon (T1046), SMB enumeration (T1021.002, via CrackMapExec), brute force (T1110) — all correctly alerted in Wazuh
- **Phase 11:** Active Response — `ossec.conf` configured with `firewall-drop` command to auto-block attacker IPs on severe alerts

**Outcome:** a fully monitored Windows enterprise environment combining access control, security baselines, patch management, network hardening, and real-time detection with automated response.

---

## Common Tools & Technologies Across the Series

| Category | Tools |
|---|---|
| Virtualization | VirtualBox, VMware Workstation |
| Identity & Policy | Active Directory Domain Services, Group Policy (GPO), LGPO |
| Perimeter/Firewall | pfSense, Windows Firewall |
| IDS/SIEM | Suricata, Wazuh, Sysmon |
| Asset & Patch Management | Lansweeper, BatchPatch, Microsoft Security Compliance Toolkit (MSCT) |
| Privileged Access | ManageEngine PAM360 |
| Monitoring | SpyAgent, Windows Admin Center |
| PKI / VPN | Windows AD Certificate Services, SoftEther VPN (L2TP/IPSec) |
| Offensive Tools | Nmap, THC Hydra, Burp Suite, Responder, CrackMapExec, Kali Linux |

## Overall Takeaway

The series opens with Module 1's offensive baseline — showing how easily SQL injection, XSS, and weak passwords are exploited against an undefended web app — then builds a complete defense-in-depth model across Modules 2–5: administrative controls (AD, GPO, PAM) → technical controls (firewall segmentation, protocol/TLS hardening, PKI, VPN, IDS) → perimeter enforcement (pfSense) → endpoint hardening and real-time detection (Wazuh, Sysmon, Active Response). Every layer is validated against live, repeatable attack simulations, closing the loop back to the exact vulnerability classes demonstrated in Module 1.

## Source Documents

| File | Module |
|---|---|
| `hadsa_docx.pdf` | Module 1 — Web Application Penetration Testing |
| `LabReport_NS_Module2.docx` | Module 2 — Administrative Network Security |
| `Module3_Lab_Report_Hafsa_FINAL.docx` | Module 3 — Network Security Controls (CND) |
| `Module4_Report_Final.docx` | Module 4 — Perimeter Network Security |
| `Module5_Final_Report.docx` | Module 5 — Endpoint Security: Windows Systems |
