# Peruskäyttöjärjestelmänasennus
Loihdimme aikaan seuraavaa : 
PostgreSQL palvelimen käyttöjärjestelmän asennus. Käyttöjärjestelmäksi valikoitui Debian 10.
Käyttöympäristöksi valitsimme KDE Plasman, jonka asensimme varsinaisen käyttöjärjestelmän asennuksen ja päivityksen jälkeen seuraavalla tavalla : 
Päätteeseen kirjoitettiin seuraavat komennot : 
```
apt-get update
sudo apt -y install task-kde-desktop
```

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
apt-get install open-vm-tools
```

## EDB PostgreSQL
Koneeseen asennettiin PostgreSQL verio 11 jakelun virallisesta repositoriosta.

```
apt-get install postgresql-11
```