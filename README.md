# Operation Iron Shield

![Operation Iron Shield portfolio cover](./operation-iron-shield-thumbnail.png)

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

## Illustrated walkthrough

### 1. Establish the baseline

I ran an authenticated Nessus scan against one Windows 11 lab VM. It showed 5 critical and 12 high findings. The findings list gave me the evidence to prioritize what to fix first.

![Authenticated Nessus baseline by severity](./evidence/01-baseline-host.png)

![Findings used to prioritize remediation](./evidence/02-baseline-findings.png)

### 2. Apply and verify updates

I applied Windows, Edge, and Defender updates and checked the installed updates and versions before scanning again.

![Installed Windows updates](./evidence/03-installed-updates.png)

![Updated Microsoft Edge version](./evidence/04-edge-update.png)

![Updated Microsoft Defender version](./evidence/05-defender-update.png)

### 3. Investigate the remaining high finding

The authenticated rescan reduced the count to one high finding. I reviewed Nessus’s supporting evidence and applied the missing Windows signature-validation mitigation rather than assuming patching had closed it.

![Authenticated post-patch scan](./evidence/06-post-patch-host.png)

![One high finding remains](./evidence/07-post-patch-findings.png)

![Scanner evidence for the missing mitigation](./evidence/08-residual-risk.png)

![Registry mitigation applied](./evidence/09-registry-hardening.png)

### 4. Verify closure on the same host

The final authenticated scan returned zero critical and zero high findings, with 87 informational findings still reported. That verifies the result within the scope of this lab scan.

![Final authenticated scan by severity](./evidence/10-final-host.png)

![Final informational findings list](./evidence/11-final-findings.png)

### 5. Remove temporary scanning access

I removed the temporary access changes used for the authenticated assessment. The cleanup commands showed no visible errors; I did not run another scan afterward.

![Cleanup command output](./evidence/12-cleanup.png)

