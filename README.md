# pfSense Software-Based Firewall — Home Lab Implementation

Implementation and testing of a software-based **pfSense** firewall deployed on **VMware Workstation** alongside an **Ubuntu** client VM. The lab demonstrates network segmentation, default gateway routing through pfSense, remote syslog forwarding, DNS-based website blocking, GeoIP country blocking with **pfBlockerNG**, and role-based administrator privilege restrictions.

---

## Team Members (Roll Numbers)

- `22BSCYS002`
- `22BSCYS017`
- `22BSCYS049`
- `22BSCYS050`

---

## Project Agenda

- Implement a software-based firewall (**pfSense 2.7.2-RELEASE** on VMware)
- Configure and test firewall rules in a home lab environment
- Block traffic from/to specific countries/regions using **pfBlockerNG** + **MaxMind GeoLite2**
- Restrict users from accessing specific websites via **DNS Resolver Domain Overrides**
- Configure role-based **Administrator Privileges** for non-admin users

---

## Lab Architecture & IP Addressing

| Device / Network | Interface | IP / Subnet | Mode / Role |
| :--- | :--- | :--- | :--- |
| **VMnet0** | — | Bridged (Auto) | External / WAN network |
| **VMnet8** | — | `192.168.33.0/24` (`255.255.255.0`) | Host-only internal LAN |
| **pfSense** | `em0` (WAN) | `192.168.10.31/24` (DHCP) | VMnet0 (Bridged) |
| **pfSense** | `em1` (LAN) | `192.168.33.130/24` | VMnet8 (Host-only) — Default Gateway & DNS |
| **Ubuntu** | `ens33` | `192.168.33.131/24` | VMnet8 (Host-only), Gateway `192.168.33.130` |
| **Ubuntu** | `ens38` | `192.168.10.32/24` | VMnet0 (Bridged) |

---

## Key Configuration Steps

### 1. VMware Virtual Network & Adapter Setup
- Configure **VMnet0** as **Bridged (Automatic)**.
- Configure **VMnet8** as **Host-only** with subnet `192.168.33.0` and mask `255.255.255.0`.
- Attach both **VMnet0** and **VMnet8** adapters to both the **pfSense** and **Ubuntu** VMs.
- Reboot pfSense and confirm WebGUI access from Ubuntu at `https://192.168.33.130`.

### 2. Route Ubuntu Traffic Through pfSense
See [`configs/ubuntu-01-netcfg.yaml`](configs/ubuntu-01-netcfg.yaml) for the Netplan configuration pointing Ubuntu's default gateway and DNS nameserver to `192.168.33.130`.

```bash
sudo netplan apply
ip route
```

### 3. Enable FreeBSD Package Repositories & Remote Syslog
- SSH into pfSense (`ssh admin@192.168.33.130`), open **Option 8 (Shell)**, and navigate to `/usr/local/etc/pkg/repos/`.
- Set `FreeBSD: { enabled: yes }` in both `pfSense.conf` and `FreeBSD.conf` (see [`configs/freebsd-repos.conf`](configs/freebsd-repos.conf)).
- Run `pkg update -f`.
- In the WebGUI, go to **Status > System Logs > Settings**, enable **Remote Logging**, set Remote Log Server to the target syslog/Wazuh IP, select **Everything**, and click **Save**.

### 4. Block Specific Websites (DNS Resolver)
- Log in to the pfSense WebGUI (`admin` / `pfsense` — change default password in production).
- Go to **Services > DNS Resolver > Domain Overrides**.
- Add the domain to block (e.g., `facebook.com`), **Save**, and **Apply Changes**.
- Verify in an incognito browser window (`Server Not Found`).

### 5. Block Specific Countries / Regions (GeoIP with pfBlockerNG)
- Install **`pfBlockerNG-devel`** via **System > Package Manager > Available Packages**.
- Enable it under **Firewall > pfBlockerNG > General** and save.
- Under **Firewall > pfBlockerNG > IP**, add your **MaxMind Account ID** and **License Key**, then save.
- Run **Firewall > pfBlockerNG > Update** → **Force: Reload** → **All** → **Run**.
- Under **Firewall > pfBlockerNG > IP > GeoIP**, edit the target region (e.g., **Asia**), select country/countries (e.g., `Pakistan` for lab testing), set **List Action** to **Deny Both**, enable logging, save, and force reload again.
- Verified by attempting to reach a public DNS server IP from the blocked region (`58.65.201.46`) — connection blocked (`Unable to connect`).

### 6. Administrator Privileges Rule (RBAC)
- Go to **System > User Manager > Users** and create a non-admin user.
- Go to **System > User Manager > Groups**, create a group (e.g., `Guests`), and move the new user into **Members**.
- Under **Assigned Privileges**, grant only **`WebCfg - Status: Logs: Firewall`**.
- Log out of `admin` and log in as the new user to verify restricted access (only Firewall Logs are accessible).

---

## Repository Structure

```text
pfsense-firewall-home-lab/
├── README.md
├── .gitignore
├── configs/
│   ├── ubuntu-01-netcfg.yaml
│   └── freebsd-repos.conf
├── docs/
│   └── .gitkeep           # Place NS Project.docx here
└── outputs/
    └── screenshots/
        └── .gitkeep       # Place VMware, pfSense, GeoIP, and RBAC screenshots here
```
