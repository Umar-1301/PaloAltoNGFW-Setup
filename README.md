# Palo Alto NGFW Lab — Egress Control + GlobalProtect (LDAP Auth)

This project documents a Palo Alto NGFW lab focused on:
1) controlling outbound internet access (including restricting a Domain Controller’s egress), and  
2) configuring GlobalProtect remote access using LDAP authentication against Active Directory.

AD is used only as an identity source for LDAP authentication and as a protected internal asset (DC egress restricted).

## Goals
- Stand up a Palo Alto firewall in a virtual lab with clean management access
- Provide controlled outbound internet access using security policy + NAT
- Restrict Domain Controller outbound access to Windows Update destinations (least exposure)
- Configure GlobalProtect (Portal + Gateway) with certificate-based TLS and LDAP authentication
- Validate and troubleshoot using firewall logs (e.g., authd.log) and policy hit-counts

## Lab overview (high level)
- Palo Alto VM with 3 interfaces:
  - Management (separate management subnet)
  - Internal (trusted subnet: DC + internal hosts)
  - External (egress path; NAT to upstream/home network)
- Default gateway for internal hosts points to the firewall internal interface
- Firewall performs outbound NAT and enforces egress policy
- AD/DC provides LDAP directory services for GlobalProtect authentication

## What I configured

### 1) Base firewall bring-up (management + interfaces)
- Assigned management IP and ensured my host had connectivity to the management subnet (so GUI loads)
- Built internal interface + internal zone for lab hosts
- Built external interface + external zone for egress
- Applied management profile correctly (lesson learned: the wrong management profile/placement can break reachability)

### 2) Internet access for internal hosts (policy + NAT)
- Created a default route toward the upstream/virtual router
- Created a security policy permitting internal-to-external outbound traffic (as needed)
- Created an outbound SNAT rule for internal hosts to access the internet
- Validated by pinging external IPs first, then validating DNS + HTTP/HTTPS access

### 3) Restricting DC egress with URL Filtering (Windows Update only)
Objective: reduce DC exposure by blocking general browsing while allowing Windows Update traffic.

Implementation pattern:
- Create a custom URL category containing Windows Update destinations
- Create a URL Filtering profile and set actions for that category
- Attach the URL Filtering profile to the outbound security policy for the DC

Notes:
- URL filtering effectiveness depends on licensing/content being active
- Validation method: attempt general browsing (should fail) and run Windows Update traffic (should succeed)

### 4) GlobalProtect remote access (Portal + Gateway)
Objective: allow remote users to authenticate and land into the internal zone via a tunnel interface.

Configuration steps:
- Created a local self-signed CA certificate (to sign other certs)
- Created a GlobalProtect Portal/Gateway certificate signed by that CA
  - Common Name (CN) set to the external IP clients connect to
- Built SSL/TLS Service Profile to define allowed TLS versions and crypto parameters
- Built LDAP Server Profile pointing to the Domain Controller
  - Base DN set to the domain tree
  - Bind DN uses a dedicated service account (least privilege approach)
- Built Authentication Profile using the LDAP Server Profile
- Created a tunnel interface in the internal zone (the VPN termination “landing point”)
- Created the GlobalProtect Portal (external-facing authentication point)
- Created the GlobalProtect Gateway (VPN entry point + IP assignment)
- Configured IP pool for GP clients
- Created security policy for outside→in GlobalProtect traffic (apps/services required)

Troubleshooting note:
- Auth failures were validated in the Palo Alto CLI using:
  - `tail follow yes mp-log authd.log`
- Root cause was Bind DN formatting/credentials; once corrected, authentication succeeded

## Key troubleshooting highlights (short)
- GUI not loading: host PC had no IP in the firewall’s management subnet
- Internal ping issues: ARP worked but ping failed due to management-profile misconfiguration
- URL filtering “not working”: policy logic was correct but URL filtering required licensing/content activation
- GlobalProtect auth failed: Bind DN issue confirmed via authd.log; corrected after verifying the account format

## Evidence to capture (optional)
- Policy hit counts for:
  - DC Windows Update allow rule
  - DC general internet deny rule
  - GlobalProtect portal/gateway allow rule
- URL filtering logs showing category matches and blocks
- GlobalProtect logs (successful auth, IP assignment from pool)
- Screenshot of:
  - URL category + URL filtering profile
  - Portal + Gateway config (auth profile + cert)
  - Tunnel interface + IP pool assignment

## Improvements (next fast upgrades)
1) Move LDAP to LDAPS (certificate on DC + Palo Alto LDAPS) for encrypted directory binds
2) Add Security Profiles to outbound rules (Anti-Spyware, Vulnerability, Antivirus) and verify threat logs
3) Build a cleaner zone segmentation model:
   - Separate DC/server zone from user zone (subinterfaces/VLANs)
4) Add User-ID mappings and write one policy using user/group-based access (not just IP-based)
5) Add log forwarding (syslog/SIEM) and build a “visibility” story (blocked URL + threat + GP auth events)

## Notes
This is a lab build designed to demonstrate practical NGFW configuration, identity integration, and troubleshooting methodology. Production environments would add HA, Panorama/central mgmt, and a hardened PKI approach.
