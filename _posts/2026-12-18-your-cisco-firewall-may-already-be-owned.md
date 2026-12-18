---
title: "Your Cisco Firewall May Already Be Owned"
date: 2026-12-18 07:20:00 +0700
categories: [Networking, Security Tools]
tags: [cisco, asa, ftd, cve-2026-131524, vpn, firewall, patching, cisa-kev]
description: "CVE-2026-131524 gives root on Cisco ASA and FTD firewalls with remote access VPN on, and attackers have used it since November. Patch to the December builds, then check for compromise."
author: elena
image:
  path: /assets/img/posts/cisco-asa-ftd-owned-lead.svg
  alt: "A Cisco ASA 5500-X firewall in a rack, its orange front panel and cabling visible (Photo: AlphaKor)"
og_image: /assets/og/your-cisco-firewall-may-already-be-owned.png
faq:
  - q: "Is my Cisco firewall affected by CVE-2026-131524?"
    a: "Only if two things line up: the device runs an affected ASA or FTD release, and it has SSL VPN enabled on an interface or IKEv2 remote access VPN with client services enabled. Cisco Secure Firewall Management Center (FMC) is not affected. Run show version to get the exact release, then check that release in the Cisco Software Checker. The checker result for your exact build is the authority, not a comparison of version numbers."
  - q: "I already installed the September 2026 update. Am I done?"
    a: "You are protected from CVE-2026-131524, the exploited root flaw, because Cisco fixed it in the September hardening releases. You are not done. Those September builds do not fix the four SSL VPN login flaws Cisco disclosed on December 16 (CVE-2026-131525, CVE-2026-131526, CVE-2026-131527 and CVE-2026-131529). Move to the December build for your train, such as ASA 9.20.4.54 or FTD hot fix 7.4.12-HZ-3, and still check whether the device was exposed before September."
  - q: "My ASA shows 9.20.4.235, which is higher than 9.20.4.49. Am I safe?"
    a: "No. Builds such as 9.20.4.235 are August emergency hot fixes on their own branch, and Cisco lists them as still affected in the September hardening advisory. The same applies to 9.18.4.135, 9.22.3.191, 9.23.1.195, 9.23.1.211, 9.24.1.155 and 9.24.1.221. Cisco says customers on those hot fixes must install the listed first fixed release. A bigger number does not mean a safer build here."
  - q: "What should I check for compromise after patching?"
    a: "Cisco has published no indicators of compromise, so there is no hash or log string that settles it. Preserve the running configuration, logs and crash records before you reload. Then look for reloads you did not schedule, crash records, configuration changes you cannot tie to a change ticket, and local users, tunnel groups or rules you did not create. If the device was exposed and unpatched at any point since November, treat it as a forensic candidate and rotate the secrets it held, including local VPN accounts and pre-shared keys."
---

If you run a Cisco ASA or FTD firewall with remote access VPN turned on, stop reading the headlines and go check the box. I mean that literally. Cisco disclosed on December 16 that [CVE-2026-131524](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV), a flaw in the VPN web server shared by ASA and FTD software, lets an unauthenticated remote attacker run code as root. Cisco rates it CVSS 10.0, the top of the scale. Its security team became aware of active exploitation in November 2026.

This is enterprise and small-office gear, not a home router warning. If your house has no ASA in a rack and no FTD in a lab, you can close the tab. If you administer one, or inherited one, or run one in a homelab with the VPN portal facing the internet, the next hour matters more than your morning coffee.

My verdict is blunt: patch to the December builds listed below, then assume the patch arrived late and go looking for what got in first. Patching closes the door. It does not evict anyone who walked through it in November.

## Why this one is worse than a normal patch Tuesday

The bug is a heap-based buffer overflow, CWE-122, caused by improper handling of an internal buffer in the VPN web server. An attacker sends crafted HTTP requests to the VPN interface. No account, no password, no user interaction. Cisco says a successful attempt can crash the device or execute arbitrary code as root, possibly resulting in complete compromise of the firewall. Root on the box that decides what traffic reaches your internal network is about as bad as network flaws get.

Cisco found the flaw while resolving a Technical Assistance Center support case. I keep coming back to that detail, because it tells you this was not caught by a tidy internal audit. A customer problem surfaced it.

The timeline is the part that should bother you. Cisco fixed the flaw in its [September 2026 hardening releases](https://www.cisco.com/c/en/us/support/docs/csa/cisco-sa-hardening-asaftdfmc-uvpPROhN.html), published September 16, without naming this CVE. The September advisory grouped fixes by weakness class under CVE-2026-20329 through CVE-2026-20336. Then, in November, Cisco's PSIRT became aware the flaw was being exploited. The standalone advisory and CVE appeared on December 16. [CISA added it to the Known Exploited Vulnerabilities catalog the same day](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog), with a federal due date of Saturday, December 19, and forensic triage required under BOD 26-04. Yes, Saturday. Federal admins get no weekend either.

So there are really two populations of devices. Firewalls that took the September hardening release have been protected from this CVE since before the exploitation Cisco describes. Firewalls that skipped it sat exposed to an exploited root flaw for weeks, with no advisory saying so until December 16. Cisco has published no attacker name, no victim count and no indicators of compromise. Anyone who tells you your specific box is clean, or dirty, from that record alone is guessing.

![Timeline showing the September 16 hardening fix shipped unnamed, November exploitation, the December 16 advisory and KEV listing, and the Saturday December 19 federal deadline with forensic triage](/assets/img/posts/cisco-exploited-timeline.svg)
*The fix shipped in September. The warning arrived in December. That gap is why patching alone is not the whole job.*

## First, find out whether you are exposed

A device is vulnerable only when both conditions hold. It runs an affected ASA or FTD release, and it has at least one of these configurations: SSL VPN enabled on an interface, or IKEv2 remote access VPN with client services enabled. Cisco Secure Firewall Management Center (FMC) is not affected by the RCE. There is no workaround. Cisco says so plainly, and I believe it, because the vulnerable service is the VPN portal you deliberately publish.

On an ASA, start with three read-only checks. Save the output with your change ticket.

```text
show version
show running-config webvpn
show running-config crypto ikev2
```

`show version` gives the exact running release and the uptime. Note the release number itself, not just the train. In the webvpn output, look for `enable <interface_name>` under the webvpn block. In the IKEv2 output, look for a line in the form `crypto ikev2 enable <interface_name> client-services port <port_numbers>`. Either one, on an affected release, means exposed.

On FTD, remote access VPN is configured in FMC under Devices, then VPN, then Remote Access, or in Firewall Device Manager under Remote Access VPN. Check there, and check the running release in the device inventory. Then take the exact release to the Cisco Software Checker, which Cisco links from its advisories. The checker names the advisories that hit a specific release and the earliest release that fixes them. Trust that result over any table, including mine. Tables age. The checker reads your build.

## Patch to the December builds, not the September ones

Here is where people will go wrong, so I will be specific. The September hardening builds fix CVE-2026-131524. For the record, they are ASA 9.16.4.103 (9.16 and earlier), 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 and 9.24.1.26, and FTD 7.0.10 (7.0 and earlier), 7.2.12, 7.4.8, 7.6.6, 7.7.13, 10.0.2 and 10.1.0.

Do not stop there. On December 16 Cisco also published a [companion advisory for four SSL VPN login flaws](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x), and Cisco states that the September releases do not include those fixes. If you patch this week, patch once, to a build that covers all five flaws.

| Train | Patch to (fixes all five) |
| --- | --- |
| ASA 9.20 | 9.20.4.54 |
| ASA 9.22 | 9.22.3.50 |
| ASA 9.24 | 9.24.10.3 |
| ASA 9.18 and earlier, 9.23 | Move to a fixed release |
| FTD 7.4 | Hot fix 7.4.12-HZ-3 |
| FTD 7.6 | Hot fix 7.6.10-ES-1 |
| FTD 10.1 | 10.1.1-F-2 (200 Series) or 10.1.1-E-1 |
| FTD 7.2 and earlier, 7.7, 10.0 | Move to a fixed release |

![Chart listing the December builds that fix all five flaws: ASA 9.20.4.54, 9.22.3.50 and 9.24.10.3, FTD hot fixes 7.4.12-HZ-3, 7.6.10-ES-1 and 10.1.1-F-2 or 10.1.1-E-1, with trains that must move to a fixed release](/assets/img/posts/cisco-patch-all-five.svg)
*December builds fix the RCE and the four SSL VPN login flaws. September builds fix the RCE only. FTD 7.4.13 and 7.6.11 are listed for January 2027.*

Two traps deserve their own paragraph. The first is the August hot fix trap. Cisco's September advisory lists hot fix builds 9.18.4.135, 9.20.4.235, 9.22.3.191, 9.23.1.195, 9.23.1.211, 9.24.1.155 and 9.24.1.221 as still affected, and says customers who installed one must install the listed first fixed release. Several of those numbers look higher than the fixed release on the same train, because hot fixes live on their own branch. If you patched fast in August and felt virtuous about it, check this first. Your reward for speed may be a build Cisco still wants you off.

The second trap is FTD 10.1. Cisco's CVE record lists 10.1.0 as affected, while the September hardening table names 10.1.0 as the first fixed release. I cannot give you a clean RCE-only verdict for that train, and neither can the public record. Use the December hot fixes, 10.1.1-F-2 for Secure Firewall 200 Series platforms or 10.1.1-E-1 for other platforms, and confirm in the Software Checker.

One practical mercy: if you have no Cisco service contract, you can still get fixed software. Cisco's advisory says customers who bought directly without a contract, or who cannot get the software through their seller, should contact Cisco TAC with the product serial number and the advisory URL as evidence of entitlement to a free upgrade. Small offices running secondhand ASAs, that paragraph is for you.

## The four login flaws riding along

The companion advisory covers CVE-2026-131525, CVE-2026-131526, CVE-2026-131527 and CVE-2026-131529. These are narrower than the RCE, and the conditions matter. They affect devices configured for remote access SSL VPN where at least one tunnel group uses only an authentication method that requires interactive follow-up steps, such as LDAP, RADIUS or LOCAL. Cisco confirms the flaws do not affect devices where every tunnel group, including DefaultRAGroup and DefaultWEBVPNGroup, uses digital certificates with SCEP enrollment disabled, or SAML 2.0 single sign-on. To check your tunnel groups, Cisco points to `show running-configuration all tunnel-group` and the authentication line in each webvpn-attributes section. If any tunnel group lists only aaa, the device is affected by these four.

The worst of the four is CVE-2026-131525, CVSS 7.4. A logic error in user authentication can leave a stale authentication handle behind after a rejected password, and an attacker can reuse that handle to connect with no authentication. CVE-2026-131527, CVSS 6.8, lets an attacker hijack another user's in-progress login. CVE-2026-131526, CVSS 5.3, lets an attacker cancel another user's in-progress multifactor or password login, a denial of service against that user. CVE-2026-131529, also 5.3, comes from an insufficient string comparison that can let an attacker hijack a pending VPN session.

Cisco says its PSIRT is not aware of public announcements or malicious use of these four, and none of them is in the KEV catalog. That is a different risk class from the exploited RCE, and I am not going to pretend otherwise. It is still no reason to leave them open. An authentication bypass that needs a password-based tunnel group describes a large share of real SSL VPN deployments. Cisco Secure Access, the cloud service, has already been addressed on Cisco's side with no user action required. On-prem ASA and FTD boxes are on you.

This pattern, where the headline fix leaves a second package or a second flaw open, is exactly what bit readers in our [Dropbear ECDSA piece](/posts/dropbear-ssh-leaks-ecdsa-keys-by-timing/) this week. The patch target is the full set, never the first build that closes the scariest CVE.

## Then go looking for the intruder

CISA marked this KEV entry for forensic triage, and CISA's own alert explains why: agencies must check whether threat actors compromised the system before the patch was applied. That logic applies to your network too, whatever your jurisdiction. Root code execution on a firewall does not politely uninstall itself when you upgrade the image. And a failed exploit attempt crashes the device, which means your reload history is evidence.

Sequence matters, because patching involves a reload and reloads rotate logs. Before you upgrade, preserve what you can: the running configuration, the logs, the uptime from `show version`, and any crash records. Cisco's own ASA forensic guidance warns that rebooting a suspected device destroys volatile evidence such as memory contents and connection tables, so if you already suspect tampering, isolate the device and collect evidence before you reload it. For most admins the practical order is: snapshot everything, patch in a planned window, then hunt with the snapshots in hand.

Here is the hunt I would run on any box that was exposed and unpatched at any point since November.

1. **Check the reload history.** Compare uptime and boot records against your change tickets and maintenance windows. An unplanned reload of a VPN gateway in November or December deserves an explanation. A crash record pointing at the VPN service deserves a closer one.
2. **Diff the configuration.** Compare the running configuration with your last approved backup. Look for local users you did not create, tunnel groups or group policies you do not recognize, new access rules, and changes to the webvpn configuration itself.
3. **Review VPN activity.** Look at authentication logs and concurrent sessions for the exposure window. Successful logins at odd hours, from networks you do not serve, or for accounts that should not exist are leads. Treat a logging gap around a reload as a lead too.
4. **Rotate what the box knew.** If the device was exposed on an affected build, rotate local VPN account passwords and pre-shared keys, and review certificates stored on the device. A root compromise means the attacker could read what the firewall held. Our [IIS zero-days checklist](/posts/two-iis-zero-days-in-one-week-patch-now/) made the same point about stolen machine keys: a patch does not un-steal a secret.
5. **Escalate when the evidence smells wrong.** Unexplained configuration changes, reloads you cannot account for, or signs of image tampering mean you are in incident response, not patching. Open a TAC case and bring in help. Cisco's forensic procedures for ASA cover image hash verification and signed-image checks, which is the right depth for a suspected root compromise.

Be honest about the limits while you do this. Cisco has published no indicators of compromise, no request signature and no victim count. A clean uptime does not clear a device, because successful code execution need not crash anything. What you can establish is whether the box was exposed, whether its history shows anomalies, and whether its secrets are still trustworthy. If the exposure window is real and the answers are murky, rebuilding trust from a known-good configuration beats hoping.

## What I would do this weekend

If I owned this fleet, my Friday would look like this. Inventory every ASA and FTD, including the virtual ones and the lab box someone forgot. Run the exposure checks. Snapshot configurations and logs. Patch straight to the December builds, migrating the trains that have no December fix, and verify each device reports the new release after reload. Then work the compromise checklist for every device that spent any part of November or December exposed on an old build.

The uncomfortable lesson is not that Cisco shipped a bug. Every vendor ships bugs. It is that the fix sat in a September hardening release, grouped under weakness classes, while the exploited flaw it closed went unnamed until December. Admins who patched in September for eight grouped CVEs were protected from a ninth they never heard about. Admins who waited for a named advisory waited through the exploitation window. That is an argument for treating hardening releases as security releases, promptly, even when the advisory reads like housekeeping. Cisco's grouping may streamline disclosure. It also hides the stakes.

Patch first. Then go find out whether you were already owned. The title of this piece is a question, and right now, only your firewall's history can answer it.

## Frequently asked questions

**Is my Cisco firewall affected by CVE-2026-131524?**

Only if two things line up: the device runs an affected ASA or FTD release, and it has SSL VPN enabled on an interface or IKEv2 remote access VPN with client services enabled. Cisco Secure Firewall Management Center (FMC) is not affected. Run show version to get the exact release, then check that release in the Cisco Software Checker. The checker result for your exact build is the authority, not a comparison of version numbers.

**I already installed the September 2026 update. Am I done?**

You are protected from CVE-2026-131524, the exploited root flaw, because Cisco fixed it in the September hardening releases. You are not done. Those September builds do not fix the four SSL VPN login flaws Cisco disclosed on December 16 (CVE-2026-131525, CVE-2026-131526, CVE-2026-131527 and CVE-2026-131529). Move to the December build for your train, such as ASA 9.20.4.54 or FTD hot fix 7.4.12-HZ-3, and still check whether the device was exposed before September.

**My ASA shows 9.20.4.235, which is higher than 9.20.4.49. Am I safe?**

No. Builds such as 9.20.4.235 are August emergency hot fixes on their own branch, and Cisco lists them as still affected in the September hardening advisory. The same applies to 9.18.4.135, 9.22.3.191, 9.23.1.195, 9.23.1.211, 9.24.1.155 and 9.24.1.221. Cisco says customers on those hot fixes must install the listed first fixed release. A bigger number does not mean a safer build here.

**What should I check for compromise after patching?**

Cisco has published no indicators of compromise, so there is no hash or log string that settles it. Preserve the running configuration, logs and crash records before you reload. Then look for reloads you did not schedule, crash records, configuration changes you cannot tie to a change ticket, and local users, tunnel groups or rules you did not create. If the device was exposed and unpatched at any point since November, treat it as a forensic candidate and rotate the secrets it held, including local VPN accounts and pre-shared keys.
