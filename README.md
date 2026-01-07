# WiFi Deauthentication Tool (Repost)

**Repost notice:**
This repository is a repost of an earlier version that was removed. No new malicious intent is added here. The project is shared again for educational, testing, and defensive purposes only.

## Overview

This tool performs a WiFi deauthentication–based denial-of-service test that can temporarily disconnect devices from a target wireless access point.

* The WiFi password is not required
* Tested on Kali NetHunter
* Intended for learning, research, and security testing only

This project is meant to help understand how deauthentication attacks work so network owners can better defend against them.

## Important notes about dual-band networks

Some access points operate on both **2.4 GHz** and **5 GHz** using the same SSID and BSSID.
In those cases, affecting the entire network may require operating on both bands at the same time using separate interfaces.

| Band    | Channel range |
| ------- | ------------- |
| 2.4 GHz | 1–14          |
| 5 GHz   | 35–165        |

## How it works (high level)

The program scans supported WiFi channels and listens to `802.11` traffic to identify nearby access points.

Once a target access point is selected, the tool:

1. Sends spoofed deauthentication frames to the broadcast MAC address
2. Listens for connected clients and sends deauthentication frames directly to them as well

This demonstrates how unprotected management frames can be abused on poorly secured networks.

Further improvements are planned to improve compatibility and detection across different network setups.

## Usage

### Install system-wide

```bash
git clone https://github.com/zyphcore/Wifi-Deauth-Attack.git
cd wifi-deauth
sudo pip3 install .
sudo wifi-deauth -i <iface>
```

### Run without installing

```bash
git clone https://github.com/zyphcore/Wifi-Deauth-Attack.git
cd wifi-deauth
sudo pip3 install -r requirements.txt
cd wifi_deauth
sudo python3 wifi_deauth.py -i <iface>
```

## Usage notes

* `<iface>` must support monitor mode and packet injection
* Initial channel scanning may take some time depending on adapter support
* Filtering by SSID, BSSID, or channel can significantly reduce scan time
* Automation options should only be used when you fully understand the environment

## Optional arguments

* `--deauth-all-channels`
* `--ssid <name>`
* `--bssid <addr>`
* `--autostart`
* `--channels <ch1,ch2>`
* `--clients <mac1,mac2>`
* `--debug`
* `--kill`
* `--skip-monitormode`

## Additional notes

* Targeting specific client MAC addresses is not recommended due to MAC randomization
* Interface names can be checked using `ifconfig`
* Supports both 2.4 GHz and 5 GHz networks

## Requirements

* Linux-based operating system
* Wireless adapter with monitor mode and packet injection support
* Python with Scapy installed

## Disclaimer

This project is provided **strictly for educational, research, and authorized security testing purposes**.

* **Only use this tool on networks you own or have explicit permission to test**
* **Do not use this tool to disrupt networks you do not control**
* **Do not use this tool for harassment, vandalism, or illegal activity**

You are solely responsible for how you use this software.
I take **no responsibility or liability** for misuse, damage, outages, or legal consequences resulting from the use of this project.

If you use this tool in the wrong way, that is **entirely on you**.

Distributed under the GNU License.
