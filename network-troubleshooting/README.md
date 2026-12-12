# Network Troubleshooting Lab

## Objective
Practice diagnosing and fixing common network problems on a Windows 11 client in a small Active Directory environment. I broke the network on purpose, diagnosed each fault with built-in Windows tools (`ipconfig`, `ping`, `nslookup`, `tracert`), and fixed it. Each scenario is written like a helpdesk ticket: Problem, Troubleshooting, Resolution.

## Environment
- Windows Server 2022 domain controller and DNS server (DL-DC-01, domain dltech.com, static IP 10.0.2.3)
- Windows 11 client (Desktop-01, domain-joined, IP from DHCP)
- VirtualBox NAT Network: subnet 10.0.2.0/24, gateway 10.0.2.1, DHCP provided by VirtualBox
- The domain controller resolves internal names itself and forwards external lookups (for example google.com) to 8.8.8.8

## Setup
Before breaking anything, I took a VirtualBox snapshot of the client and saved a baseline `ipconfig /all`. After every scenario I restored the client to this baseline: IP address obtained automatically (DHCP), default gateway 10.0.2.1, and DNS server 10.0.2.3 only.

![Baseline ipconfig /all on the Windows 11 client showing DHCP enabled, gateway 10.0.2.1 and DNS 10.0.2.3](images/00-baseline-ipconfig-all.png)

## Scenarios Practiced

### Scenario 1: "My network is gone" (cable unplugged)
- **Problem:** The user has no network connection at all.
- **Troubleshooting:** Checked the physical layer first. `ipconfig` reported *Media disconnected*, which means the adapter has no link. In VirtualBox I had unchecked "Connect Network Adapter" to simulate an unplugged cable.
- **Resolution:** Reconnected the adapter. `ipconfig` showed a valid IP address again.

![VirtualBox Devices > Network menu with Connect Network Adapter unchecked](images/s1-01-virtualbox-network-adapter-unchecked.png)

![ipconfig showing Media disconnected](images/s1-02-ipconfig-media-disconnected.png)

![Adapter reconnected and ipconfig showing the IP address restored](images/s1-03-adapter-reconnected-ipconfig-ip-restored.png)

### Scenario 2: "Limited connectivity" (APIPA / DHCP failure)
- **Problem:** The PC is connected but has no working network access.
- **Troubleshooting:** I moved the adapter to a VirtualBox Internal Network (no DHCP server), then ran `ipconfig /release` and `ipconfig /renew`. `ipconfig` showed a 169.254.x.x address. That is an APIPA (automatic private) address, which Windows assigns when it can't get an address from a DHCP server.
- **Resolution:** Switched the adapter back to the NAT Network and ran `ipconfig /renew`. The client received a normal 10.0.2.x address again.

![VirtualBox network settings attached to Internal Network](images/s2-01-virtualbox-settings-internal-network.png)

![ipconfig showing a 169.254.x.x APIPA address](images/s2-02-ipconfig-apipa-169-254.png)

![VirtualBox network settings attached to NAT Network again](images/s2-03-virtualbox-settings-nat-network-restored.png)

![ipconfig showing a normal 10.0.2.x address after renewing](images/s2-04-ipconfig-normal-10-0-2-x-restored.png)

### Scenario 3: "No internet" (wrong default gateway)
- **Problem:** The user can't reach anything outside the local network.
- **Troubleshooting:** I set a static IP (10.0.2.5, mask 255.255.255.0, DNS 10.0.2.3) with a wrong default gateway (10.0.2.254), as shown in the IPv4 properties. I compared a ping to the domain controller (same subnet) with a ping to 8.8.8.8 (outside the subnet). Traffic to the local subnet doesn't need the gateway, but anything outside it does, so 8.8.8.8 failed.
- **Resolution:** Corrected the gateway to 10.0.2.1. `ping 8.8.8.8` succeeded. Then I switched the adapter back to DHCP.

![IPv4 properties with the wrong default gateway 10.0.2.254](images/s3-01-ipv4-properties-wrong-gateway.png)

![ping to the domain controller compared with ping to 8.8.8.8](images/s3-03-ping-dc-vs-ping-8-8-8-8.png)

![IPv4 properties with the gateway corrected to 10.0.2.1](images/s3-04-ipv4-properties-gateway-corrected.png)

![ping 8.8.8.8 succeeding after the fix](images/s3-05-ping-8-8-8-8-success.png)

### Scenario 4: "The internet is down, but..." (DNS failure)
- **Problem:** Websites won't open, but the PC seems connected.
- **Troubleshooting:** I set the DNS server to a non-existent address (10.0.2.99). `ping 8.8.8.8` worked, so the connection and gateway were fine, but `ping google.com` failed and `nslookup google.com` timed out. Working by IP but failing by name points to DNS.
- **Resolution:** Set DNS back to 10.0.2.3, ran `ipconfig /flushdns`, and `ping google.com` worked again.

![IPv4 properties with the wrong DNS server 10.0.2.99](images/s4-01-ipv4-properties-wrong-dns-10-0-2-99.png)

![ping 8.8.8.8 working while ping google.com fails](images/s4-02-ping-8-8-8-8-works-ping-google-fails.png)

![nslookup google.com timing out](images/s4-03-nslookup-google-timeout.png)

![IPv4 properties with DNS restored to 10.0.2.3](images/s4-04-ipv4-properties-dns-restored.png)

![ping google.com succeeding after the fix](images/s4-05-ping-google-success.png)

### Scenario 5: "I can't reach the domain" (wrong DNS on a domain client)
- **Problem:** The internet works, but the PC can't find the company domain or the domain controller.
- **Troubleshooting:** I set the client's DNS to the public server 8.8.8.8 only. `ping google.com` still worked, but `nslookup dltech.com` and `ping DL-DC-01.dltech.com` failed, because public DNS doesn't know about the internal domain. I used the full name DL-DC-01.dltech.com for the test because the short name can still resolve through NetBIOS on the same subnet and hide the problem.
- **Resolution:** Set DNS back to the domain controller (10.0.2.3) and ran `ipconfig /flushdns`. Both lookups worked again.

![IPv4 properties with DNS set to 8.8.8.8 only](images/s5-01-ipv4-properties-dns-8-8-8-8-only.png)

![ping google.com still working with public DNS](images/s5-02-ping-google-works.png)

![nslookup dltech.com and ping DL-DC-01.dltech.com failing](images/s5-03-nslookup-dltech-and-ping-dc-fail.png)

![IPv4 properties with DNS restored to 10.0.2.3](images/s5-04-ipv4-properties-dns-restored.png)

![nslookup dltech.com and ping DL-DC-01.dltech.com succeeding](images/s5-05-nslookup-dltech-and-ping-dc-success.png)

### Scenario 6: "The server moved" (stale DNS cache)
- **Problem:** After an admin changed a DNS record, one PC still goes to the old address.
- **Troubleshooting:** On the domain controller I created a DNS host (A) record, `fileserver`, pointing to 10.0.2.50. The client resolved it and cached the answer. I then changed the record to 10.0.2.60. On the client, `ping fileserver` still resolved to 10.0.2.50, and the DNS client cache held the old entry (with a remaining time to live of about 55 minutes). `nslookup fileserver` asks the DNS server directly, so it returned the new address, 10.0.2.60.
- **Resolution:** Ran `ipconfig /flushdns`. `ping fileserver` then resolved to 10.0.2.60. I deleted the test record afterwards.
- **Note:** Both addresses are placeholders with no machine behind them, so the pings show "Destination host unreachable" from my own PC. The point of the test is the IP address the name resolves to, shown on the first line.

![DNS Manager on the domain controller with fileserver pointing to 10.0.2.50](images/s6-01-dc-dns-manager-fileserver-10-0-2-50.png)

![Client ping fileserver resolving to 10.0.2.50](images/s6-02-client-ping-fileserver-resolves-10-0-2-50.png)

![DNS Manager with the fileserver record changed to 10.0.2.60](images/s6-03-dc-dns-manager-fileserver-changed-10-0-2-60.png)

![Client DNS cache still holding fileserver at 10.0.2.50](images/s6-04-client-dns-cache-still-10-0-2-50.png)

![nslookup fileserver returning the new address 10.0.2.60](images/s6-05-client-nslookup-fileserver-10-0-2-60.png)

![ipconfig /flushdns followed by ping fileserver resolving to 10.0.2.60](images/s6-06-client-flushdns-ping-fileserver-10-0-2-60.png)

### Scenario 7: "The internet is slow" (tracert)
- **Problem:** A user reports slow internet and I need to see where along the path the delay is.
- **Troubleshooting:** Ran `tracert 8.8.8.8`. From inside the VM it shows a single hop, because VirtualBox's NAT acts as a built-in router and hides the routers between the VM and the internet. To see a realistic path, I ran the same command from my host machine, which showed 8 hops. Hop 1 is my default gateway (confirmed with `ipconfig`), hop 2 is another router with a private address further upstream (likely on my ISP's side), hop 3 is my ISP's public network, hop 4 timed out, hops 5 to 7 are Google's network, and hop 8 is the destination. Latency rose gradually, from about 5 ms at the first hop, to about 10 ms at the ISP, to about 25 to 31 ms near Google, with no sudden jumps.
- **Resolution:** No fault found. The path was healthy and reached the destination. The timeout at hop 4 is normal, since many routers don't answer these probes, and the trace completed. On a real ticket, a sharp jump in latency, or a trace that stops responding and never completes, would show where the problem starts.
- **Note:** I ran the full-path trace from the host machine only because the VM can't show the intermediate hops. Public addresses beyond my own network are blurred.

![tracert from the VM showing a single hop because of VirtualBox NAT](images/s7-01-vm-tracert-one-hop.png)

![tracert from the host machine showing the full path to 8.8.8.8](images/s7-02-host-tracert-full-path.png)

### Scenario 8: "One website goes to the wrong place" (hosts file)
- **Problem:** One website fails or goes to the wrong place, while everything else works.
- **Troubleshooting:** I added the line `10.0.2.99 google.com` to `C:\Windows\System32\drivers\etc\hosts` (Notepad opened as administrator) and ran `ipconfig /flushdns`. `nslookup google.com` still returned Google's real address, because it asks the DNS server directly, but `ping google.com` went to 10.0.2.99. Windows checks the hosts file before it asks DNS, so a leftover or malicious entry can override the real address. The mismatch between `nslookup` and `ping` is the clue.
- **Resolution:** Removed the line, saved the file, and ran `ipconfig /flushdns`. `ping google.com` reached the real address again.

![hosts file with the added line 10.0.2.99 google.com](images/s8-01-hosts-file-line-added.png)

![nslookup returning the real IP while ping goes to 10.0.2.99](images/s8-02-nslookup-vs-ping-different-ips.png)

![hosts file with the line removed](images/s8-03-hosts-file-line-removed.png)

![ping google.com succeeding after the fix](images/s8-04-ping-google-success.png)

## Key Takeaways
- Troubleshoot in order: link (is the adapter connected), IP address (DHCP or APIPA), gateway, then DNS.
- Working by IP but failing by name points to DNS. Working to the local subnet but failing outside it points to the gateway.
- On a domain, clients should use the domain controller as their DNS server. Public DNS can't resolve internal names.
- DNS answers are cached on the client. `ipconfig /flushdns` clears the cache, and `nslookup` shows what the DNS server currently says.
- The hosts file overrides DNS. If `nslookup` and `ping` disagree, check it.
- `tracert` shows where along the path a delay or failure starts, but a virtual NAT can hide the hops.
