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

# Poznámka

K web rozhraniu CUPS sa dá dostať na porte `631`.

```
http://<ip>:631
```

*Zdroj: https://pimylifeup.com/raspberry-pi-print-server/*