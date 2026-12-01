# Operation Iron Shield

**Jarrel Burnley | Vulnerability Management Lab | December 2026**

## Results

| Severity | Baseline | After patching | Final |
|---|---:|---:|---:|
| Critical | 5 | 0 | 0 |
| High | 12 | 1 | 0 |
| Combined | 17 | 1 | 0 |

**100% reduction in detected critical and high findings.**

## Executive summary

Performed a full vulnerability management cycle on one isolated Windows 11 virtual workstation. Authenticated Nessus scans identified 5 critical and 12 high findings. Patching reduced the severe count to one; registry hardening addressed the remaining finding. Final authenticated validation detected no critical, high, medium or low findings. This is a 100% reduction in detected critical/high findings (17 to 0), not a guarantee of absence of vulnerabilities.

## Scope and architecture

Authorized personal lab, November 30–December 1, 2026. Nessus Essentials local scanner on physical Windows host (10.10.50.1); VMware host-only VMnet2; IRON-WS01 (10.10.50.10/24). Basic Network Scan with Windows credentials. Temporary NAT connectivity was used for updates, then host-only isolation restored. No production systems were assessed.

## Assessment and prioritization

Compared unauthenticated discovery with authenticated local assessment. Prioritized critical Windows and Edge findings, .NET and Defender updates using severity, CVSS, VPR, EPSS and known-exploited indicators. The baseline Windows KB5127648 finding had CVSS 9.8 and VPR 9.5; .NET finding had CVSS 8.8 and VPR 8.0. Defender findings were flagged as known exploited. A rollback snapshot preceded changes.

## Remediation execution

Applied Windows and .NET updates, updated Edge from 152.0.4191.66 to 158.0.4370.45 and Defender platform from 4.18.25080.5 to 4.18.26100.4. KB5127694 was recorded as installed. Exact Windows update supersedence was not independently established; authenticated rescanning provides the outcome evidence.

## Residual risk and hardening

Post-patch scan passed authentication and reported one high finding: WinVerifyTrust Signature Validation, CVE-2013-3900 (plugin 166555), CVSS 8.8, VPR 7.6, EPSS 0.4465, flagged known exploited. Enabled EnableCertPaddingCheck in native and WOW6432Node Wintrust Config registry locations, restarted and rescanned. The finding was absent in the final authenticated scan. Compatibility testing beyond the lab was not performed.

## Validation and closure

Compared successful authenticated scans of the same host using Basic Network Scan. Failed credential attempts were excluded from metrics. Final scan completed in 12 minutes with Auth Pass and 87 informational findings across 31 grouped rows. Removed temporary SMB firewall rule and LocalAccountTokenFilterPolicy override; stopped and disabled Remote Registry. Cleanup commands showed no visible errors; no post-cleanup rescan was performed.

## Recommendations and limitations

Maintain recurring authenticated assessments, prioritize known exploited vulnerabilities, test changes before production rollout and track exceptions. Nessus Essentials export was unavailable, so evidence is screenshot-based. Baseline medium count is not legible and is excluded from percentage calculations. Authentication setup issues were resolved before measurement; they are not remediation results.

## Selected evidence

### Authenticated baseline: 5 critical, 12 high, 86 informational.

![Authenticated baseline: 5 critical, 12 high, 86 informational.](evidence/01-baseline-host.png)

### Baseline findings and patch assessment coverage.

![Baseline findings and patch assessment coverage.](evidence/02-baseline-findings.png)

### Installed Windows updates and hotfix evidence.

![Installed Windows updates and hotfix evidence.](evidence/03-installed-updates.png)

### Microsoft Edge update verification.

![Microsoft Edge update verification.](evidence/04-edge-update.png)

### Microsoft Defender version verification.

![Microsoft Defender version verification.](evidence/05-defender-update.png)

### Authenticated post-patch scan.

![Authenticated post-patch scan.](evidence/06-post-patch-host.png)

### One remaining high finding after patching.

![One remaining high finding after patching.](evidence/07-post-patch-findings.png)

### CVE-2013-3900: missing signature validation mitigation.

![CVE-2013-3900: missing signature validation mitigation.](evidence/08-residual-risk.png)

### Registry mitigation commands completed.

![Registry mitigation commands completed.](evidence/09-registry-hardening.png)

### Final authenticated scan: 87 informational findings.

![Final authenticated scan: 87 informational findings.](evidence/10-final-host.png)

### Final list: informational findings only.

![Final list: informational findings only.](evidence/11-final-findings.png)

### Temporary scanning access cleanup commands completed without visible errors.

![Temporary scanning access cleanup commands completed without visible errors.](evidence/12-cleanup.png)

