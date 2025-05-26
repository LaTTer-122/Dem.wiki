### BR-SRV SAMBU
```
apt update && apt install samba* krb5* winbind smbclient
```
Во время установки будут синие экраны, ввести нужно следующее

![image](https://github.com/user-attachments/assets/0dbf5e75-dcb4-4f44-8daf-1cead3394434)

![image](https://github.com/user-attachments/assets/53a45259-96f7-4850-8c9c-2b28e2ee193c)

Скипаем Enter'om

```
domainname au-team.irpo
```

```
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba/
rm -rf /var/cache/samba/
mkdir -p /var/lib/samba/sysvol
```
```
samba-tool domain provision
```
![image](https://github.com/user-attachments/assets/347f61ff-6b9e-4ba9-899c-e93782c003d8)

Стопается - REBOOT MACHINE, 
```
AGAIN
```
```
rm -f /etc/samba/smb.conf
rm -rf /var/lib/samba/
rm -rf /var/cache/samba/
mkdir -p /var/lib/samba/sysvol
```
```
samba-tool domain provision
```
![image](https://github.com/user-attachments/assets/1ccac0f1-69ee-4f6c-84c3-500980594593)

Устанавливается - Ребутаемо

```
samba-tool domain info 127.0.0.1
```
"Как видим че то не так, надо перезапустить машинку" - Дима©

### HQ-CLI
```
hostnamectl set-hostname hq-cli.au-team.irpo
```
```
apt-get update && apt-get install -y task-auth-ad-sssd
```
