# Ticket 3 — Fixing the Network on the Windows VM

**Authors:** Arsen Yermakanov, Ashkeyev Kazhymurat (CYB-5) · 15.12.2026  
The Linux part was skipped — per the instructor, only the Windows part is done.

---

## 1. What was asked

> **From:** Madina S. (Accounts) · **Subject:** internet not working on the new machines  
> *"The intern cannot open the shared folder and says the internet is broken. I checked on my machine and everything is fine. Both new computers have the problem. It was working on Friday. Please fix today, we have reporting."*

---

## 2. What was actually needed

* **What the message tells us:** Since Madina's machine works fine, the office network itself is working and the issue is isolated to the new machines. Since it worked on Friday, a recent configuration change broke connectivity.
* **Where the request was wrong:** The intern stated that *"the internet is broken"*, whereas the actual issue was local network configuration on the guest VM (DHCP was disabled on the adapter). Also, the *"shared folder"* in the ticket represents general network reachability and name resolution rather than a file share permission issue.
* **What was left out:** The message did not specify which machines/hostnames were affected, their operating systems, exact error messages, or what was changed since Friday.
* **What was assumed:** Based on the ticket context and lab setup, we assumed the network fault was inside the Windows guest OS configuration (rather than the UTM hypervisor settings) and that restoring DHCP via the command line would restore network access.

---

## 3. What I did

### Problem
The Windows VM (UTM) has no network: `ping 8.8.8.8` returns `"transmit failed. General failure"`.

### Step 1. Check the IP address
`ipconfig` — the Ethernet adapter has the address `169.254.114.117` and no IPv4 gateway. Windows assigns a `169.254.x.x` address by itself when it fails to get an IP from DHCP.

![Step 1](step1.png)

### Step 2. Find the cause
`ipconfig -renew` failed (`"The operation failed as no adapter is in the state permissible for this operation."`). `netsh interface ip show config` showed the cause: the Ethernet adapter has `DHCP enabled: No`.

![Step 2](step2.png)

### Step 3. Enable DHCP

```cmd
netsh interface ip set address ethernet dhcp
netsh interface ip set dns ethernet dhcp
```

Both commands completed without errors. (Using `netsh` in PowerShell/CMD made the root cause clear immediately by showing `DHCP enabled: No` and allowed changing the persistent adapter configuration from the CLI).

![Step 3](step3.png)

### Step 4. Check the new IP address
`ipconfig` — now IPv4 is `192.168.64.4`, subnet mask `255.255.255.0`, gateway `192.168.64.1`. (During verification on this step, `ping 8888` and `ping googlecom` were typed without dots, resolving `8888` to `0.0.34.184` and failing to resolve `googlecom`).

![Step 4](step4.png)

### Step 5. Check the internet connection
`ping 134744072` (this is `8.8.8.8` written as a single number) — replies came back from `8.8.8.8`, the network works.

![Step 5](step5.png)

### Decisions & Trade-offs
We chose to re-enable DHCP via `netsh` rather than assigning a static IP address (`192.168.64.4` with gateway `192.168.64.1`) or using the Windows GUI. While a static IP would also restore connectivity, DHCP avoids manual IP conflict management in the UTM network and follows the command-line-only requirement.

### Result
DHCP was disabled on the network adapter, so Windows could not get an IP address. After enabling DHCP for both the address and DNS, the VM got an IP and can reach the internet.

---

## 4. Evidence

* `step1.png` — Proves via `ipconfig` that the `Ethernet` adapter had an autoconfiguration IPv4 address (`169.254.114.117`) and no IPv4 default gateway.
* `step2.png` — Proves why `ipconfig -renew` failed and shows `DHCP enabled: No` for the `Ethernet` interface in `netsh interface ip show config`.
* `step3.png` — Proves that `netsh interface ip set address ethernet dhcp` and `netsh interface ip set dns ethernet dhcp` completed without errors.
* `step4.png` — Proves via `ipconfig` that DHCP assigned IPv4 `192.168.64.4`, subnet mask `255.255.255.0`, and gateway `192.168.64.1` (and shows the typo attempts `ping 8888` and `ping googlecom`).
* `step5.png` — Proves internet reachability via ICMP replies from `8.8.8.8` when running `ping 134744072`.

---

## 5. What I would do differently

* **Check adapter configuration before renewing DHCP:** Running `ipconfig -renew` failed because DHCP was disabled on the interface. Next time, I would run `netsh interface ip show config` (or `ipconfig /all`) right after seeing a `169.254.x.x` address before trying to renew the lease.
* **Verify ping syntax and save raw text outputs:** Double-check dots in target addresses (`8.8.8.8` and `google.com` instead of `8888` and `googlecom`), redirect command outputs into `.txt` files in `evidence/`, and explicitly log a post-reboot connectivity test.