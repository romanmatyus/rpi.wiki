# Inštalácia tlačiarne

*Popisuje inštaláciu tlačiarne M1132MFP*

```
sudo apt-get install hplip
```

Konfigurácia tlačiarne

```
sudo hp-setup -i
```

Inštalácia servera pre zdielanie tlačiarne

```
sudo apt-get install cups
```
Treba zmeniť skupinu, ktorú misí mať používateľ pre konfigurovanie servera. V súbore `/etc/cups/cups-files.conf` zmeniť:

> SystemGroup lpadmin

na

> SystemGroup sudo

# Nainštalovať zdieľanie pre Windows

```
sudo apt-get install samba
```

Nakonfigurovať `/etc/samba/smb.conf` tak, aby obsahoval:

```
# CUPS printing.  
[printers]
comment = All Printers
browseable = no
path = /var/spool/samba
printable = yes
guest ok = yes
read only = yes
create mask = 0700

# Windows clients look for this share name as a source of downloadable
# printer drivers
[print$]
comment = Printer Drivers
path = /var/lib/samba/printers
browseable = yes
read only = no
guest ok = no
```

# Reštart služieb

```
sudo cupsctl --remote-any
sudo /etc/init.d/cups restart
```

# Skenovanie po sieti

```
sudo apt-get install xinetd sane-utils
```

## Nastavenie behu servera

Upraviť `/etc/default/saned` nech beží ako server. Zmeniť

> RUN=no

na 

> RUN=yes

## Nastavenie zdieľania


> cd /etc/xinetd.d
> touch sane-daemon
> which saned
> nano sane-daemon

Vložiť

```
service sane-port
            {
              socket_type = stream
              server = /usr/sbin/saned
              protocol = tcp
              user = saned
              group = saned
              wait = no
              disable = no
            }
```

Pridať do `/etc/sane.d/saned.conf`

> 192.168.1.0/24

pre nastavenie zdieľania so zariadeniami pristupujúcimi z IP `192.168.1.*`.

## Pridanie skeneru na klientskom systéme

Do `/etc/sane.d/net.conf` pridať IP adresu servera, napr.:

> 192.168.1.116

# Poznámka

K web rozhraniu CUPS sa dá dostať na porte `631`.

```
http://<ip>:631
```

*Zdroj: https://pimylifeup.com/raspberry-pi-print-server/*