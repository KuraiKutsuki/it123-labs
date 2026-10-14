# IT 123 - Week 10 Laboratory Notes
## Firewall and VPN Configuration (Windows OS)

> **Scope:** Windows host computer, following the Week 10 guide and the student's explicit Windows-only instruction for this activity. These notes summarize the PDF and session evidence from 2026-10-14; they are not a new live inspection of Windows. Passwords and pre-shared key values are excluded.

---

## 1. Overview & Objectives

The laboratory covers Windows Defender Firewall rules, a Windows built-in VPN connection, and documentation of the actual test results.

**Key Objectives:**
- Create inbound and outbound HTTP rules for TCP port 80.
- Apply the lab rules to the Public profile and document their enabled states.
- Compare HTTP page display before and after disabling the outbound lab rule.
- Configure a test VPN using L2TP/IPsec with a pre-shared key.
- Record connected/disconnected status and compare public IPv4 readings.

**Sources:** The original Week 10 laboratory guide, the screenshots and captions in [Lab_Week10.pdf](Lab_Week10.pdf), and the student's screenshots and confirmations during the lab session. The original guide's Task 1, Task 2, and Task 3 order is retained below. The PDF has nine pages.

The guide requires a brief report covering firewall rules, VPN setup and verification, and screenshots, submitted through Moodle before the next topic. Moodle submission is not established by the existence of the PDF. Weeks 8 and 9 had no laboratory activity, as confirmed by the student; Week 10 follows Week 7 directly.

---

## 2. Environment & Supporting Test Choices

| Component | Documented Configuration |
| :--- | :--- |
| Execution environment | Student's Windows host computer; no Windows VM used |
| Firewall console | Windows Defender Firewall with Advanced Security |
| Active network profile at the initial inspection | Public |
| HTTP browser target | `http://neverssl.com/` |
| VPN client | Windows (built-in) |
| VPN profile | `IT123 Week10 - Test VPN` |
| VPN server entered | `public-vpn-185.opengw.net` |
| VPN type | L2TP/IPsec with pre-shared key |
| Sign-in method | Username and password |

**User-authorized supporting choices:** The guide supplied no HTTP test address or actual VPN endpoint/account. NeverSSL and the public VPN Gate test service were selected with the student's authorization. They were not professor-supplied assignment values. The provider's pre-shared-key requirement supplemented the guide's generic L2TP/IPsec selection. No additional VPN client was installed.

Provider reference: [VPN Gate L2TP/IPsec instructions](https://www.vpngate.net/en/howto_l2tp.aspx). Public relay availability can change; the recorded hostname is a historical lab setting, not a guarantee of future availability. Provider login and key values are deliberately omitted from these submission notes.

---

## 3. Task 1: Configuring Windows Firewall Rules

### A. Open the Firewall Console

Navigation from the guide:

```text
Control Panel > System and Security > Windows Defender Firewall > Advanced Settings
```

**Observed Result:** The console opened. The initial overview showed Public Profile is Active, with unmatched inbound connections blocked and unmatched outbound connections allowed.

**PDF Evidence:** Page 2.

### B. Inbound HTTP Rule

Selected Inbound Rules > New Rule > Port and configured the following:

| Setting | Recorded Value |
| :--- | :--- |
| Name | `IT123 Week10 - Allow HTTP (Inbound)` |
| Direction | Inbound |
| Protocol | TCP |
| Local port | 80 |
| Action selected in the guided procedure | Allow the connection |
| Profile | Public only; Domain and Private unchecked |
| Initial enabled state | Yes |

**Observed Result:** The wizard showed TCP local port 80 and Public only. The created-rule list showed the named entry with Profile Public and Enabled Yes. The Action column was not visible in the supplied list screenshot; do not treat that image as an independent inspection of every saved setting.

**PDF Evidence:** Port selection on page 2; profile and created entry on page 3.

### C. Outbound HTTP Rule

Repeated the guide's port-rule procedure under Outbound Rules:

| Setting | Recorded Value |
| :--- | :--- |
| Name | `IT123 Week10 - Allow HTTP (Outbound)` |
| Direction | Outbound |
| Protocol | TCP |
| Remote port | 80 |
| Action selected in the guided procedure | Allow the connection |
| Profile | Public only; Domain and Private unchecked |
| Initial enabled state | Yes |

**Observed Result:** The outbound wizard showed TCP remote port 80. The created-rule list showed the named entry with Profile Public and Enabled Yes. The Action column was not visible in that screenshot.

**PDF Evidence:** Port selection on page 3; profile and created entry on page 4.

### D. HTTP Test with Rules Enabled and Outbound Rule Disabled

Opened the selected target in the browser:

```text
http://neverssl.com/
```

The NeverSSL page displayed while both lab entries were last observed enabled. Then the student disabled only `IT123 Week10 - Allow HTTP (Outbound)` and repeated the browser test.

**Observed Results:**
- The outbound rule list showed Enabled No after disablement.
- NeverSSL remained displayed in the subsequent browser screenshot.
- Blocked HTTP access was not demonstrated.

**Verification Limits:** The initial policy allowed unmatched outbound connections. Disabling a new Allow entry therefore did not establish a blocking policy. The static browser image also does not prove an uncached network request. This browser test did not test incoming traffic to a local HTTP service. The guide's expected blocked result must not be substituted for the observed outcome.

**PDF Evidence:** Enabled-rule browser display and disabled outbound entry on page 5; subsequent browser display on page 6.

---

## 4. Task 2: Setting Up a VPN in Windows

### A. Configure the Test Profile

Navigation from the guide:

```text
Settings > Network & Internet > VPN > Add VPN
```

Entered Windows (built-in), profile name `IT123 Week10 - Test VPN`, server `public-vpn-185.opengw.net`, and L2TP/IPsec with pre-shared key. Username and password sign-in and the provider's shared test parameters were used; credentials are excluded here.

**Observed Result:** The upper configuration form showed the provider, profile name, server, and VPN type. The named saved profile was later observed in Windows VPN settings.

**PDF Evidence:** Configuration form on page 6.

### B. Initial Connection Error and Retry

The first connection attempt reported an L2TP security-layer processing error during initial negotiations and Not connected. The student was guided to check the existing VPN type, re-enter the provider's key, save, and retry once.

**Observed Result:** A subsequent Windows screenshot showed `IT123 Week10 - Test VPN` as Connected, with a Disconnect button. The exact edits performed and the cause of recovery are not independently established by that status screenshot.

**Evidence distinction:** The error is documented in the session's supplied screenshot; it is not included in the nine-page PDF. The successful Connected status is included on PDF page 7.

### C. Public IPv4 Verification

Used the guide's browser IP-check method at [WhatIsMyIP](https://www.whatismyip.com/). Taking a pre-connection reading was task-derived preparation using the same method so the readings could be compared.

| Connection State | Browser-Observed Public IPv4 | PDF Page |
| :--- | :--- | :--- |
| Before the test VPN connection | `180.191.84.160` | 7 |
| While Windows reported Connected | `219.100.37.245` | 8 |
| After disconnection | `180.191.84.160` | 9 |

**Observed Result:** The public IPv4 changed while connected and returned to its original value after disconnection. The actual observed VPN egress address is recorded rather than assuming it equals the server's published endpoint address.

**Verification Limit:** The displayed IPv6 remained the same across the supplied screenshots. These results establish the observed IPv4 change, not that all traffic or IPv6 traversed the VPN. Approximate IP geolocation is not proof of the student's physical location.

---

## 5. Task 3: Testing and Documenting Configurations

Firewall evidence records the created entries, enabled-state browser display, outbound disablement, and the subsequent page display. VPN evidence records configuration, Connected status, the IPv4 comparison, and Not connected after selecting Disconnect.

| Task / Test | Documented Result | Evidence Status | PDF Page(s) |
| :--- | :--- | :--- | :--- |
| Inbound HTTP rule | TCP local port 80; Public; named entry Enabled Yes | Wizard settings and created entry observed | 2-3 |
| Outbound HTTP rule | TCP remote port 80; Public; named entry Enabled Yes | Wizard settings and created entry observed | 3-4 |
| HTTP with lab rules enabled | NeverSSL displayed | Browser display observed | 5 |
| Outbound rule disabled | Named entry Enabled No | Rule state observed | 5 |
| Browser after disablement | NeverSSL remained displayed | Display observed; blocking not demonstrated | 6 |
| Inbound traffic test | No incoming HTTP test recorded | Not demonstrated | Not included |
| VPN settings | Built-in client, recorded server, L2TP/IPsec | Configuration observed | 6 |
| Initial VPN error | L2TP negotiation failure | Session screenshot; absent from PDF | Not included |
| VPN connection | Windows reports Connected | Status observed | 7 |
| Public IPv4 change | `180.191.84.160` to `219.100.37.245` | Verified by before/after readings | 7-8 |
| VPN disconnection | Windows reports Not connected | Status observed | 9 |
| Public IPv4 returned | `180.191.84.160` | Verified against baseline | 9 |
| IPv6 tunneling | Displayed IPv6 unchanged | Not established | 7-9 |
| VPN-only private-resource access | No private resource supplied by the public test service | Not demonstrated | Not included |

**Private-Resource Limit:** The public test VPN supported connection and IPv4 verification but supplied no private company resource for the guide's access/disconnection-isolation task. A public website remaining available after disconnection does not establish that restriction. Record this limit instead of claiming the resource became inaccessible.

---

## 6. Post-Lab Cleanup

Cleanup was separately requested by the student because the lab used the everyday Windows computer. It is not an extra submission requirement in the original guide.

| Lab Entry / Check | Recorded Cleanup Result | Evidence |
| :--- | :--- | :--- |
| `IT123 Week10 - Test VPN` | Disconnected, then profile removed | Disconnected screenshot in PDF p. 9; empty VPN list supplied in session |
| Public IPv4 | Returned to `180.191.84.160` | PDF p. 9 |
| `IT123 Week10 - Allow HTTP (Inbound)` | Deleted | Explicit student confirmation and session screenshot |
| `IT123 Week10 - Allow HTTP (Outbound)` | Deleted | Explicit student confirmation and session screenshot |

The two rule-list screenshots did not inventory every rule, and the outbound view was filtered by Disabled; deletion is recorded as student-confirmed rather than an exhaustive independent audit. Cleanup screenshots were retained as session evidence and were not required in the report. The recorded lab entries were accounted for without instructing a firewall reset, registry edits, or changes to unrelated entries.

---

## 7. Deliverables

- **Lab Notes:** [lab_notes.md](lab_notes.md)
- **Formal Lab Report:** [Lab_Week10.pdf](Lab_Week10.pdf) - nine pages, created by the student and reviewed on 2026-10-14.
- **PDF Status:** File existence, extracted text, and rendered pages inspected; original PDF preserved unchanged.
- **GitHub Push / Moodle Submission:** Not performed or verified during this review. The Week 10 guide specifies Moodle submission, not GitHub publication as a separate requirement.

---

## 8. Presentation Review

The PDF contains the principal firewall and VPN screenshots with captions, in the guide's task sequence. All nine pages were rendered and inspected. Key configuration fields, rule identities, VPN states, and IPv4 values are visible; some screenshot text is small at normal page size.

**Suggested targeted correction:** Page 8 includes an additional, uncaptioned post-disconnection IP screenshot beneath the After Connection section. That same result is correctly captioned on page 9. Removing the redundant page 8 image or labelling it clearly as after disconnection would make the sequence easier to follow. The PDF was not edited.

These notes provide the written steps, result explanations, evidence matrix, and limitations alongside the screenshot report. Report review does not establish a grade, instructor acceptance, publication, or Moodle submission.
