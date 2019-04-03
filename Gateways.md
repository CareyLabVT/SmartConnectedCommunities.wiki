## Wakeup from Power-off State by RTC Alarm

### Using Bios Settings

Bios > Advanced > S5 RTC Wake Settings > Wake system from S5 > Fixed Time

### Using Linux Kernel Feature

```
sudo rtcwake -m mem -s 30 #Wake up from Standby in 30 Seconds
sudo rtcwake -m off -s 30 #Wake up from Shutdown in 30 Seconds
sudo rtcwake -m mem --date 09:00 #Wake up from Shutdown at 9:00 AM
```

[Reference](https://www.maketecheasier.com/alarm-automatically-power-on-linux/)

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

## Git Push Just the Current Branch to a Branch of the Same Name


```
git config --global push.default current
```

## Git Push Using SSH Key

```
git remote set-url origin git@github.com:CareyLabVT/SCCData.git
```

## Additional Packages
- [teamviewer-iot-agent](https://teamviewer-iot.com/)
- [usb_modeswitch](http://www.draisberghof.de/usb_modeswitch/)