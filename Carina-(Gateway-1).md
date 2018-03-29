# Hardware
[Fitlet2](https://fit-iot.com/web/products/fitlet2/)

**Dimensions:** 112mm * 84mm * 25mm (4.4" * 3.3" * 1")

## Hardware Specifications

**CPU:** Celeron J3455 [CJ3455]

**RAM:** 2 GB [D2]

**Storage:** M.2 SATA 32 GB [M32S]

**FACET-Card:** FC-PCI M.2 E-Key + mini-PCIe [FPCI]

**WiFi:** 802.11ac + BT (Intel 8260AC) [WI8260]

**mini PCIe modem:** Cellular antenna [J0]

**Top cover:** Industrial top-cover [HTI]

**Temperature range:** Extended temperature range -20°C to 70°C [TE]

**DC input:** Standard DC input range 7V - 20V

# Software

## Operating System

Ubuntu 16.04 LTS Desktop (64-bit)

**OS Kernel:** 4.13.0-37-generic

## SSH

```
sudo apt update && sudo apt install -y openssh-server
```

## Root FileSystem Protection

**Package:** overlayroot

**Version:** 0.27ubuntu1.5

## Software Watchdog Daemon

**Package:** watchdog

**Version:** 5.15

## 4G Modem

Install `wvdial`:
```
sudo apt update &&& sudo apt install -y wvdial
sudo vi /etc/wvdial.conf
```

`/etc/wvdial.conf` content:
```

[Dialer Defaults]
Init1 = ATZ
Init2 = ATQ0 V1 E1 S0=0 &C1 &D2 +FCLASS=0
Modem Type = Analog Modem
Baud = 9600
#New PPPD = yes
Modem = /dev/ttyUSB0
ISDN = 0
Phone = *99***3#
Password = "blank"
Username = "blank"
#Phone = *99# #This may work for some modems.
#Password = vzw #This may work for some modems.
#Username = <phonenumber>@vzw4g.com #This may work for some modems.
Stupid Mode = 1
```

Run wvdial:
```
sudo wvdial &
```
Network interface `ppp0` should be created and got IP. It won't show on the Network Manager.

Stop wvdial:
```
sudo killall wvdial
```

## Clone UF Git Repo

```
git clone ssh://scc@<server-ip>/home/scc/SmartConnectedCommunities/SCCRawDataUF.git
```

## GitHub

Clone GitHub Repo:

```
https://github.com/CareyLabVT/SCCRawData.git
```

Add SSH-key to the GitHub Account: https://github.com/settings/keys

```
git remote set-url origin git@github.com:CareyLabVT/SCCRawData.git
```

## Passwordless SSH Login to the Server

```
ssh-keygen -t rsa
ssh-copy-id remote-user@remote-server-ip
```

## Git Backup Script

```
vi git-backup.sh
```

```
#!/bin/bash

cd /home/vd/SCCRawData
git add .  
git commit -m "Latest Update"
git push

cd /home/vd/SCCRawDataUF
git add .  
git commit -m "Auto-commit $(date +"%D %T")"
git push
```

## Run Git Backup Script Periodically

```
crontab -e
```
Add to the end of the file (for every 6 hours):

```
0 */6 * * * /home/vd/Desktop/git-backup.sh
```

## Automount SSD Hard Drive on Startup

Run "Disks" utility on Ubuntu and select "Edit Mount Options" for the SSD drive.