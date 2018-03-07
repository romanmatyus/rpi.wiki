# Stiahnutie obrazu

https://www.raspberrypi.org/downloads/raspbian/

Pre serverovú verziu stačí *RASPBIAN STRETCH LITE*.

# Nakopírovanie obrazu na SD kartu

Po stiahnutí obraz rozbaliť pre získanie ISO súboru a vytvoriť bootovateľnú SD kartu, napríklad nástrojom [Etcher](https://etcher.io/).

# Základná konfigurácia

Pre jednoduchšie pripojenie k zariadeniu, je vhodné nastaviť statickú adresu zariadenia.

Ak vytvárame obraz cez Ubuntu, v terminále spustíme príkaz:

```
sudo nautilus
```

Tým sa otvorí prehliadač súborového systému po administrátorskými právami a je možné upravovať súbory na SD karte, ktoré sú inak chránené proti zápisu.

## Nastavenie statickej IP

Na SD karte nájdeme súbor `etc/network/interfaces` a vložíme doňho nastavenie pre Wifi:

```
auto wlan0
iface wlan0 inet static
  address 192.168.1.83
  netmask 255.255.255.0
  gateway 192.168.1.1
  dns-nameservers 192.168.1.1 8.8.8.8 8.8.4.4
wpa-ssid TajnaWifi
wpa-psk Sup3rTajneHe2Io
```

## Nastavenie DNS

Na SD karte nájdeme súbor `etc/resolv.conf` a vložíme doňho nastavenie pre DNS:

```
nameserver 192.168.1.1
nameserver 8.8.8.8
nameserver 8.8.4.4
```

## Nastavenie názvu stroja

Na SD karte nájdeme súbor `etc/hostname` a vložíme doňho nový názov stroja, napríklad `rpi01`.

Podobne, v súbore `etc/hosts` nahradíme názov stroja `raspberrypi` za nový, totožný s názvom uvedeným v `etc/hostname`.

## Povolenie SSH

Pre jednoduchšie vzdialené pripojenie k systému povolíme SSH.

Stačí vytvoriť na boot partícií SD karty (tej menšej) prázdny súbor s názvom `ssh`.

