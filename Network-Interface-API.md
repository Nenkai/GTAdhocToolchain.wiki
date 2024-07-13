# Network Interface API

[< MNetworkInterface Reference Class >](https://nenkai.github.io/GTAdhocAPI/html/classpdistd_1_1_m_network_interface.html)

## Get Connected to Internet

```c
if (pdistd::MNetworkInterface::isUp())
{
    // ...
}
```

## Get MAC Address
```c
var mac = pdistd::MNetworkInterface::getMacAddress();
```

## Get Local IP Address
```c
var ip = pdistd::MNetworkInterface::getIpAddress();
```

## Get NAT Info
```c
var nat_info = pdistd::MNetworkInterface::getNatInfo();

/* 
nat_info contains:
- "address" - (String)
- "nat" - (Int)
- "stun" - (Int)
- "upnp" - (Int)
*/
```

## Get Proxy
```c
var proxy = pdistd::MNetworkInterface::getProxy();
/*
Array with elements:
[0] Enabled (Bool)
[1] Server (String)
[2] Port (Int)
*/
```

## Is Wi-fi
```c
var wireless = pdistd::MNetworkInterface::isDeviceWireless();
```
