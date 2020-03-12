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
su
apt-get install open-vm-tools
```

## EDB PostgreSQL
Koneeseen asennettiin PostgreSQL verio 11 jakelun virallisesta repositoriosta.

```
su
apt-get install postgresql-11
```

## Asennushakemistot
Tietokantapalvelimen asennushakemisto on ``` usr/share/postgresql/11/ ```

etc/postgresql/11/main/pg_hba.conf tiedostoon lisättiin seuraavat kaksi riviä
```
# Allow local area network connections to all databases
host	all		all		192.168.222.0/24	md5
```
Palvelimen varsinainen verkkokortti otetaan käyttöön `postgresql.conf` -tiedostossa. Jakelun versiossa ainoastaan loopback-osoite on käytetössä. Tiedostoon lisätään rivi, jolla palvelin saadaan kuuntelemaan kaikkia verkkokortteja.

```
listen_addresses = '*'
```

## PgAdmin4 pääkäyttötyökalu
Koneeseen asennettiin PgAdmin 4 sekä apache 2 web-palvelin

Asennusksessa otettiin käyttöön erillinen repositorio ja siihen liittyvä salausavain:

```
su
apt-get install curl ca-certificates gnupg
curl https://www.postgresql.org/media/keys/ACCC4CF8.asc | apt-key add -
```
Lisäyksen jälkeen muokattiin `pgd-list`-tiedostoa komennolla
```
nano /etc/apt/sources.list.d/pgdg.list
```
Tiedostoon lisättiin rivi 
```
deb http://apt.postgresql.org/pub/repos/apt/ buster-pgdg main
```
Tämän jälkeen seuraavan vaiheen onnistumiseksi, tuli suorittaa seuraavat komennot:

```
su
apt-get update
apt-get install pgadmin4  pgadmin4-apache2
```

pgAdmin4 sähköpostiksi määritettiin postgres@localhost

## PgAdmin4 pääkäyttäjän salasanan määritteleminen

PgAdmin4:n pääkäyttäjän, ```postgres```, salasana jouduttiin määrittelemään asennuksen jälkeen seuraavalla tavalla :
```
su
sudo su - postgres
psgl -c "alter user postgres with password 'StrongPassword'"
```
## Webmin:in asennus
Webmin, eli palvelimen hallintatyökalu.
Asennus suoritettiin APT-asennuksena, joka tehtiin seuraavasti:
Aloitimme asennuksen lisäämällä `/etc/apt/sources.list` tiedostoa lisäämällä siihen rivi:
`deb https://download.webmin.com/download/repository sarge contrib`

Tämän jälkeen noudettiin ja asennettiin GPG-avain, jolla repositorio on on allekirjoitettu, seuraavilla komennoilla :
```
cd /root
wget https://download.webmin.com/jcameron-key.asc
apt-key add jcameron-key.asc
You will now be able to install with the commands :
apt-get install apt-transport-https
apt-get update
apt-get install webmin
```
Tämän jälkeen tarkistimme päivitykset komennolla `apt-get update `, jonka jälkeen järjestelmä uudelleen käynnistettiin.

Ohjelmisto kuuntelee TCP-porttia 10000. Liikenne tapahtuu HTTPS-protokollalla.

## PostGIS-paikkatietolaajennus
Paikkatietokyselyjen ja funktioiden käyttö edellyttää PostGIS-laajennuksen asentamisen.

```
apt-get update
apt-get install postgis postgresql-11-postgis-2.5
```