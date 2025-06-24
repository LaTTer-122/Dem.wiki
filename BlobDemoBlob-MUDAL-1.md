### HQ-RTR
```
hostnamectl set-hostname hq-rtr.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 172.16.4.2/28   
gateway 172.16.4.1

auto ens19
iface ens19 inet static
address 192.168.100.1/26

auto ens20
iface ens20 inet static
address 192.168.10.1/28

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.1
   netmask 255.255.255.252
   local 172.16.4.2
   endpoint 172.16.5.2
   ttl 255
```
```
systemctl restart networking
```
!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!
``` 
nano /etc/sysctl.conf
```

![image](https://github.com/user-attachments/assets/28a7f8a4-a239-40a1-91ea-adbc3b4db997)

![изображение](https://github.com/user-attachments/assets/ccb477ba-3576-4c1e-9f8e-c698072e39b3)

```
Sysctl -p
```
```
nano /etc/nftables.conf
```

![image](https://github.com/user-attachments/assets/b8973866-eb3e-40e7-9d9a-817ada955b6b)

## {VT}  
![изображение](https://github.com/user-attachments/assets/cb455e23-f013-4414-b57f-238db10916f9)

```
systemctl restart nftables
systemctl enable --now nftables
```
```
/etc/nftables.conf
```
```
useradd -m -s /bin/bash net_admin
passwd net_admin         {VT} // P@SSword $%
```
```
apt install sudo
echo "echo net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```



## HQ-RTR-FыR-FыR-FыR 
```
apt update && apt install frr
```
```
nano /etc/frr/daemons
```
![image](https://github.com/user-attachments/assets/8878f48b-693e-41e2-a8a8-d961c1d2682c)
```
systemctl restart frr
```
```
vtysh
```
![image](https://github.com/user-attachments/assets/341b7e12-fa3b-426e-a430-7cd1318fee58)  
## {VT}  
![изображение](https://github.com/user-attachments/assets/e7de284c-c755-4e8d-a81c-159accec126f)

![image](https://github.com/user-attachments/assets/e5ead756-518f-4e56-bc2e-73251aaaedf1)

![image](https://github.com/user-attachments/assets/ac28924a-4969-430c-b924-b4041194275a)

```
systemctl restart frr
systemctl enable --now frr
```
!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!

## BR-RTR
```
hostnamectl set-hostname br-rtr.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 172.16.5.2/28
gateway 172.16.5.1

auto ens19
iface ens19 inet static
address 192.168.200.1/27

auto tun0
iface tun0 inet tunnel
   mode gre
   address 172.16.100.2
   netmask 255.255.255.252
   local 172.16.5.2
   endpoint 172.16.4.2
   ttl 255
```
```
systemctl restart networking
```
!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!
```
nano /etc/sysctl.conf
```
## {VT}  

![изображение](https://github.com/user-attachments/assets/3b32923b-500d-44b2-bd9e-78d05c3d10e9)  


![image](https://github.com/user-attachments/assets/28a7f8a4-a239-40a1-91ea-adbc3b4db997)
```
Sysctl -p
```
```
nano /etc/nftables.conf
```
![image](https://github.com/user-attachments/assets/b46e35f9-0566-468f-86ba-1b5e33068497)

## {VT}  
![изображение](https://github.com/user-attachments/assets/a5e2a664-3708-41b8-9985-34ebfb451a62)

```
systemctl restart nftables
systemctl enable --now nftables
```
```
/etc/nftables.conf
```
```
useradd -m -s /bin/bash net_admin
passwd net_admin
```
```
apt install sudo
echo "echo net_admin ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```

## BR-RTR FыR-FыR-FыR

![image](https://github.com/user-attachments/assets/737f3ce1-d43e-4254-8fd8-803e586261e1)

![image](https://github.com/user-attachments/assets/39019ea5-4fb2-4c6b-9cf7-0f5b09890cf2)

![image](https://github.com/user-attachments/assets/884bfaf7-2b29-4c5c-a176-c3daf92aa8e8)

![image](https://github.com/user-attachments/assets/6035c821-332c-4c16-9757-a880f145df8f)

![image](https://github.com/user-attachments/assets/dff32c70-1377-40ea-b38b-2b3803d0d1dd)
### {VT}  

![изображение](https://github.com/user-attachments/assets/bdfdc547-be01-4507-9187-f3fbe213712d)


![image](https://github.com/user-attachments/assets/af906929-5a30-4d51-a1ae-f276b0a7c6e5)


```
systemctl restart frr
systemctl enable --now frr
```
!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!

## HQ-SRV

```
hostnamectl set-hostname hq-srv.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 192.168.100.2/26
gateway 192.168.100.1
```
```
systemctl restart networking
```
### {VT}  

![изображение](https://github.com/user-attachments/assets/a83921af-0fca-4c53-8620-76a5f9dca429)


```
useradd -u 1010 -m -s /bin/bash sshuser
passwd sshuser
```
```
apt install sudo
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```
```
ping 192.168.200.1
```
пинг проверит туннель и айпишник одновременно. не пингуется - все плохо

## BR-SRV
```
hostnamectl set-hostname br-srv.au-team.irpo; exec bash
```
```
nano /etc/network/interfaces
```
```
auto ens18
iface ens18 inet static
address 192.168.200.2/27
gateway 192.168.200.1
```
```
systemctl restart networking
```
### {VT}  

![изображение](https://github.com/user-attachments/assets/3dd49902-cdc5-438f-b190-3dda9c9d7fc6)  


```
useradd -u 1010 -m -s /bin/bash sshuser
passwd sshuser
```
```
apt install sudo
echo "sshuser ALL=(ALL) NOPASSWD: ALL" >> /etc/sudoers
```
```
ping 192.168.100.1
```
Также для проверки туннеля

### HQ-SRV(RTR?) SSH
{3015}

```
nano /etc/ssh/sshd_config
```
![image](https://github.com/user-attachments/assets/71980cc5-efc7-42f2-a419-84b7c6a0888c)

![image](https://github.com/user-attachments/assets/164dd5ba-d2d4-42ad-976d-af1c150c68b5)

```
echo "Auth acces-niggas only" > /etc/issue.net
```
```
systemctl restart sshd
```

## HQ-CLI SSH

Заходим в терминал >> su

```
timedatectl set-timezone Asia/Yekaterinburg
```
```
hostnamectl set-hostname hq-cli.au-team.irpo; exec bash
```
ОБЯЗАТЕЛЬНО СТОПАЕМ И ПЕРЕЗАПУСКАЕМ КЛИШКУ ЧТОБЫ НЕ ВТЫКАЛА 

### BR-SRV SSH
{3015}
```
nano /etc/ssh/sshd_config
```

![изображение](https://github.com/user-attachments/assets/c3938bd9-ac54-44b4-a411-6d7d3c8b88cd)

![изображение](https://github.com/user-attachments/assets/45943d45-e3eb-4ee2-8894-e11a9afd9d84)

```
echo "Auth acces-niggas only" > /etc/issue.net
systemctl restart sshd
```

### HQ-RTR ISC-DHCP

```
apt install isc-dhcp-server
```
```
nano /etc/init.d/isc-dhcp-server
```
![image](https://github.com/user-attachments/assets/eac0bc54-7f69-4e59-914b-29037ee05716)

```
nano /etc/dhcp/dhcpd.conf
```
```
subnet 192.168.10.0 netmask 255.255.255.240 {
        range 192.168.10.2 192.168.10.2;
        option routers 192.168.10.1;
        option domain-name-servers 192.168.100.2;
        server-name "au-team";
        option domain-name "au-team.irpo";
}
```
```
systemctl restart isc-dhcp-server.service
```
!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!

### HQ-SRV DNSMASQ

```
apt update && apt install -y dnsmasq
```

```
nano /etc/dnsmasq.conf
```
Чтобы быстро добраться до конца конфига CTRL+END

```
domain=au-team.irpo

server=/au-team.irpo/192.168.200.2

server=10.0.1.4

host-record=hq-rtr.au-team.irpo,192.168.100.1
host-record=hq-srv.au-team.irpo,192.168.100.2
host-record=hq-cli.au-team.irpo,192.168.10.2

host-record=br-rtr.au-team.irpo,192.168.200.1
host-record=br-srv.au-team.irpo,192.168.200.2

cname=wiki.au-team.irpo,hq-rtr.au-team.irpo
cname=moodle.au-team.irpo,hq-rtr.au-team.irpo
```
```
nano /usr/share/dnsmasq/init-system-common
```
Ищем

![image](https://github.com/user-attachments/assets/7d57c48b-fe5c-475e-988c-520c8fa90564)

Убираем --local service

![image](https://github.com/user-attachments/assets/f94bdce5-afb7-4cbf-b131-5ff406943f6c)

```
systemctl restart dnsmasq
```
На ВСЕХ устройствах нужно в ресолве поставить айпишник нашего dns-сервера:
HQ-RTR, BR-RTR, HQ-SRV, BR-SRV, HQ-CLI
```
nano /etc/resolv.conf
```

![изображение](https://github.com/user-attachments/assets/a588e9b6-426d-4bf5-838f-ed5d67cb6e98)


