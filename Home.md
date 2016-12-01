## What is GPON Monitor
GPON Monitor is an ASP.NET Core web application intended for quick diagnostic of [Dasan Networks](http://www.dasannetworks.com) GPON OLTs and related ONTs. 

![GPON Monitor home page](https://raw.githubusercontent.com/bartekkois/GPONMonitor/master/screenshot.jpg)

## System requirements:
GPON Monitor requires:
* .NET Core compatible server ([https://www.microsoft.com/net/core](https://www.microsoft.com/net/core)),
* Dasan Networks OLT running software version 6.xx or higher with configured SNMP service,
* routable connection between server and monitored OLT.


## Installation and configuration

1. Install .NET Core enviroment:
```bash 
sudo apt-get install curl libunwind8 gettext
curl -sSL -o dotnet.tar.gz https://go.microsoft.com/fwlink/?LinkID=835021
sudo mkdir -p /opt/dotnet && sudo tar zxf dotnet.tar.gz -C /opt/dotnet
sudo ln -s /opt/dotnet/dotnet /usr/local/bin
```


2. Install supervisor and nginx:
```bash
sudo apt-get install supervisor nginx
```


3. Donwload, unpack the latest version od GPONMonitor form [https://github.com/bartekkois/GPONMonitor/releases](https://github.com/bartekkois/GPONMonitor/releases) and restore dependencies
```bash
curl -sSL -o dotnet.tar.gz https://github.com/bartekkois/GPONMonitor/releases/STH.tar.gz
sudo mkdir -p /var/www_aspnetcore/GPONmonitor && sudo tar zxf STH.tar.gz -C /www_aspnetcore/GPONmonitor
dotnet retore
```


4. Configure monitored OLTs in GPONMonitor/devicesconfiguration.json (name and SNMP related variables sh shown below). 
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


5. Configure supervisor:
Change the default configuration in /etc/supervisor/conf.d/GPONMonitor.conf to: 
```bash
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        root /var/www_aspnetcore/GPONmonitor;
        server_name _;

        location / {
                    proxy_pass http://localhost:5000;
                    proxy_http_version 1.1;
                    proxy_set_header Upgrade $http_upgrade;
                    proxy_set_header Connection keep-alive;
                    proxy_set_header Host $host;
                    proxy_cache_bypass $http_upgrade;
        }
}
```

Restart supervisord:
```bash
service nginx restart
```


6. Configure and restart nginx:
Change the default configuration in /etc/nginx/sites-available/default to: 
```bash
server {
        listen 80 default_server;
        listen [::]:80 default_server;
        root /var/www_aspnetcore/GPONMonitor;
        server_name _;

        location / {
                    proxy_pass http://localhost:5000;
                    proxy_http_version 1.1;
                    proxy_set_header Upgrade $http_upgrade;
                    proxy_set_header Connection keep-alive;
                    proxy_set_header Host $host;
                    proxy_cache_bypass $http_upgrade;
        }
}
```

Restart nginx:
```bash
service nginx restart
```

## Usage

