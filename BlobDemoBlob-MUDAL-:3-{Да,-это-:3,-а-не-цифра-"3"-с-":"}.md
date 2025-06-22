## BlobDemoBlob MUDAL 3
# 3. Перенастройка IP-туннеля  
## HQ-RTR
```
apt install -y strongswan
nano /etc/ipsec.conf
```
```
conn gre-tunnel
        auto=start
        left=172.16.4.2
        leftsubnet=0.0.0.0/0
        leftprotoport=47
        right=172.16.5.2
        rightsubnet=0.0.0.0/0
        rightprotoport=47
        authby=secret
```

![изображение](https://github.com/user-attachments/assets/b32a2c8e-eaae-4c97-a3c0-811f49501b02)

```
nano /etc/ipsec.secrets
```

Вписываем в конец:
***172.16.4.2 172.16.5.2 : PSK “123qweR%”***

![изображение](https://github.com/user-attachments/assets/1b82c36c-7630-4474-90e5-943acc901a3c)

!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!

```
nano /etc/strongswan.d/charon.conf
```
Ориентируемся по строке half_open_timeout и ищем install_routes. Должно быть раскоменчено и стоять no как на скрине ниже.
Можно по другому: жмакаем ctrl+q и вписываем install_routes , жмем enter и умный nano сам находит строку 

![изображение](https://github.com/user-attachments/assets/642d6473-e365-4ca8-b09d-96909db892fd)

```
ipsec restart 
```

![изображение](https://github.com/user-attachments/assets/909d4164-1ca8-4556-97e9-3b1aa3d18ea7)

## BR-RTR
```
apt install -y strongswan
nano /etc/ipsec.conf
```
```
conn gre-tunnel
        auto=start
        left=172.16.5.2
        leftsubnet=0.0.0.0/0
        leftprotoport=47
        right=172.16.4.2
        rightsubnet=0.0.0.0/0
        rightprotoport=47
        authby=secret
```

![изображение](https://github.com/user-attachments/assets/b248d42c-ab2e-440a-9fb6-3cbbadbdf1d9)

```
nano /etc/ipsec.secrets
```
Вписываем в конец:
***172.16.5.2 172.16.4.2 : PSK “123qweR%”***

![изображение](https://github.com/user-attachments/assets/48144914-eba7-4b57-b237-6e01e72f3545)

```
nano /etc/strongswan.d/charon.conf
```

Ориентируемся по строке half_open_timeout и ищем install_routes. Должно быть раскоменчено и стоять no как на скрине ниже.
Можно по другому: жмакаем ctrl+q и вписываем install_routes , жмем enter и умный nano сам находит строку

![изображение](https://github.com/user-attachments/assets/5129f0ff-ab3c-44f1-84ef-f70170bd6f70)

!!ATTENTION!! нужно отобразите информацию об этом в отчете !!ATTENTION!!
```
ipsec restart 
apt install -y tcpdump
tcpdump -i ens18 -n -p esp 
```
## HQ-RTR Checking
Проверяем
ping 192.168.200.2 

![изображение](https://github.com/user-attachments/assets/164bfc8d-9dcd-40c4-b5cc-b157151816e7)

## BR-RTR Checking
Результаты должны быть такими:

![изображение](https://github.com/user-attachments/assets/70d96ed0-1151-4c54-85f6-324399af2314)

# 4. Настройка межсетевого экрана между HQ-RTR и BR-RTR
## HQ-RTR Strashilko
```
nano /etc/nftables.conf
```
Если планируем вставлять текст из этой лабы, то приводим файл конфига к такому виду:

![изображение](https://github.com/user-attachments/assets/3aa8a765-5ac6-4205-97c4-8262b93c3487)

Ну и после flush ruleset вписываем это:
```
table inet filter {
        chain input {
                type filter hook input priority 0; policy drop;
                log prefix "Dropped Input: " level debug
                iif lo accept
                ct state established,related accept
                tcp dport { 22, 53, 80, 443, 2024 } accept
                udp dport { 53, 123, 500, 4500 } accept
                ip protocol icmp accept
                ip protocol esp accept
                ip protocol gre accept
                ip protocol ospf accept
        }

        chain forward {
                type filter hook forward priority 0; policy drop;
                log prefix "Dropped Input: " level debug 
                iif lo accept
                ct state established,related accept
                tcp dport { 22, 53, 80, 443, 2024 } accept
                udp dport { 53, 123, 500, 4500 } accept
                ip protocol esp accept
                ip protocol icmp accept
                ip protocol gre accept
                ip protocol ospf accept
        }

        chain output {
                type filter hook output priority 0;
                policy accept
        }
}
```

![изображение](https://github.com/user-attachments/assets/27832416-5571-48fa-9b53-919088bc2330)

Применяем и рестартим:
```
systemctl restart nftables
/etc/nftables.conf
```
## BR-RTR Strashilko
```
nano /etc/nftables.conf
```
Если планируем вставлять текст из этой лабы, то приводим файл конфига к такому виду:

![изображение](https://github.com/user-attachments/assets/a8197aa7-7aa3-40d3-9815-57deb8788896)

Ну и после flush ruleset вписываем это:
```
table inet filter {
        chain input {
                type filter hook input priority 0; policy drop;
                iif lo accept
                ct state established,related accept
                tcp dport { 22, 53, 80, 443, 2024 } accept
                udp dport { 53, 123, 500, 4500 } accept
                ip protocol icmp accept
                ip protocol esp accept
                ip protocol gre accept
                ip protocol ospf accept
        }

        chain forward {
                type filter hook forward priority 0; policy drop;
                iif lo accept
                ct state established,related accept
                tcp dport { 22, 53, 80, 443, 2024 } accept
                udp dport { 53, 123, 500, 4500 } accept
                ip protocol icmp accept
                ip protocol esp accept
                ip protocol gre accept
                ip protocol ospf accept
        }

        chain output {
                type filter hook output priority 0;
                policy accept
        }
}
```

![изображение](https://github.com/user-attachments/assets/36ba3a34-38a3-43d6-b2f8-2f8454858276)

Применяем и рестартим:
```
systemctl restart nftables
/etc/nftables.conf
```
## HQ-RTR Strashilko-Check
Проверяем правильность настройки:
***ipsec status***
Должно выйти что-то такое:

![изображение](https://github.com/user-attachments/assets/b84d23c0-7ce7-4fb7-82aa-c7176f2315a2)

Или такое: 

![изображение](https://github.com/user-attachments/assets/1a03ddff-9c1a-40eb-a0be-29b28d05edf3)

## HQ-CLI Strashilko

Терминал >> su
ping 192.168.200.2
Должно пинговаться.
Все.

![изображение](https://github.com/user-attachments/assets/028a5037-299c-4cca-b7ab-9938b4d8c319)

# 5. Принт-сервер на HQ-SRV
Пока настройка неправильная, надеюсь Дима поправит

![изображение](https://github.com/user-attachments/assets/5e236a39-3d0d-4deb-8dcf-32bf21376117)

# 6. Логирование rsyslog
## HQ-SRV Rysya {Руся}
```
apt install -y rsyslog
nano /etc/rsyslog.conf
```
Раскоменчиваем строки под стрелками:

![изображение](https://github.com/user-attachments/assets/ff6729f8-7c06-4ead-9af7-97d76e9b944a)

Далее переходим в конец конфига ctrl+end и после помеченной строки $IncludeConfig, пишем строки ниже:
```
$template RemoteLogs, "/opt/%HOSTNAME%/rsyslog.txt"
*.* ?RemoteLogs
& stop
```

![изображение](https://github.com/user-attachments/assets/aaca4e26-ae68-4fd9-8633-3d96189c5a50)

Включаем и перезапускаем rsyslog:
```
systemctl enable rsyslog
systemctl restart rsyslog
```

# HQ-RTR Rysya
```
apt install -y rsyslog
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/e17c6a53-719a-41fe-a52c-24c696954f30)

Переходим в самый низ конфига ctrl+end и вписываем это:
```
*.warning @@192.168.100.2:514
```
Должно выглядеть так:

![изображение](https://github.com/user-attachments/assets/63ecaac9-5eac-48b7-85cd-638f3563c995)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
systemctl restart rsyslog
```
## BR-RTR Rysya
```
apt install -y rsyslog
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/04eeff05-1388-4c49-be55-cdfa4315f8e6)

Переходим в самый низ конфига ctrl+end и вписываем это:
```
*.warning @@192.168.100.2:514
```
Должно выглядеть так:

![изображение](https://github.com/user-attachments/assets/26c5c6a7-c02e-4049-80fd-cef9a50d736a)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
systemctl restart rsyslog
```

## BR-SRV
```
apt install -y rsyslog
nano /etc/rsyslog.conf
```
Начало приводим к такому виду:

![изображение](https://github.com/user-attachments/assets/53aff8de-7f8a-4564-b6b3-acc5599f40ad)

Переходим в самый низ конфига ctrl+end и вписываем это:

![изображение](https://github.com/user-attachments/assets/d1b73066-041b-4f07-8e3e-c9d75db9c88c)

Выходим, запускаем и рестартим:
```
systemctl enable rsyslog
systemctl restart rsyslog
```

## HQ-SRV
Проверяем:
ls /opt/
Должно выйти что-то подобное:

![изображение](https://github.com/user-attachments/assets/ed4d2d4d-5aa9-437b-bc68-02b96481e419)

Вписываем следующие строки:
logger -p user.info "Test info"
logger -p user.warning "Test warning"
logger -p user.error "Test error"
Проверяем:
У Димы плохой скрин, так что хз какая команда, скорее всего:
tail /opt/hq-srv/rsyslog.txt

![изображение](https://github.com/user-attachments/assets/fca0d1b2-56d6-4f36-b876-6e08c571d236)

```
nano /etc/logrotate.d/rsyslog
```
В конец вписываем это:
```
/opt/*/rsyslog.txt {
        weekly
        minsize 10M
        compress
        missingok
        notifempty
        create 0644 root root
        rotate 4
        dateext
}
```
Должно получится так:

![изображение](https://github.com/user-attachments/assets/d0489122-f1eb-4354-94e1-50e2f51f78b2)

Все.

##  7. “Мониторинг устройств с помощью открытого программного обеспечения”

![изображение](https://github.com/user-attachments/assets/02289e13-3e70-403a-aa74-9258f890a40b)

![изображение](https://github.com/user-attachments/assets/e9f562bb-ec07-4e54-bc10-2c3977ccbb95)

# 8. Механизм инвентаризации машин HQ-SRV и HQ-CLI через Ansible на BR-SRV  
## HQ-SRV  
Возвращаем sshuser’а в конфиге ssh, если вы меняли.
nano /etc/ssh/sshd_config
Переходим в конец конфига ctrl+end и переписываем AllowUsers sshuser:

![изображение](https://github.com/user-attachments/assets/dd924430-06b2-40f0-993d-32b6429d4df9)

systemctl restart sshuser
Точно также должно быть и на HQ-CLI

## BR-SRV
Проверяем ansible:
```
ansible all -m ping
```

![изображение](https://github.com/user-attachments/assets/76dfb4be-666d-468b-af53-ac3fdfc2b7c3)

Если есть красные, их нужно пофиксить.
Создаем папку:
```
mkdir /etc/ansible/PC_INFO
```
```
apt install dos2unix -y
cd /etc/ansible
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/inventory.yml
dos2unix /etc/ansible/inventory.yml
```
Далее заходим в пустой конфиг для инвертаризации, который нужно заполнить:
nano /etc/ansible/inventory.yml

И вписываем это:
```

---
- name: inventory of machines HQ-SRV and HQ-CLI
  hosts:
    - HQ-SRV
    - HQ-CLI
  gather_facts: yes
  tasks:
    - name: create a report with workplace information
      delegate_to: localhost
      copy:
        dest: "/etc/ansible/PC_INFO/{{ ansible_hostname }}.yml"
        content: |
          ---
          name pc: "{{ ansible_hostname }}"
          ip-address pc: "{{ ansible_default_ipv4.address }}"
```

![изображение](https://github.com/user-attachments/assets/7eaa9dfd-7cc5-4662-a29b-a2beb74e0451)


Проверяем работу командой:
```
ansible-playbook /etc/ansible/inventory.yml
```
Результат должен быть таким:

![изображение](https://github.com/user-attachments/assets/25cdefaa-2b93-433f-b2c6-4aad8c975aed)

Если он не такой, скорее всего проблема в конфиге ansibl’а еще из второго модуля.
Проверим наличие и содержимое, созданных отчетов:

```
ls -la /etc/ansible/PC_INFO
cat /etc/ansible/PC_INFO/hq-cli.yml
cat /etc/ansible/PC_INFO/hq-srv.yml
```
Результаты должны быть такими:

![изображение](https://github.com/user-attachments/assets/98e4038e-58b9-45ac-9c1e-1c2eb5463436)

# 9. Механизм резервного копирования конфигурации для машин HQ-RTR и BR-RTR, через Ansible
##  BR-SRV
Необходимо, чтобы на HQ-RTR и BR-RTR обязательно был установлен sudo. По идее, он там и так должен быть, но на всякий случай:
```
{Потрясающе, тутор на судо}
HQ-RTR
apt install -y sudo
BR-RTR
apt install -y sudo
```
## BR-SRV
Создаем каталог:
```
mkdir /etc/ansible/NETWORK_INFO
```
```
apt install dos2unix -y
cd /etc/ansible
curl -O https://raw.githubusercontent.com/4bobus/laba/refs/heads/main/files/backup.yml
dos2unix /etc/ansible/backup.yml
И проверяем конфиг
```
Далее заходим в сам пустой конфиг /etc/ansible/backup.yml:
```
nano /etc/ansible/backup.yml
```

![изображение](https://github.com/user-attachments/assets/69594a23-6348-4ec0-853b-0535e060ad42)

![изображение](https://github.com/user-attachments/assets/696495f7-d30d-4213-b0cd-be6b7e4ab4bf)

```
---
- name: Backup your router configuration HQ-RTR and BR-RTR
  hosts:
  - HQ-RTR
  - BR-RTR
  gather_facts: no
  tasks:
    - name: Create local folder backup
      ansible.builtin.file:
        path: "/etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/{{ item }}"
        state: directory
      loop:
        - "frr"
      delegate_to: localhost
    - name: Copy configuration FRR
      ansible.builtin.fetch:
        src: "/etc/frr/{{ item }}"
        dest: "/etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/frr/"
        flat: yes
      loop:
        - "daemons"
        - "frr.conf"
        - "frr.conf.sav"
        - "vtysh.conf"
      become: yes
    - name: Copy saved rules iptables
      ansible.builtin.fetch:
        src: /etc/iptablesRules
        dest: /etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/iptablesRules
        flat: yes
      become: yes
    - name: Copy configuration network interfaces
      ansible.builtin.fetch:
        src: /etc/network/interfaces
        dest: /etc/ansible/NETWORK_INFO/{{ inventory_hostname }}/interfaces
        flat: yes
      become: yes
```

![изображение](https://github.com/user-attachments/assets/d715fd78-be4b-4862-96d6-c8dbfa4b72d8)

Проверяем:
```
ansible-playbook /etc/ansible/backup.yml
```
Результат должен быть примерно таким:

![изображение](https://github.com/user-attachments/assets/258b99be-6154-4a2e-b907-1ae9211cacf8)

Проверяем наличие созданных отчетов:
```
ls -la /etc/ansible/NETWORK_INFO
ls -la /etc/ansible/NETWORK_INFO/HQ-RTR
ls -la /etc/ansible/NETWORK_INFO/BR-RTR
```
Должно выйти что-то подобное

![изображение](https://github.com/user-attachments/assets/1971c904-4d39-428b-8911-e60493f834ce)

И наконец проверяем, что именно скопировалось:

```
cat /etc/ansible/NETWORK_INFO/HQ-RTR/interfaces
cat /etc/ansible/NETWORK_INFO/HQ-RTR/iptablesRules
cat /etc/ansible/NETWORK_INFO/BR-RTR/interfaces
cat /etc/ansible/NETWORK_INFO/BR-RTR/iptablesRules
```
Результаты должны быть подобными:

![изображение](https://github.com/user-attachments/assets/f1770d75-3dd1-4686-a98e-7dc57151f1c5)

![изображение](https://github.com/user-attachments/assets/2517001b-3283-4044-bae5-a4f697eb97bc)

