Pripravenú SD kartu vložíme do Raspberry Pi a pripojíme ho cez USB k napájaniu.

## Pripojenie cez SSH

Otvoríme terminál a zadáme:

```
ssh pi@192.168.1.83
```

Na výzvu zadáme heslo `raspberry`.

Potvrdíme prijatie kľúča napísaním `yes` a *enterom*.

## Aktualizácia systému

Stiahneme informácie o dostupnosti aktualizácií zadaním:

```
sudo apt-get update
```

Príkaz potvrdíme zadaním hesla.

Stiahneme a nainštalujeme aktualizácie:

```
sudo apt-get upgrade
```

## Nastavenie názvu stroja

```
sudo hostname rpi01
```
