## Check Network Interfaces

```
ifconfig
```

## Check Internet Connectivity

```
ping 8.8.8.8
```

## Check Internet Connectivity Using a Specific Network Interface

```
ping -I <interface_name> 8.8.8.8
```

For instance:
```
ping -I enx0015ff025968 8.8.8.8
```

## Check IPOP VPN Connectivity

```
ping 192.168.10.1
```

## Check the IP Route Table

```
route
```

The network interface with the internet connection, not the datalogger interface, for instance `enx0015ff025968` should be at the top.

## Check Uptime

```
uptime
```