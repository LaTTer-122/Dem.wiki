### HQ-Rtr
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
```
nano /etc/sysctl.conf
```
![image](https://github.com/user-attachments/assets/28a7f8a4-a239-40a1-91ea-adbc3b4db997)
```
nano /etc/nftables.conf
```
![image](https://github.com/user-attachments/assets/b8973866-eb3e-40e7-9d9a-817ada955b6b)
![image](https://github.com/user-attachments/assets/c21b00ba-ea2a-4d0a-94dd-4774b63142d9)

```
Sysctl -p
```
![image](https://github.com/user-attachments/assets/a8b2d4fd-6db7-4982-af50-cc6398d447b6)

## FRR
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

![image](https://github.com/user-attachments/assets/e5ead756-518f-4e56-bc2e-73251aaaedf1)

![image](https://github.com/user-attachments/assets/ac28924a-4969-430c-b924-b4041194275a)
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
