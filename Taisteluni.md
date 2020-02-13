# Peruskäyttöjärjestelmänasennus
Pitkällisen taistelun jälkeen saimme aikaan seuraavaa : 
PostgreSQL palvelimen käyttöjärjestelmän asennus. Käyttöjärjestelmäksi valikoitui Debian 10, jolla on selkeästi suora alentava vaikutus ihmisen psyykkeeseen ja käyttöminuuttien myötä kertaantuva verenpaineenkohotus sisäänrakennettuna.

| asetus | Arvo |
|---|---|
|hostname|postgres|
|network|firma.intra|
|Super user| root|
|super user password|Q2werty|
|User full name|Kankkunen|
|User password|Q2werty|
|Desktop enviroment|KDE Plasma|

## VMWare tools
VMWare Tools -asennus ei onnistu Debian 10.2 versioon puuttuvien kirjastojen takia. Tästä syystä asennettiin open VM Tools.
```
apt-get update
apt-get install open-vm-tools
```

## EDB PostgreSQL
