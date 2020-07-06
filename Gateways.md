## Bios Update
[Source](http://www.fit-pc.com/wiki/index.php/Fitlet2:_BIOS_Update])

## Disable Automatic Update
[Source](https://linuxconfig.org/disable-automatic-updates-on-ubuntu-18-04-bionic-beaver-linux)

## Disable Unattended Upgrade
[source](https://www.ostechnix.com/how-to-disable-unattended-upgrades-on-ubuntu/)

## Set Linux Kernel on Hold from Upgrades
[Source](https://askubuntu.com/questions/938494/how-to-i-prevent-ubuntu-from-kernel-version-upgrade-and-notification)

## Wakeup from Power-off Using Linux Kernel Feature

```
sudo rtcwake -m mem -s 30 #Wake up from Standby in 30 Seconds
sudo rtcwake -m off -s 30 #Wake up from Shutdown in 30 Seconds
sudo rtcwake -m off --date 09:00 #Wake up from Shutdown at 9:00 AM
```

[Reference](https://www.maketecheasier.com/alarm-automatically-power-on-linux/)

## Watchdog Configuration

[Source](http://www.fit-pc.com/wiki/index.php/Linux_Mint:_Watchdog_configuration)

## Update the Time

```
sudo apt install ntpdate -y
sudo ntpdate -buv ntp.ubuntu.com
```

## Change Timezone to EST

```
sudo timedatectl set-timezone EST
```

## Install Vim

```
sudo apt install vim -y
```

## Auto-mount Harddrive at System Startup

```
sudo mkdir /data
sudo chown scc:scc /data
sudo mount /dev/sda1 /data
sudo cp /etc/fstab /etc/fstab.old
echo "/dev/sda1 /data auto nosuid,nodev,nofail,x-gvfs-show 0 0" | sudo tee -a /etc/fstab
```

## Python 2

```
sudo apt install python-minimal -y
```

## IPOP VPN Service

```
sudo vim /etc/systemd/system/ipopTincan.service
```
```
[Unit]
Description=IPOP Tincan service
After=network.target

[Service]
ExecStart=/home/scc/applications/ipopbin/ipop-tincan

[Install]
WantedBy=multi-user.target
```

```
sudo vim /etc/systemd/system/ipopController.service
```
```
[Unit]
Description=IPOP controller service
After=ipopTincan.service

[Service]
WorkingDirectory=/home/scc/applications/ipopbin
ExecStart=/usr/bin/python -m controller.Controller -c config/gvpn-config.json

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl enable ipopTincan ipopController
sudo systemctl start ipopTincan ipopController
```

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

Restart `vsftpd`:

```
sudo systemctl restart vsftpd.service
```

## Generate SSH Key

```
ssh-keygen -t rsa -b 4096 -C "your_email@domain.com"
```

Add SSH Public Key to Your GitHub Account: https://github.com/settings/keys

## Passwordless SSH Login to the Server

```
ssh-copy-id remote-user@remote-server-ip
```

## Git Push Using SSH Key

```
git remote set-url origin git@github.com:CareyLabVT/SCCData.git
```

## Git Push Just the Current Branch to a Branch of the Same Name

```
git config --global push.default current
```

## Enable Git LFS (Large File Storage)
[Git LFS](https://git-lfs.github.com/)

## Monitor Network Traffic

```
sudo apt install vnstat -y
```

Create a DB for the interface in the first run:

```
sudo vnstat -u -i [interface]
```

Get the Statistics:
```
vnstat -i [interface]
```

## System Monitoring
"atop, An advanced interactive monitor for Linux-systems"

```
sudo apt install atop -y
```

## Additional Packages
- [teamviewer-iot-agent](https://teamviewer-iot.com/)
- [usb_modeswitch](http://www.draisberghof.de/usb_modeswitch/)

## Best Practices

- The USB modems are plug and play and don't need any configuration to work. Trying to configure them may result in unstable connections.
- The gateway may not recognize the SD card after insertion. In that case, removing and reinserting that should fix the issue.