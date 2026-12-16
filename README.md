# Hybrid Microsoft Entra ID & Intune Endpoint Management Lab

📄 **[View Full Step-by-Step Lab Documentation & Screenshots (PDF)](./Lab-Documentation.pdf)**

**Raja Sonkar**

An end-to-end enterprise identity, endpoint management, security, and data-protection homelab built in VMware Workstation. Starting from an on-premises Windows Server Active Directory domain (`homelab.local`), this project extends identity and device governance into Microsoft Entra ID and Microsoft Intune—covering Hybrid Join, Password Writeback, GPO MDM auto-enrollment, compliance enforcement, BitLocker encryption, Win32/Store app deployment, Windows LAPS, Zero Trust Conditional Access, Android Enterprise Work Profile, and Windows BYOD App Protection (MAM).

---

## Lab Architecture & Environment

| Component | Name / Details | Role |
| :--- | :--- | :--- |
| **Hypervisor** | VMware Workstation | Virtualized multi-VM enterprise lab network |
| **Domain Controller** | `WIN-DC01` (`homelab.local`) | On-premises AD DS, DNS, GPO, Microsoft Entra Connect Sync |
| **Managed Windows Client** | `WIN11-WS01` (Windows 11, Build `10.0.26200.9974`) | Hybrid Entra-joined, Intune-managed corporate endpoint (UEFI + vTPM 2.0) |
| **Unmanaged BYOD Client** | Unmanaged Windows PC / Edge Profile | Non-domain, non-MDM endpoint for Windows App Protection (MAM) |
| **Mobile Test Device** | Personal Android Device | Android Enterprise Personally-Owned Work Profile |
| **Test User & Group** | `rohan.verma@rajasonkar0304gmail.onmicrosoft.com` (`GRP-Intune-Users`) | AD-synced hybrid user with Microsoft 365 / Intune licensing |

---

## Implementation Walkthrough

### 01 — On-Premises Active Directory & Domain Join
* Built `WIN-DC01` as the Active Directory Domain Controller for `homelab.local`.
* Created Organizational Units (OUs), provisioned `rohan.verma`, and joined `WIN11-WS01` to the local domain.

### 02 — Hybrid Identity Sync & Password Writeback
* Synchronized on-premises Active Directory identities to Microsoft Entra ID via **Microsoft Entra Connect Sync** with Password Hash Synchronization.
* Verified **Password Writeback** under **Entra ID → Password reset → On-premises integration** (`Microsoft Entra Connect Sync agent: Set up complete`).
* Validated bidirectional password management by resetting `rohan.verma`'s password in the Entra admin center and signing into domain-joined `WIN11-WS01` immediately.

### 03 — Hybrid Microsoft Entra Join & PRT Verification
* Assigned Microsoft 365 / Intune licensing to `rohan.verma`.
* Verified Hybrid Join and cloud Single Sign-On token issuance on `WIN11-WS01` via `dsregcmd /status` (`AzureAdJoined : YES`, `DomainJoined : YES`, `AzureAdPrt : YES`).

### 04 — Intune MDM Auto-Enrollment via GPO
* Configured **MDM user scope = All** under Intune Automatic Enrollment.
* Deployed the **Intune MDM Auto-Enrollment** GPO (`User Credential` / `UseAADCredentialType = 0x1`) from `WIN-DC01`.
* Verified `WIN11-WS01` enrolled cleanly in Microsoft Entra ID and Microsoft Intune (`Join type: Microsoft Entra hybrid joined`, `MDM: Microsoft Intune`).

### 05 — Device Compliance & Controlled Noncompliance Testing
* Deployed `WIN11-Baseline-Compliance-Policy` enforcing minimum Windows 11 OS build (`10.0.26100`), Windows Firewall, and Microsoft Defender Antivirus.
* **Controlled Failure Test:** Deliberately disabled the **Private** and **Public** Windows Firewall profiles on `WIN11-WS01` (keeping **Domain** active), forced an Intune sync, and verified the device flipped to **Not compliant**.
* Restored the firewall profiles, re-synced, and confirmed automated recovery back to **Compliant**.

### 06 — Automated Application Deployment (Win32 & Microsoft Store)
* **Win32 App:** Packaged **Notepad++** into an `.intunewin` file using the **Microsoft Win32 Content Prep Tool** and deployed it as a **Required** assignment.
* **Microsoft Store App (New):** Deployed **Brave Browser** via the `WinGet`-backed Store integration.
* Verified silent background installation via the Intune Management Extension (IME) and confirmed **Installed** status in Intune.

### 07 — Windows LAPS & Entra ID Password Escrow
* Enabled **Microsoft Entra LAPS** at the tenant level and deployed `WIN11-Windows-LAPS-Policy` via Intune **Endpoint security → Account protection** (14-character complex password, 30-day rotation, Entra ID escrow).
* Verified automated password escrow and tested on-demand remote password rotation from the Intune admin center.

### 08 — BitLocker Device Encryption & Recovery Key Escrow
* Enabled **UEFI Secure Boot** and attached a **virtual TPM (vTPM 2.0)** to `WIN11-WS01` in VMware Workstation.
* Deployed `WIN11-BitLocker-Encryption-Policy` via Intune **Endpoint security → Disk encryption**.
* Verified `Protection On` locally via Control Panel and `manage-bde -status C:`, and confirmed 48-digit recovery key escrow in Microsoft Intune / Entra ID.

### 09 — Zero Trust Enforcement via Conditional Access
* Created and enforced `CA-Require-Compliant-Device-M365` targeting `rohan.verma` for Office 365 with the grant control **Require device to be marked as compliant**.
* **Positive Test:** Verified `Result: Success` in Entra **Sign-in logs** when accessing `OfficeHome` from compliant `WIN11-WS01` via Microsoft Edge.
* **Negative Tests:** Verified access block (`You can't get there from here`) when signing in from Brave without the Microsoft Single Sign On browser extension, and verified **Result: Failure** during the controlled firewall noncompliance test.

### 10 — Android Enterprise Work Profile (BYOD Enrollment)
* Linked Microsoft Intune to **Managed Google Play** (`Status: Set up`).
* Enrolled a personally owned Android device under `rohan.verma` using an isolated **Android Enterprise Work Profile** and verified device registration in Intune.

### 11 — Windows App Protection (BYOD MAM)
* Created security group `GRP-Intune-Users` containing `rohan.verma` and deployed `APP-Windows-BYOD-Enterprise-Data-Protection` targeting **Microsoft Edge**.
* Signed into Edge on an unmanaged Windows endpoint (*sign in to this app only*, keeping the device outside AD and Intune MDM).
* Verified corporate file downloads were blocked and copying corporate data from the protected Edge session into unmanaged apps (Notepad/Brave) was blocked, with active user check-in reported in Intune.

---

## Key Troubleshooting & Root-Cause Resolutions

* **Intune Auto-Enrollment Failure (`Event ID 76` / `0x8018002a`):**
  * *Root Cause:* A stale Windows Autopilot hardware hash (`Profile status: Not assigned`) and disabled Entra device object from an earlier lab conflicted with GPO-driven Hybrid MDM enrollment.
  * *Resolution:* Removed the stale Autopilot record and disabled Entra object, cleared local Entra/MDM state (`dsregcmd /leave`, `Registry.pol`, orphaned `Enrollments` keys), re-joined, and confirmed clean enrollment.
* **Elevated Prompt Showing `AzureAdPrt : NO`:**
  * *Root Cause:* Running `dsregcmd /status` in an elevated prompt switched execution context to the unsynced `HOMELAB\Administrator` account.
  * *Resolution:* Verified `AzureAdPrt : YES` in a standard user session as `rohan.verma`.
* **BitLocker Stuck on `Fully Decrypted` in VMware:**
  * *Root Cause:* A mounted bootable ISO in VMware's virtual CD/DVD drive caused BitLocker's pre-encryption check to abort silently.
  * *Resolution:* Disconnected the virtual ISO, verified UEFI Secure Boot, vTPM 2.0, and WinRE, and completed full `C:` encryption with Entra ID key escrow.
* **Brave Blocked by Conditional Access on a Compliant PC:**
  * *Root Cause:* Chromium browsers without the **Microsoft Single Sign On** extension cannot pass the Windows PRT and device compliance claim to Entra ID.
  * *Resolution:* Documented as expected Zero Trust behavior; verified native PRT pass-through in Microsoft Edge.
* **Android Work Profile Creation Blocked:**
  * *Root Cause:* Local device restrictions / OEM profile conflict prevented Work Profile provisioning.
  * *Resolution:* Cleared device profile conflicts and Company Portal cache, verified Intune Android platform restrictions, and completed enrollment.

---

## Core Skills Demonstrated
* Windows Server Active Directory, GPO, & Hybrid Identity (Entra Connect Sync & Password Writeback)
* Hybrid Microsoft Entra Join, Primary Refresh Token (PRT) Diagnostics, & Zero Trust Conditional Access
* Microsoft Intune MDM Auto-Enrollment, Compliance Policies, BitLocker Encryption, & Windows LAPS
* Win32 (`.intunewin`) & Microsoft Store (`WinGet`) Application Packaging & Deployment
* BYOD Data Protection (Android Enterprise Work Profile & Windows MAM for Microsoft Edge)
