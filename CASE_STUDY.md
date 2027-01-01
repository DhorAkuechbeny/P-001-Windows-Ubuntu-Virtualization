# P-001 | Troubleshooting a Windows 11 VM on BCIT Wi-Fi

*Dhor Akuechbeny · [Windows 11 and Ubuntu in VirtualBox](README.md) · October 2026*

The first clue was the IPv4 address. Windows had assigned itself an address starting with `169.254`. I ran `ipconfig /renew` to request a lease from DHCP, but the command timed out.

I had two things to sort out. I needed internet access to finish the Windows updates, and I wanted to find out whether I could get bridged networking to work on this VM.

## What I changed

I was running Oracle VirtualBox on my Windows laptop. In the Windows 11 VM, I'd set Adapter 1 to **Bridged Adapter** and selected my laptop's MediaTek Wi-Fi adapter.

I left the laptop on BCIT Wi-Fi and changed the VM to **NAT**. Windows connected. That took care of the first problem. I still wanted to try bridged mode on another network.

I connected the laptop to my phone's hotspot and switched Adapter 1 back to **Bridged Adapter**. This time, Windows received an IPv4 address and a default gateway. I ran this command in PowerShell.

```powershell
ping -4 -n 4 google.ca
```

All four replies came back. The round-trip times ranged from 72 to 104 ms, with an average of 85 ms.

![Windows PowerShell showing four packets sent, four received and none lost](assets/windows_ping_redacted_crop.png)

The hotspot test answered one of my questions. The same Windows VM could get a DHCP lease in bridged mode. I still couldn't tell why the lease request timed out on BCIT Wi-Fi.

For the updates, I went back to BCIT Wi-Fi and used NAT. After restarting the VM, I opened Windows Update and checked that it said “You’re up to date.”

## What I saw in Wireshark

I opened Wireshark 4.6.9 in the Windows VM, started a capture on Ethernet and applied the `icmp` display filter.

For each ping, I could see two packets. Packet 456 was an Echo Request and 457 was an Echo Reply. That pattern continued through packet 463, giving me four requests and four replies.

![Wireshark packets 456 to 463 showing four alternating ICMP Echo Requests and Replies](assets/wireshark_icmp_sanitized.png)

## How I set up the two VMs

| Guest | VirtualBox settings |
| --- | --- |
| Windows 11 Pro | 6 GB RAM, 2 virtual CPUs, EFI enabled, 80 GB dynamically allocated VDI |
| Ubuntu 26.04 LTS | 60 GB virtual disk, Adapter 1 in bridged mode |

On Ubuntu, I updated the package list, upgraded the installed packages and tested IPv4 connectivity from the terminal.

```bash
sudo apt update
sudo apt upgrade
ping -4 -c 4 google.ca
```

I received four replies with 0% packet loss. My October report doesn't say which network I used for that test, so I can't use it to compare Ubuntu and Windows on BCIT Wi-Fi.

I recorded Ubuntu 26.04 LTS in October. When I checked a running Ubuntu VM with `cat /etc/os-release` on November 2, 2026, it showed 26.04.1 LTS. I didn't record the exact point release during the lab.

## How I checked the snapshots

I used Chrome and Wireshark to tell the two snapshots apart. On Windows, I saved **Windows - Before Application Installation**, installed both programs and opened them. After capturing traffic, I saved **Windows - After Application Installation**.

After I restored the first snapshot, both programs were gone. Searching for Chrome brought up web results. I then restored the second snapshot, found both programs in the Start menu and opened them again.

![Chrome search results after the first restore and both applications in the Start menu after the second restore](assets/windows_snapshots_comparison.png)

On Ubuntu, I also verified the installed packages and checked for both applications after each restore.

## What I'd check next time

If I ran into the same timeout again, I'd start a capture inside the Windows VM **before** running `ipconfig /renew`. I'd look for the DHCP request leaving the VM and check whether a reply came back. Then I'd repeat the test on the hotspot and compare the two captures.

My ICMP screenshot shows what happened once Windows was online. A capture during the timeout would help me work out where the DHCP exchange stopped.

---

Based on my BCIT lab report, *Basic VM Creation - Resubmission*, dated October 19, 2026. I kept the original report, packet capture and demo video private. The screenshots here are cropped or masked for the portfolio.

[Back to the project overview](README.md)
