<p align="center">
  <img src="assets/banner.svg" alt="Active Directory detection samples: five Sigma rules" width="100%">
</p>

<p align="center">
  <a href="https://cybersecurityredteam.com"><img src="assets/btn-web.svg" alt="Website" height="36"></a>
  <a href="https://youtube.com/@CybersecurityRedTeam"><img src="assets/btn-youtube.svg" alt="YouTube" height="36"></a>
  <a href="https://x.com/CyberSecRedTeam"><img src="assets/btn-x.svg" alt="X" height="36"></a>
</p>

# Active Directory detection samples

Five Sigma rules for common Active Directory attack signals, from [Cybersecurity Red Team](https://cybersecurityredteam.com).

## `> ls ./sigma`

| Rule | ATT&CK | Level |
|---|---|---|
| [Possible DCSync by a Non-Computer Account](sigma/dcsync_4662.yml) | T1003.006 | critical |
| [RC4 Service Ticket Request (Possible Kerberoasting)](sigma/kerberoast_rc4_4769.yml) | T1558.003 | high |
| [RC4 TGT Request Without Pre-Authentication (Possible AS-REP Roasting)](sigma/asrep_roast_4768.yml) | T1558.004 | high |
| [Member Added to Domain Admins](sigma/domain_admins_member_added_4728.yml) | T1098 | critical |
| [Windows Security Audit Log Cleared](sigma/security_log_cleared_1102.yml) | T1070.001 | critical |

## `> cat ./before-you-use`

These rules are marked **experimental**. Test them in a lab and tune them to your environment before alerting in production.
They need Windows Security auditing on domain controllers (Kerberos Authentication Service, Kerberos Service Ticket Operations,
Directory Service Access and Security Group Management). Event 4662 also needs an audit SACL on the domain object.

Convert to your SIEM with [sigma-cli](https://github.com/SigmaHQ/sigma-cli).

## `> ls ./field-notes`

- [Set up a free Active Directory lab](https://cybersecurityredteam.com/how-to-set-up-a-free-active-directory-lab/)
- [Detecting Kerberoasting with Event ID 4769](https://cybersecurityredteam.com/detecting-kerberoasting-windows-event-id-4769-defense/)
- [Detecting and preventing Pass-the-Hash](https://cybersecurityredteam.com/detecting-and-preventing-pass-the-hash/)
- [Free SOC & Red Team Detection Cheatsheet](https://norte12.gumroad.com/l/soc-cheatsheet-free): 2-page PDF
- Full toolkit (paid): [Active Directory & BloodHound Defense Toolkit](https://norte12.gumroad.com/l/ad-bloodhound-defense-toolkit-2026)

## `> cat ./rules-of-engagement`

```
[!] Use only on systems you own or are authorized to assess.
```
