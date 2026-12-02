# TAFE Cluster 4 Secure Network Lab

Sanitized portfolio summary of my TAFE NSW Diploma of Information Technology
Cluster 4 lab. The lab built a secure enterprise communication platform using
virtual machines, segmented networks, firewall rules, AAA, VPN access, secure
administration, MFA, backup, disaster recovery, and final validation.

This is a public-safe summary of the skills demonstrated in my private TAFE lab
work. It does not include assessment answers, raw screenshots, student ID,
credentials, shared secrets, real configuration backups, VM images, or private
lab exports.

## Lab Scenario

The private lab was built as an enterprise-style secure communication platform.
The environment used a firewall/router VM to separate staff, server, and DMZ
networks, then deployed communication and authentication services behind those
controls.

## Main Components

| Component | Portfolio-safe role |
|---|---|
| VirtualBox | Hypervisor used to run the isolated lab VMs |
| pfSense | Firewall, router, NAT, segmentation, and OpenVPN platform |
| Rocket.Chat | Internal communication server placed in a DMZ-style zone |
| FreeRADIUS | AAA service for authentication testing |
| Ubuntu Desktop | Staff/client endpoint for access and validation |
| OpenVPN | Remote-access VPN service managed through pfSense |
| SSH | Secure administrative access to Linux servers |
| TOTP/MFA | Additional login protection for communication access |

## Skills Demonstrated

- Designed a segmented virtual network with separate staff, server, and DMZ
  zones.
- Configured pfSense interfaces, firewall rules, NAT, and service access.
- Deployed and tested a Rocket.Chat communication server.
- Deployed FreeRADIUS and validated AAA authentication behavior.
- Configured OpenVPN remote-access services and supporting firewall rules.
- Hardened SSH administration for Linux service hosts.
- Enabled and validated MFA/TOTP behavior in the communication workflow.
- Verified service and firewall backup files and tested FreeRADIUS configuration
  recovery.
- Performed final validation of connectivity, service access, firewall blocking,
  authentication, VPN status, SSH access, and recovery evidence.

## Validation results

I recorded these results during the private TAFE lab. The
[sanitised topology](TOPOLOGY.md) shows the network zones in the exercise.

| Check | Observed result |
| --- | --- |
| Client and application access | Confirmed staff-client connectivity and access to Rocket.Chat. |
| Firewall isolation | Confirmed the intended pfSense rules allowed required access and blocked traffic between restricted zones. |
| Authentication and administration | Confirmed FreeRADIUS authentication, successful TOTP sign-in and SSH access from the authorised lab client. |
| VPN and recovery | Verified OpenVPN service status and backup files. Restored the FreeRADIUS configuration from backup and retested authentication. |

The exercise ran on a single VirtualBox host. The separate Python network
validation prototype used documentation-only inputs for its public demonstration.

### FreeRADIUS recovery check

After restoring the FreeRADIUS configuration from backup, I repeated the lab
authentication test. This cropped terminal output shows the server returning
`Access-Accept`.

![Cropped terminal output showing Received Access-Accept](evidence/freeradius-recovery-access-accept.png)

## What I Learned

This project connected multiple security-administration skills into one lab:
network segmentation, firewall rule design, secure service placement, identity
and access testing, VPN access, secure remote administration, backup planning,
disaster recovery, and professional validation reporting.
