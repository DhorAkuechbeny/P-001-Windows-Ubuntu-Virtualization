# P-001 | Windows 11 and Ubuntu in VirtualBox

*Dhor Akuechbeny · BCIT Technology Support Professional · October 2026*

## Problem

I needed to get my Windows 11 VM online for updates. On BCIT Wi-Fi, Windows gave itself a `169.254.x.x` address. When I ran `ipconfig /renew`, the request timed out.

## Diagnosis

I tested the same VM three ways. First I changed the VirtualBox adapter mode and kept the laptop on campus Wi-Fi. Then I switched back to bridged mode and connected the laptop to my phone's hotspot.

| Connection | Result |
| --- | --- |
| Bridged on BCIT Wi-Fi | No DHCP lease |
| NAT on BCIT Wi-Fi | Windows connected and downloaded updates |
| Bridged on my hotspot | Windows received an IPv4 address and a default gateway |

The hotspot test showed that bridged mode worked on the same VM. I couldn't confirm why the original DHCP request failed on campus.

## Fix

I used NAT to finish the Windows updates on campus. When I needed a working bridged connection, I used the hotspot.

## Verification

After restarting, I checked that Windows Update said “You’re up to date.” On the hotspot, all four pings to `google.ca` came back. My separate Ubuntu test also returned four replies.

![Working VirtualBox connections for Windows and Ubuntu](assets/lab_architecture_summary.png)

I also checked the ICMP requests and replies in Wireshark and restored snapshots on both VMs to see whether Chrome and Wireshark were present.

[Full case study](CASE_STUDY.md) · [Wireshark screenshot](CASE_STUDY.md#what-i-saw-in-wireshark) · [Snapshot comparison](CASE_STUDY.md#how-i-checked-the-snapshots)
