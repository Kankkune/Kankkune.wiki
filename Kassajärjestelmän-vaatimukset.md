# Mitä toimintoja järjestelmältä vaadimme

Tarvittavat ominaisuudet

### Varastokirjanpito
- Tuotteiden syöttäminen varastoon käsin ja viivakoodilla
- Myytyjen tuotteiden vähentäminen suoraan varastoarvosta
- Inventaarioraportointi
- Raporttien tulostus ihmiselle selkeästi luettavassa muodossa
- Inventaariota varten yhteensopivuus inVis-softalle

### Myyntierittely
- tuotteittain
- verokannoittain
- tuntien
- päivämäärien
- kuukausien
- vuosien
- kellonaikojen mukaan

- Eri verokantojen erittely, laskenta ja kirjaus

- Tuotteiden yhdistäminen yhdeksi tuotteeksi, Ns. combotoiminto, Näistä täytyy osata erotella eri verokannat samalle kuitille.

### Myynnin ulkopuoliset toiminnot
- Työvurosuunnittelu
- työaikakirjanpito
- automaattinen palkanlaskenta
- raportointi.
- Puolivuosi-ilmoituksen tietojen haku
     - Oluen myynti, muiden alkoholituotteiden myynti, tehdyt tunnit, työntekijöiden määrä etc
- Myyntipäivän päättymisen säätäminen aukioloaikojen mukaan


### Myyntityössä tarvittavat toiminnot
- kuittien tulostus
- keittiöbongien tulostus
- Pöytänumerointi
- pöytien yhdistäminen mahdollisissa siirtotilanteissa
- pöytien avaaminen
- pöytien jako istumapaikkojen mukaan
- Istumapaikkojen yhdistäminen laskulle
- kertoimet tuotteille ( numero + tuote = x tuotetta) (esim 9 + jaloviina = 9 x jaloviina)
- yksittäisen rivin korjaus / poistaminen
- päätetyn laskun avaaminen ja korjaus
- laskun mitätöinti / palautus
- Asiakasnäyttö
- juokseva yksilöivä numero laskulle muodossa yyyy/mm/dd-nnnn (nnnn = järjestysnumero) (2020/02/13-0001)
    - Oletusarvoksi saman päivän aikana päätetyille ja haetuille laskuille tulee riittää vain järjestysnumero, vanhemmat haetaan koko numerolla
- jos 9999 laskua ei riitä päivää kohden, lisätään tunnisteen perään merkki A, B jne.
- Laskujen tulee tallentua yksilöinä päiväkohtaiseen pakattuun tiedostoon, josta tarvittaessa voidaan myös käsin hakea ja tarkastella laskuja.
- Useamman päätelaitteen järjestelmässä yksilöivään numeroon lisätään laitenumero, jolloin se muuttuu muotoon 2020/02/13-01-0001, näin laskun ja kauppatapahtuman jäljittäminen on helpompaa.

### Laskuun tulostettavat tiedot
- Toimipaikka
- Y-tunnus
- Kellonaika yyyy/mm/dd/hh/mm/ss (2020/02/13 13:37:51)
- verokannat
- verojen määrät
- loppusumma
- maksutapa
- vastaanotetun rahan määrä
- vaihtorahan määrä
- yksilöintinumero

### Muita tarvittavia toimintoja
- Hintaryhmät
- Prosentuaalinen alennus
- tuotteiden ryhmittäminen
- ryhmien sisäiset ryhmitykset (Oluet -> Tuontioluet -> Belgialaiset)
- Tuotehaku
- Tuoteryhmähaku
