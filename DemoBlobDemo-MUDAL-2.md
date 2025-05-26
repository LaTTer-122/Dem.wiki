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
![image](https://github.com/user-attachments/assets/6e5977f9-42fa-4ff7-a557-b1022e649164)

![image](https://github.com/user-attachments/assets/c86796e6-de02-4001-a782-fa8965df287e)

![image](https://github.com/user-attachments/assets/6186a3f5-0002-4176-9b6b-4511a8a5a134)

![image](https://github.com/user-attachments/assets/92ed10e9-168e-4586-bdad-5a999026c67c)

![image](https://github.com/user-attachments/assets/0a0eedc1-7958-4af1-90fa-85fb0ffe3b23)

Reboot + log in as
```
Administrator
P@ssw0rd
```
```
apt-get install -y admc
```
```
admc
```
CREATE 5 USERS

![image](https://github.com/user-attachments/assets/0d65b513-1f9d-460d-b5d2-829aed0b5c31)

![image](https://github.com/user-attachments/assets/501cc89f-4108-46ae-8d4f-734c6349f545)

![image](https://github.com/user-attachments/assets/f34a581c-5f7a-4061-9dee-79bc0fa0344c)

CREATE GROUP

![image](https://github.com/user-attachments/assets/d6ee9b2a-f978-408d-bbfc-96c457aad7c3)

![image](https://github.com/user-attachments/assets/587da5ff-58af-45c6-89ee-cbdb423733cb)

![image](https://github.com/user-attachments/assets/fe2e0a91-1857-4e68-b5c5-39996d7a58ee)

![image](https://github.com/user-attachments/assets/0ce9d851-8663-40a4-944e-67369a703017)

## HQ-SRV RAID_NOSHADOW LEGENDS 

Добавляем 3 диска scsi по 1 ГБ.

![image](https://github.com/user-attachments/assets/aca70c0a-cceb-40f6-913e-6f19e8d03210)

Результат должен быть подобным.

![image](https://github.com/user-attachments/assets/54f8bcc4-c350-4dbc-89df-96307f67168f)

Ребутаем машину и вписываем lsblk для проверки вставших дисков.

![image](https://github.com/user-attachments/assets/53572307-15b8-46d9-8854-9ebe699a3441)


```
ЕСЛИ НЕ ПОСТАВИЛОСЬ В SDA
===========
sudo update-initramfs -u
```

### MDADM

```
apt update && apt install mdadm
```
```
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
```
