# Ticket 3 — The intern cannot see the shared folder

**Authors:** Arsen Yermakanov, Ashkeyev Kazhymurat (CYB-5)  
**Date:** 15.12.2026  
**Scope note:** The Linux part was skipped — per the instructor, only the Windows VM (UTM) was diagnosed and fixed.

---

## 1. What was asked

> **From:** Madina S. (Accounts) · **Subject:** internet not working on the new machines  
> *"The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting."*

---

## 2. What was actually needed

* **What the message tells us:** Since Madina's machine works fine, the office network and internet connection itself are operational, isolating the fault to the two new machines. Because everything worked on Friday, a recent configuration change broke local network connectivity.
* **Where the request was wrong:** The intern reported that *"the internet is broken"* globally, whereas the issue was local network configuration on the specific guest VM (DHCP was disabled, preventing the machine from obtaining an IP address and gateway). Additionally, the ticket framed the problem around a *"shared folder"*, which in this environment stands for general network reachability and name resolution rather than an actual SMB file share issue.
* **What was left out:** The request omitted which specific machines/hostnames were affected, what OS they run, any exact error messages, and what changed since Friday.
* **What was assumed:** Based on the ticket context and lab scope, we assumed the network fault was injected inside the guest OS network configuration (rather than the UTM hypervisor settings) and that restoring DHCP for IP and DNS via CLI would restore full connectivity.

---

## 3. What I did

We worked on the Windows VM running in UTM using the command line (`CMD`).

1. **Checked IP configuration (`ipconfig`):** Observed that the `Ethernet` adapter had self-assigned an APIPA address (`169.254.114.117`) with no IPv4 default gateway, indicating a failure to reach or use DHCP. Initial connectivity check (`ping 8.8.8.8`) returned `"transmit failed. General failure"`.
2. **Identified the root cause (`ipconfig -renew` & `netsh interface ip show config`):** Attempting `ipconfig -renew` failed with `"no adapter is in the state permissible for this operation"`. Running `netsh interface ip show config` revealed the root cause: `DHCP enabled: No` on the `Ethernet` interface.
3. **Applied the fix via CLI:** Enabled DHCP for both IP addressing and DNS using:
   ```cmd
   netsh interface ip set address ethernet dhcp
   netsh interface ip set dns ethernet dhcp
   ```
   Both commands completed without errors. (Using `netsh` in CMD provided direct visibility into the adapter's DHCP state and allowed persistent configuration changes without relying on the GUI).
4. **Verified IP and connectivity:** Running `ipconfig` confirmed the adapter obtained IPv4 `192.168.64.4`, subnet mask `255.255.255.0`, and default gateway `192.168.64.1`. Running `ping 134744072` (decimal form of `8.8.8.8`) returned successful ICMP replies from `8.8.8.8`.

* **Decisions & Trade-offs:** We chose to re-enable DHCP via `netsh` rather than assigning a static IP address (e.g., manually setting `192.168.64.4` and gateway `192.168.64.1`) or configuring via the Windows GUI. While a static IP would also restore connectivity, DHCP avoids manual IP conflict management in the UTM virtual network and strictly adheres to the command-line-only requirement.

---

## 4. Evidence

* `step1.png` — Proves the initial broken state via `ipconfig`: the `Ethernet` adapter has APIPA address `169.254.114.117` and no default gateway.
* `step2.png` — Proves why `ipconfig -renew` failed (`"no adapter is in the state permissible for this operation"`) and shows `DHCP enabled: No` in `netsh interface ip show config`.
* `step3.png` — Proves that `netsh interface ip set address ethernet dhcp` and `netsh interface ip set dns ethernet dhcp` executed cleanly without errors.
* `step4.png` — Proves via `ipconfig` that DHCP assigned a valid IPv4 address (`192.168.64.4`), subnet mask (`255.255.255.0`), and default gateway (`192.168.64.1`).
* `step5.png` — Proves external internet reachability via successful replies from `8.8.8.8` when running `ping 134744072`.

---

## 5. What I would do differently

* **Avoid unnecessary commands:** Running `ipconfig -renew` before checking the interface configuration failed because DHCP was completely disabled. Next time, I would run `ipconfig /all` or `netsh interface ip show config` immediately after seeing a `169.254.x.x` address to verify whether DHCP is enabled before attempting a lease renewal.
* **Capture raw text outputs and post-reboot checks:** Save command outputs directly to `.txt` files in `evidence/` using redirection (e.g., `ipconfig /all > evidence\win-ipconfig-before.txt`) alongside screenshots, and explicitly record the post-reboot verification (`ping 8.8.8.8` and `ping google.com`) in the report.