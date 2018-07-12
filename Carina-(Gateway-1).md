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

```
sudo apt install overlayroot
```

## Software Watchdog Daemon

```
sudo apt update && sudo apt install watchdog
sudo systemctl enable watchdog
```

## Install Git

```
sudo apt install git
```

## Clone UF Git Repo

```
git clone ssh://scc@<server-ip>/home/scc/SmartConnectedCommunities/SCCDataUF.git
```

## GitHub

Clone GitHub Repo:

```
https://github.com/CareyLabVT/SCCData.git
```

Add SSH-key to the GitHub Account: https://github.com/settings/keys

```
git remote set-url origin git@github.com:CareyLabVT/SCCData.git
```

## Passwordless SSH Login to the Server

```
ssh-keygen -t rsa
ssh-copy-id remote-user@remote-server-ip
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

## Read from the CR3000 Datalogger

### Setup FTP Server

Install FTP Server:

```
sudo apt update && sudo apt install vsftpd
```

Change the Configurations:

```
sudo vi /etc/vsftpd.conf
```

Uncomment the following line:
```
write_enable=YES
```
Script to Upload to the Datalogger:

```
Public LoggerTemp, BattV
Public FTPResult
'Define Data Tables.
DataTable (FTPTest,1,-1) 'Set table size to -1 to autoallocate.
 DataInterval (0,15,Sec,10)
 Minimum (1,BattV,FP2,False,False)
 Sample (1,LoggerTemp,FP2)
EndTable
'Main Program
BeginProg
 Scan (1,Sec,0,0)
 PanelTemp (LoggerTemp,250)
 Battery (BattV)
 CallTable FTPTest
 NextScan
 SlowSequence
 Do
 Delay(1,10,Sec)
 'Create file named FTP_Tutorial_1.csv and append data to the file every 5 minutes
 FTPResult=FTPClient ("192.168.1.5", "user", "password", "FTPTest",
"/data/SCCData/CR3000.csv", 9, 0, 5, Min, -1008)
 Loop
EndProg
```

## TeamViewer
**ID:** 941 348 011

## TeamViewer IoT Agent

[Install-TeamViewer-IoT-Agent](https://community.teamviewer.com/t5/TeamViewer-IoT-Knowledge-Base/Install-TeamViewer-IoT-Agent/ta-p/17084)

## Manipulating the Routing Metrics

```
sudo apt install ifmetric
```

```
ifmetric INTERFACE [METRIC]
```

## Monitoring Network Traffic

```
sudo apt install vnstat
```
```
sudo vnstat -u -i [interface]
sudo vnstat -i [interface]
```