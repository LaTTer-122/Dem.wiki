## BlobDemoBlob MUDAL 3
Перенастройка IP-туннеля  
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

# Настройка межсетевого экрана между HQ-RTR и BR-RTR
HQ-RTR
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


