## What is GPON Monitor
GPON Monitor is an ASP.NET Core web application intended for quick diagnostic of [Dasan Netowrks](http://www.dasannetworks.com) GPON OLTs and related ONTs. 

![Home Page screenshot]([[https://raw.githubusercontent.com/bartekkois/GPONMonitor/master/screenshot.jpg|alt=screenshot]])

## System requirements:
* .NET Core compatible server ([https://www.microsoft.com/net/core](https://www.microsoft.com/net/core)),
* Dasan Networks OLT running software version 6.xx or higher with configured SNMP service,
* routable connection between server and monitored OLT.


## Installation and configuration

* Install .NET Core enviroment:
```bash 
sudo apt-get install curl libunwind8 gettext
curl -sSL -o dotnet.tar.gz https://go.microsoft.com/fwlink/?LinkID=835021
sudo mkdir -p /opt/dotnet && sudo tar zxf dotnet.tar.gz -C /opt/dotnet
sudo ln -s /opt/dotnet/dotnet /usr/local/bin
```


* Install supervisor and nginx:
```bash
sudo apt-get install supervisor nginx
```


* Donwload, unpack the latest version od GPONMonitor form [https://github.com/bartekkois/GPONMonitor/releases](https://github.com/bartekkois/GPONMonitor/releases) and restore dependencies
```bash
curl -sSL -o dotnet.tar.gz https://github.com/bartekkois/GPONMonitor/releases/STH.tar.gz
sudo mkdir -p /var/www_net_core/gpon_monitor && sudo tar zxf STH.tar.gz -C /var/www_net_core/gpon_monitor
dotnet retore
```


* Configure monitored OLTs in GPONMonitor/devicesconfiguration.json (name and SNMP related variables sh shown below). 
```json
{
  "DevicesConfiguration": {
    "Devices": [
      {
        "Name": "GPON OLT A",
        "IpAddress": "10.1.1.21",
        "SnmpPort": "161",
        "SnmpVersion": "2",
        "SnmpCommunity": "public",
        "SnmpTimeout": 3000
      },
      {
        "Name": "GPON OLT B",
        "IpAddress": "10.1.1.11",
        "SnmpPort": "161",
        "SnmpVersion": "2",
        "SnmpCommunity": "public",
        "SnmpTimeout": 3000
      },
      {
        "Name": "GPON OLT C",
        "IpAddress": "10.2.1.11",
        "SnmpPort": "161",
        "SnmpVersion": "2",
        "SnmpCommunity": "public",
        "SnmpTimeout": 3000
      }
    ]
  }
} 
```


* Configure supervisor:
`TODO`


* Configure nginx:
`TODO`


## Usage

