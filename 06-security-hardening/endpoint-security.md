# Endpoint Security — Defender & Workstation Assessment

Introduce endpoint security concepts and assess Windows Defender's actual health on `CLIENT01` — not just whether it's enabled, but whether its threat intelligence is current.

## Lab details

- **Lab:** `enterprise-infrastructure-lab`
- **Target:** `CLIENT01`
- **Date:** 2026-11-26

## Roadmap position

| Area | Status |
|---|---|
| Networking foundations | Studied and revised |
| Windows Server fundamentals | Completed initial setup |
| AD DS, domain, DNS | Configured |
| Users, groups, OUs | Configured |
| Domain-joined client | Completed |
| Shared folders, SMB & NTFS permissions | Practiced |
| Group Policy (GPO) | Practiced |
| Domain password policy | Configured and understood |
| Fine-Grained Password Policies (FGPP) | Practiced |
| Firewall, network profiles & DNS diagnostics | Initial assessment |
| **Endpoint security** | **This chapter** |
| Security auditing & Event Viewer | Upcoming |
| Privileged access & AD security | Upcoming |
| Troubleshooting scenarios | Upcoming |

## 1. What is an endpoint?

A device that connects to and is managed within a network — desktops, laptops, servers, workstations, mobile devices.

| Machine | Role | Endpoint? |
|---|---|---|
| DC01 | Domain Controller | Yes — high-value (holds identity infrastructure) |
| CLIENT01 | Windows workstation | Yes |
| Physical laptop | VMware host | Yes |

## 2. What is endpoint security?

Protecting individual devices against threats, unauthorized access, malicious software, unsafe configurations, and suspicious activity. Purpose: detect suspicious activity → prevent malicious software from running → block/isolate threats → record what happened → give an admin enough information to investigate.

## 3. Core components

| Component | Purpose |
|---|---|
| Antivirus (AV) | Detects, blocks, removes known/suspicious malicious software |
| Real-time protection | Monitors files/activity as they're accessed or executed |
| EDR (Endpoint Detection and Response) | Monitors endpoint activity for suspicious behavior; supports investigation and incident response |
| Security updates | Fix exploitable vulnerabilities in OS/software |

**Distinction:** AV and EDR are not the same thing — AV mainly blocks known malicious software, EDR provides broader monitoring/investigation/response. Modern endpoint protection products often combine both.

## Practical 1 — Assess Windows Defender on CLIENT01

Chosen deliberately as the target (not the DC) to avoid changing anything on the Domain Controller for this first pass.

### Objective

Determine: is antivirus installed and enabled? Is real-time protection on? Is it actually functioning? When were threat-intelligence (signature) updates last applied?

### Steps

1. **Windows Security GUI** (CLIENT01): Start → search "Windows Security" → **Virus & threat protection**. Inspect only — no changes.
2. **PowerShell:**

```powershell
Get-MpComputerStatus
```

**Command breakdown:** `Get` = retrieve info, `Mp` = Microsoft Defender (Malware Protection), `ComputerStatus` = this computer's protection status. Translation: "give me this computer's current Defender security status."

### Key properties to read

| Property | What it tells you |
|---|---|
| `AMServiceEnabled` | Is the antimalware service enabled? |
| `AntivirusEnabled` | Is antivirus protection enabled? |
| `RealTimeProtectionEnabled` | Is real-time protection enabled? |
| `AntivirusSignatureVersion` | Which signature (threat intelligence) version is installed? |
| `AntivirusSignatureLastUpdated` | When were signatures last updated? |
| `QuickScanAge` | Days since last quick scan |
| `FullScanAge` | Days since last full scan |

## Results — 2026-11-26

### Protection status: enabled

| Property | Result | Interpretation |
|---|---|---|
| `AMServiceEnabled` | True | Defender service enabled |
| `AntivirusEnabled` | True | Antivirus enabled |
| `AntispywareEnabled` | True | Antispyware enabled |
| `RealTimeProtectionEnabled` | True | Real-time protection enabled |
| `BehaviorMonitorEnabled` | True | Behavior monitoring enabled |
| `OnAccessProtectionEnabled` | True | File-access protection enabled |
| `IoavProtectionEnabled` | True | Download/attachment inspection enabled |
| `NISEnabled` | True | Network inspection enabled |
| `ComputerState` | 0 | No unhealthy state flags reported |

### Finding — signature intelligence is severely outdated

```
AntivirusSignatureAge         : 2620
AntivirusSignatureLastUpdated : 9/23/2019 10:12:58 PM
AntivirusSignatureVersion     : 1.303.25.0
```

**What a signature is:** Defender's threat-intelligence database, used to recognize known malicious software. Protection can be fully "enabled" and still be ineffective against newer threats if this intelligence is years out of date.

**Last update: September 23, 2019** — roughly 2,620 days old at assessment time. Likely explained by the isolated lab network having no access to Windows Update sources, combined with this being an older, unsupported Windows 10 install not suited for real-world protection.

**Key lesson: protection enabled ≠ protection up to date.** Always check both.

### Scan history

```
FullScanAge       : 4294967295
FullScanEndTime   : (empty)
FullScanStartTime : (empty)

QuickScanAge       : 6
QuickScanEndTime   : 11/19/2026 10:20:11 PM
QuickScanStartTime : 11/19/2026 10:03:06 PM
```

- `4294967295` = the max value of a 32-bit unsigned integer — a sentinel meaning **no recorded full scan / value unavailable**, not a literal day count. Confirmed by the empty start/end timestamps alongside it.
- Quick scan: last recorded ~6 days before this assessment.
- **Quick scan** = checks common threat locations. **Full scan** = broader scan of files/locations. A full scan isn't something to run constantly just to populate this field.

### Other findings

| Property | Value | Meaning |
|---|---|---|
| `IsVirtualMachine` | True | Defender correctly recognizes this as a VM |
| `IsTamperProtected` | False | Tamper Protection not reported as enabled |
| `LastQuickScanSource` | 2 | Numeric scan-source code — not interpreted further without confirming the version-specific mapping |

## Security lesson

An antivirus showing "enabled" in every status field is not the same as an antivirus that's actually effective — signature/threat-intelligence freshness matters just as much as the enabled/disabled flags, and has to be checked separately.

## Verification log

| Date | Check | Result |
|---|---|---|
| 2026-11-26 | `Get-MpComputerStatus` run on CLIENT01 | Success — all protection flags True, `ComputerState = 0` |
| 2026-11-26 | Signature freshness reviewed | Outdated — last updated 2019-09-23 (~2620 days) |
| 2026-11-26 | Scan history reviewed | Quick scan ~6 days old; no recorded full scan (`FullScanAge` sentinel value) |

## Practical 2 — Comprehensive endpoint security assessment

A broader, structured assessment covering UAC, Defender, patching, local privileges, firewall, disk encryption, security services, and event logging — treated as a real IT/security assessment (finding → evidence → risk → action), not just a command dump.

### Lab details

### Lab details

- **Lab:** `enterprise-infrastructure-lab`
- **Target:** `CLIENT01`
- **Date:** 2026-12-03
- **Rules followed:** investigate only — no policy/config changes, no disabled protections, findings documented rather than fixed in place

### Part 1 — UAC configuration

**Steps:** `Win + R` → `UserAccountControlSettings` → observe slider level.

| Question | Answer |
|---|---|
| Current UAC level | Always notify |
| UAC enabled? | Yes |
| What UAC protects against | Programs making changes to the system without explicit user/admin consent |
| Why elevation is restricted | Changes at this level can affect the whole system, so only an admin/IT should authorize them |
| Risk of auto-approving prompts | A malicious program disguised behind a prompt could gain elevated access if approved without checking |

### Part 2 — Windows Defender assessment

**Steps:**
```powershell
Get-MpComputerStatus |
Select-Object AntivirusEnabled, RealTimeProtectionEnabled, BehaviorMonitorEnabled,
              IoavProtectionEnabled, AntispywareEnabled, AntivirusSignatureLastUpdated,
              AntivirusSignatureAge, AMServiceEnabled, IsTamperProtected
```

| Question | Answer |
|---|---|
| Enabled protections | `IoavProtectionEnabled`, `AntispywareEnabled`, `AMServiceEnabled`, `BehaviorMonitorEnabled`, `NISEnabled`, `OnAccessProtectionEnabled` — all `True` |
| Disabled protections | `IsTamperProtected` — `False` |
| Signature freshness | Outdated — consistent with the Practical 1 finding (`AntivirusSignatureLastUpdated: 9/23/2019`, `AntivirusSignatureAge: 2620`) |
| Does enabled AV = fully secure? | No |
| AV enabled vs. up-to-date intelligence | Antivirus being "enabled" only means the engine is running; the signature database is what it checks files against. Outdated intelligence means it can still miss anything discovered since the last update — being enabled lowers risk, it doesn't remove it |

**Finding:** Defender's security intelligence is outdated (reconfirms Practical 1).
**Evidence:** Signature update timestamp has not changed since the original assessment.
**Risk:** Detection of newer threats may be reduced.
**Recommended action:** Investigate why signature updates aren't being received and restore the normal update process.

### Part 3 — Update management assessment

**Steps:**
```powershell
Get-HotFix
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 10
```

**Result:**

```
CLIENT01   Security Update   KB5014032   12/4/2023 12:00:00 AM
CLIENT01   Update            KB5032907   12/4/2023 12:00:00 AM
CLIENT01   Security Update   KB5033372   12/4/2023 12:00:00 AM
CLIENT01   Update            KB5031988   12/4/2023 12:00:00 AM
CLIENT01   Update            KB5015684   12/4/2023 12:00:00 AM
```

5 updates listed, most recent installed 12/4/2023.

**Finding:** Security and system updates are roughly three years out of date.
**Evidence:** All five listed hotfixes installed on the same date, December 2023 — nothing more recent recorded.
**Risk:** The machine is unpatched against several years of disclosed vulnerabilities, not just hypothetical ones.
**Recommended action:** Investigate why Windows Update isn't delivering new patches and restore normal update delivery.

**Note:** `Get-HotFix` isn't a complete patch-compliance report on its own — it only lists hotfixes Windows Update tracked this way, not every update type (e.g. some cumulative/feature updates or Defender platform updates aren't always reflected the same way). Treat this as one data point, not final proof either way.

### Part 4 — Local accounts and administrative privileges

**Steps:**
```powershell
Get-LocalGroupMember -Group "Administrators"
Get-LocalGroupMember -Group "Users"
```

**Result:**

```
Get-LocalGroupMember -Group "Administrators"
ObjectClass Name                   PrincipalSource
User        CLIENT01\Administrator Local
User        CLIENT01\Miew          Local
Group       TECHNOVA\Domain Admins ActiveDirectory

Get-LocalGroupMember -Group "Users"
ObjectClass Name                             PrincipalSource
Group       NT AUTHORITY\Authenticated Users Unknown
Group       NT AUTHORITY\INTERACTIVE         Unknown
Group       TECHNOVA\Domain Users            ActiveDirectory
```

| Question | Answer |
|---|---|
| Local administrators | `CLIENT01\Administrator`, `CLIENT01\Miew` (local accounts), plus `TECHNOVA\Domain Admins` (nested domain group) |
| Is the everyday account (HR/Sarah) an administrator? | No — confirmed when her account couldn't open an admin-only action without a credential prompt |
| Built-in Administrator account present? | Yes |
| Why ordinary employees shouldn't have local admin | If their account is compromised, the attacker is limited to what a standard user can do rather than gaining full control of the machine |
| Risk if an admin account is compromised | Broader access — potentially password resets, other account access, or escalation to higher-level access |

**Real-world test performed:** The HR account (Sarah) attempted an admin-only action on CLIENT01 and was blocked; elevating required entering a domain administrator credential at the UAC prompt, which succeeded.

**Lesson worth flagging:** `TECHNOVA\Domain Admins` is nested inside the local `Administrators` group on CLIENT01 by default (standard behavior for any domain-joined Windows machine) — meaning any Domain Admin credential can elevate on *any* domain-joined workstation, not just DC01. That's convenient for administration but is also exactly the kind of built-in lateral-movement path real attackers target once they compromise one domain admin credential.

### Part 5 — Windows Firewall assessment

**Steps:**
```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
```

**Result:**

```
Domain     True    NotConfigured    NotConfigured
Private    True    NotConfigured    NotConfigured
Public     True    NotConfigured    NotConfigured
```

All three profiles enabled. `NotConfigured` for the default actions doesn't mean unprotected — it means the OS default applies (block unsolicited inbound, allow outbound), which matches what was already confirmed with real rule counts in `windows-firewall.md` (68 inbound Allow / 36 outbound Allow rules on the active store).

**Why disabling the firewall isn't a troubleshooting shortcut:** it removes a layer of protection against inbound connection attempts with no guarantee the actual problem is firewall-related — attackers can exploit the opening in the meantime.

### Part 6 — Disk encryption assessment

**Steps:**
```powershell
Get-BitLockerVolume
```

**Result:**

```
ComputerName: CLIENT01
VolumeType      Mount Point  CapacityGB  VolumeStatus    Encryption Percentage  KeyProtector  AutoUnlock  Protection Status
OperatingSystem C:           29.35       FullyDecrypted  0                      {}                        Off
```

| Question | Answer |
|---|---|
| BitLocker available? | Yes (cmdlet runs, volume is visible) — though viewing it required an admin account, not the standard user |
| OS drive encrypted? | No — `FullyDecrypted`, 0% |
| Protection status | Off |
| Why unavailable | Not a hardware/edition limitation — it's available but was never turned on by an admin |

**Finding:** BitLocker is available on this machine but has never been enabled.
**Evidence:** `VolumeStatus: FullyDecrypted`, `EncryptionPercentage: 0`, `ProtectionStatus: Off`, no key protector configured.
**Risk:** If the device is lost or stolen, its data at rest is fully readable without needing to bypass Windows login at all (e.g. by pulling the disk) — the risk is proportional to what's actually stored on it. For this lab specifically there's no real/sensitive data at stake, but in a real deployment this would be a genuine exposure.
**Recommended action:** Document and seek authorization for an admin to enable BitLocker on the OS volume.

### Part 7 — Security services

**Steps:**
```powershell
Get-Service WinDefend, mpssvc, wuauserv, EventLog
```

**Result:**

```
Status   Name       DisplayName
Running  EventLog   Windows Event Log
Running  mpssvc     Windows Defender Firewall
Running  WinDefend  Microsoft Defender Antivirus Service
Stopped  wuauserv   Windows Update
```

**Finding:** Every expected security service is running except Windows Update (`wuauserv`), which is stopped.
**Does a stopped service automatically mean a problem?** No — not on its own. But in this case it's a plausible explanation tying together two other findings in this same assessment: if `wuauserv` isn't running, that would account for both the outdated Defender signatures (Part 2) and the absence of any hotfixes newer than December 2023 (Part 3), since both normally rely on the Windows Update pipeline.
**Recommended action:** Start the Windows Update service and confirm whether signature and patch delivery resumes, rather than treating Parts 2, 3, and 7 as three unrelated findings.

### Part 8 — Event Viewer inspection

**Steps:** `Win + R` → `eventvwr.msc` → **Windows Logs** → Application / System / Security.

| Question | Answer |
|---|---|
| What Event Viewer does | Records system/application activity for troubleshooting and security monitoring |
| Application log vs. System log | Application log relates to installed apps/software; System log relates to the OS and its components (drivers, services) |
| Expected contents of the Security log | Logon/logoff activity, permission or privilege changes, policy changes |
| Warnings/errors found | Yes — in the System log, entries referencing COM permission issues not being granted for local activation |

**Specific events noted:** Event ID 8198 (Application), Event ID 1014, 7031, and 10016 (System).

**Honest framing worth adding:** Event IDs 1014 (DNS client timeout), 7031 (a service terminated unexpectedly and was restarted), 10016 (DCOM permission warning), and 8198 (a cryptographic/certificate-related application error) are all commonly seen on a huge number of ordinary Windows installations, including fully healthy ones — none of them are, by themselves, evidence of compromise. Treat them as routine noise to note, not as findings requiring action, unless they start recurring alongside something else suspicious.

### Overall assessment — CLIENT01

| Area | Status |
|---|---|
| UAC | Enabled, correctly configured — no issue |
| User privilege separation | Working as intended — HR account correctly blocked from admin actions |
| Defender | Enabled but signature intelligence outdated |
| Patching | ~3 years behind — 5 hotfixes, none newer than Dec 2023 |
| Firewall | Enabled on all profiles, default actions as expected |
| Disk encryption | Available, never enabled |
| Security services | All running except Windows Update, which is stopped |
| Event logs | Routine warnings only, nothing indicating compromise |

**Conclusion:** CLIENT01 has its baseline protections (UAC, firewall, least-privilege separation) correctly configured and functioning, but its threat-intelligence and patch currency are both significantly out of date — and the stopped Windows Update service is the most likely single root cause tying those two findings together. Disk encryption being off is a secondary, lower-urgency finding for a lab machine with no sensitive data on it.

## Verification log

| Date | Check | Result |
|---|---|---|
| 2026-12-03 | UAC level and behavior confirmed via Settings | Success — Always notify, enabled |
| 2026-12-03 | `Get-MpComputerStatus` re-checked | Success — confirms Practical 1's outdated-signature finding still holds |
| 2026-12-03 | `Get-HotFix` reviewed | Success — 5 updates, most recent 12/4/2023 |
| 2026-12-03 | `Get-LocalGroupMember` for Administrators/Users reviewed | Success — HR account confirmed non-admin; Domain Admins confirmed nested in local Administrators |
| 2026-12-03 | `Get-NetFirewallProfile` re-checked | Success — all 3 profiles enabled, consistent with `windows-firewall.md` |
| 2026-12-03 | `Get-BitLockerVolume` checked | Success — BitLocker available, not enabled |
| 2026-12-03 | `Get-Service` on WinDefend/mpssvc/wuauserv/EventLog | Success — all running except `wuauserv` (stopped) |
| 2026-12-03 | Event Viewer (Application/System logs) reviewed | Success — routine warnings only (Event IDs 8198, 1014, 7031, 10016) |

## Key terms

| Term | Meaning |
|---|---|
| UAC (User Account Control) | Prompts for consent/credentials before allowing changes that require elevated privileges |
| `Get-HotFix` | Lists installed Windows hotfixes known to Windows Update tracking — not a complete patch-compliance report on its own |
| BitLocker | Windows' built-in full-disk encryption feature; being available isn't the same as being enabled |
| DCOM (Event ID 10016) | Distributed COM — a common source of benign permission warnings in Event Viewer |
| Nested group membership | A group (e.g. `Domain Admins`) added as a member of another group (e.g. local `Administrators`), inheriting that group's rights wherever it's nested |

## Lessons learned

- A finding is only useful as **condition + evidence + risk + recommended action** — "enabled" or "running" alone doesn't tell you whether something is actually effective.
- Separate findings can share one root cause. Here, outdated Defender signatures and outdated hotfixes both plausibly trace back to one stopped service (`wuauserv`) — worth checking for that kind of connection before treating every finding as independent.
- Domain Admins being nested in every domain-joined machine's local Administrators group is standard and necessary for administration, but it's also a real lateral-movement path if any one domain admin credential is compromised.
- Not every warning/error in Event Viewer is a security concern — recognizing routine Windows noise (DCOM permission warnings, service restarts, DNS timeouts) avoids chasing non-issues.

## Next

- Investigate and restart Windows Update (`wuauserv`) and re-check signature/patch status afterward
- Security auditing & Event Viewer (deeper pass)
- Privileged access & AD security

## References

- _Title — URL — date accessed_
