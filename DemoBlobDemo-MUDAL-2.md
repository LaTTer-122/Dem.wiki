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
#
Эта команда вписывается когда все диски летят. А они летят, если:
a) ты не правильно настроил рэйд
b) ты ребутнул машину после даже правильной установки и настройки рэйда
===========
sudo update-initramfs -u
```

### MDADM

```
apt update && apt install mdadm
```
Следующая строка меняется в соответствии от того, как встали диски. То есть, если они встали, как на скриншоте выше, то она выглядит так:
```
mdadm --create --verbose /dev/md0 --level=5 --raid-devices=3 /dev/sdb /dev/sdc /dev/sdd
```
Далее проверяем командой
```
lsblk
```
![изображение](https://github.com/user-attachments/assets/3664db87-4cd2-4cf1-87d4-8128d0f8942e)

Проверяем статус RAID-массива
```
cat /proc/mdstat
```
![изображение](https://github.com/user-attachments/assets/2b1ea129-8747-4f0c-af95-c884b198f62e)

Сохраняем конфигурацию массива в файл /etc/mdadm.conf
```
mdadm --detail --scan | tea -a /etc/mdadm.conf
```
Создайте раздел и отформатируйте его в ext4
```
Mkfs.ext4 /dev/md0
```
Создайте точку монтирования и настройте автоматическое монтирование в /etc/fstab
```
mkdir -p /raid5
echo “/dev/md0 /raid5 ext4 defaults 0 0” | tee -a /etc/fstab
```
Монтируем файловую систему
```
mount -a
```
Если предупреждает о daemon-reload, пишем следующее
```
systemctl daemon-reload
mount -a 
```

### NEED-FOR-SPEED-server На HQ-srv

```
apt install -y nfs-kernel-server
mkdir –p /raid5/nfs
chmod 777 /raid5/nfs/
nano /etc/exports
```

![изображение](https://github.com/user-attachments/assets/aa8401a0-c3c6-46a6-b8b6-bd62a5084791)

Применяем изменения в конфигурации NFS
```
exportfs -ra
systemctl restart nfs-kernel-server
```
На этом настройка RAID на HQ-SRV завершена. Теперь необходимо знать следующее
### НЕЛЬЗЯ ПЕРЕЗАГРУЖАТЬ HQ-SRV
При его перезагрузке или неправильной настройке RAID, диски ломаются и вместо md0 появляется md127. Если это произошло, вот команда, которая все фиксит
```
update-initramfs –u
```

### Настройка автомонтирования на HQ-CLI

Переходим в терминал >> su
```
mkdir -p /mnt/nfs
nano /etc/fstab
```
![изображение](https://github.com/user-attachments/assets/7886c228-a5b8-4617-a0bf-2db3569b46d0)

```
mount -a 
```
Lets check

![изображение](https://github.com/user-attachments/assets/74cf6094-6760-45ff-9626-62971bf21577)

### ЧМОНЯ! (chrony) HQ-RTR

![изображение](https://github.com/user-attachments/assets/8c454962-94a7-4aba-afae-d199c28e90f7)

```
apt install -y chrony
nano /etc/chrony/chrony.conf
```

![изображение](https://github.com/user-attachments/assets/3c87d202-7e57-435f-adc7-eb60640b9fde)

```
systemctl enable --now chrony 
systemctl restart chronyd
```

### ЧМОНЯ-2 HQ-SRV BR-SRV BR-RTR

![изображение](https://github.com/user-attachments/assets/aa01ca94-dc18-44e2-bd6c-766d6f616fae)

```
apt install -y chrony
nano /etc/chrony/chrony.conf
```
![изображение](https://github.com/user-attachments/assets/8f04d9d8-b0d4-4121-8165-f7006dd36d12)

```
systemctl enable --now chrony 
systemctl restart chronyd
```
### HQ-CLI

Переходим в терминал >> su

```
apt-get install -y chrony
nano /etc/chrony.conf
```
![изображение](https://github.com/user-attachments/assets/4e9a94b1-5baf-4b8e-a2dc-d05639beadbf)

```
systemct restart chronyd
```

### HQ-RTR 

Можно проверить работоспособность chrony командой chronyc clients. (хз почему br-rtr определяется как адрес туннеля)

![изображение](https://github.com/user-attachments/assets/333b1693-1709-4445-8ce2-7ebb3d6e327f)

### Настройка SSH для возможности вставлять команды с HQ-CLI

**BR-SRV**

```
nano /etc/ssh/sshd_config
```

![изображение](https://github.com/user-attachments/assets/e07ea33e-5200-49af-838b-8eb176cc7eda)

```
systemctl restart sshd
```
Подобным образом можно поменять конфиг на HQ-SRV и тоже можно будет заходить и на нее.
**НО не забываем поменять все обратно перед настройкой Ansible и когда будешь заканчивать все демо.**

**HQ-CLI**
Пароли от всех машин -- toor
По этой команде можно заходить на машины BR-SRV и HQ-SRV

![изображение](https://github.com/user-attachments/assets/cdd0a15b-9e97-4c92-b9b5-2a6c9a2aba86)

На HQ-RTR и BR-RTR ничего не надо менять и всегда можно заходить по команде ниже

![изображение](https://github.com/user-attachments/assets/99c0529c-b3e4-4863-9f93-a30ee047fee4)

### ANSIBLE
**BR-SRV**
```
apt install -y ansible
mkdir -p /etc/ansible
nano /etc/ansible/hosts
```
```
[hq]
HQ-SRV ansible_host=sshuser@hq-srv.au-team.irpo ansible_port=2024
HQ-CLI ansible_host=sshuser@hq-cli.au-team.irpo ansible_port=2024
HQ-RTR ansible_host=hq-rtr.au-team.irpo

[br]
BR-RTR ansible_host=br-rtr.au-team.irpo

ssh-keygen -t rsa -b 2048
ssh-copy-id hq-rtr.au-team.irpo
ssh-copy-id -p 2024 sshuser@hq-srv.au-team.irpo
ssh-copy-id -p 2024 sshuser@hq-cli.au-team.irpo
ssh-copy-id br-rtr.au-team.irpo
```
проверяем

![изображение](https://github.com/user-attachments/assets/1e36278b-0fb2-475f-8f91-d3ab358c9361)

### MEDIA WIKI
**BR-SRV**
```
apt install –y docker.io docker.compose
systemctl enable --now docker.service
nano ~/wiki.yml
```
### MEDIA-WIKI Boss1

```
version: '3'
services:
  MediaWiki:
    container_name: wiki
    image: mediawiki
    restart: always
    ports:
      - 8080:80
    links:
      - database
    volumes:
      - images:/var/www/html/images
      # - ./LocalSettings.php:/var/www/html/LocalSettings.php

  database:
    container_name: db
    image: mariadb
    restart: always
    environment:
      MYSQL_DATABASE: mediawiki
      MYSQL_USER: wiki
      MYSQL_PASSWORD: WikiP@ssw0rd
      MYSQL_RANDOM_ROOT_PASSWORD: 'yes'
    volumes:
      - dbvolume:/var/lib/mariadb

volumes:
  images:
  dbvolume:
    external: true
```
```
apt install -y mariadb-*
docker volume create dbvolume
docker-compose -f wiki.yml up -d 
```
Результат должен быть таким

![изображение](https://github.com/user-attachments/assets/6fc7bea3-1449-45fe-a6a7-d22d3d26a048)

**HQ-CLI**
терминал >> su

```
nano /etc/hosts
```
```
127.0.0.1        localhost.localdomain localhost
::1     localhost6.localdomain localhost6
192.198.200.2    mediawiki.au-team.irpo mediawiki
192.198.200.2    wiki.au-team.irpo wiki
192.198.200.2    moodle.au-team.irpo moodle
```
Открываем Fitefox, пишем эту ссылку:
```
http://mediawiki.au-team.irpo:8080/
```

![изображение](https://github.com/user-attachments/assets/d039af2a-274f-4fbd-aefd-10388b3d06fb)

![изображение](https://github.com/user-attachments/assets/be0811ee-b944-4d06-bee6-653d95028ed7)

![изображение](https://github.com/user-attachments/assets/2e268332-8d14-4f5a-bab3-14cbcf870db0)

Вводим следующие данные. Пароль – WikiP@ssw0rd

![изображение](https://github.com/user-attachments/assets/0a2c0e9a-54a8-47fd-8750-5de1cc86d603)

![изображение](https://github.com/user-attachments/assets/d9d2c048-d03c-4863-b45e-16d1ca6e42da)

Далее идет 1 страница, но разделенная на 2 скрина. Пароль – WikiP@ssw0rd . Ну и в конце жмем далее

![изображение](https://github.com/user-attachments/assets/14d4a768-2b08-4a98-aab0-76c41cbe066e)

![изображение](https://github.com/user-attachments/assets/4cedf820-6945-43f9-b161-7ef67d4ecbb8)

Жмем далее

![изображение](https://github.com/user-attachments/assets/1055ebe8-2e47-455f-a29d-0a44aa4f3ae2)

![изображение](https://github.com/user-attachments/assets/92be90bd-130b-4b11-b93e-273012cb8870)

Готово. А также качается файл

![изображение](https://github.com/user-attachments/assets/91346b89-d679-40af-bd12-79f4e9e665e4)

Чтобы посмотреть, куда он качается, заходим в загрузку Мазилы и жмем на папочку. Выйдет примерно это

![изображение](https://github.com/user-attachments/assets/b43780b5-6644-42f1-8109-41a8ad560cbb)

Временно обратно меняем порт на 22 и закаменчиваем наши настройки в 

```
/etc/openssh/sshd_config 
```

![изображение](https://github.com/user-attachments/assets/f2103323-4583-42f4-9bb2-ed769b39d39d)

![изображение](https://github.com/user-attachments/assets/50ec267e-8a32-4afc-9b4c-c78a017dc167)

```
systemctl restart sshd
```

После переброса файла(следующий шаг), меняем в ssh все как было

# BR-SRV
Перекидываем файл с HQ-CLI на BR-SRV
```
scp administrator@hq-cli.au-team.irpo:/home/AU-TEAM.IRPO/administrator/Downloads/LocalSettings.php ./
```
Результат должен выглядеть так

![изображение](https://github.com/user-attachments/assets/86d0a188-171c-445f-8869-7ccb68ba95d2)

```
nano ~/wiki.yml
```
Расскоменчиваем строку с LocalSettings.php

![изображение](https://github.com/user-attachments/assets/f90e4eec-9c55-4016-a1eb-cfc2ceeace1c)

Перезапускаем нашу вики

```
docker-compose -f wiki.yml stop
docker-compose -f wiki.yml up -d 
```
Результат должен быть таким

![изображение](https://github.com/user-attachments/assets/af867bf7-a7b5-4225-8360-ffbeed38b9fd)

# HQ-CLI
Заходим в Мозиле на следующий сайт
```
http://wiki.au-team.irpo:8080/
```
Жмакаем на войти

![изображение](https://github.com/user-attachments/assets/6ba4510d-346b-4d1b-92a5-5dbf915fe479)

Входим по данным:
имя учетной записи – admin 
пароль – WikiP@ssw0rd

![изображение](https://github.com/user-attachments/assets/ac3d75d7-0f4e-4ddc-877e-910b0d80ad94)

Успех ли?

![изображение](https://github.com/user-attachments/assets/e943245c-3a49-43a7-8edc-3fa9a31db408)

Если нет то 
![изображение](https://github.com/user-attachments/assets/a532a889-9a84-4fad-b471-023daa158d3b)


### Меняем NFT(ables)
## BR-rtr NFT
```
nano /etc/nftables.conf
```
```
chain prerouting {
                type nat hook prerouting priority filter; policy accept
                ip daddr 172.16.5.2 tcp dport 2024 dnat ip to 192.168.200.2:2024
                ip daddr 172.16.5.2 tcp dport 80 dnat ip to 192.168.200.2:8080
        }
```

![изображение](https://github.com/user-attachments/assets/0eea0cba-1b74-4152-a681-222752ca732f)

```
systemctl restart nftables
```

## HQ-RTR NFT
```
nano /etc/nftables.conf
```
```
    chain prerouting {
                type nat hook prerouting priority filter; policy accept
                ip daddr 172.16.4.1 tcp dport 2024 dnat ip to 192.168.100.2:2024
        }
```

![изображение](https://github.com/user-attachments/assets/5df80701-dbeb-4f3f-8bd4-9def362042c0)

```
systemctl restart nftables
```
