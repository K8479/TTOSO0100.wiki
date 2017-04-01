## Uloskirjautumis testi

### Testitapaus ID: Test003
*  Testitapauksen suunnittelija: Roni
*  Testitapauksen hyväksyjä: Roni
*  Luontipvm : 30.03.2017
*  Versio 0.1  30.3.2017 - Roni - testitapus tehty

### Testin kuvaus
Kirjaudutaan ulos käyttäjältä.
### Testin tavoite
Testataan, että uloskirjautuminen onnistuu oikein ja ettei tiliin pääse enää käsiksi ilman uudelleen kirjautumista
### ALkutilanne
Käyttäjän etusivulla, Työt tallennettu ja raportit lähetetty, valmiina kirjautumaan ulos.
### Testiaskeleet

toistetaan eri tunnuksia useita kertoja.

|Testiaskel|Arvioitu tulos|
|:---------|-------------:|
|Kirjaudu ulos|Sivu ohjautuu takaisin kirjautumis sivulle|
|Paina edellinen|ei pääsyä käyttäjän tietoihin|
|Toista edellisen painaminen kunnes selain menee alkutilaan|Ei päästä käyttäjän aikana olleisiin tiloihin|

### Huomio testissä

* Huomioi: Wiresharkissa edestakaisin menevät tiedot
### Testin tulos
Uloskirjautuminen onnistuu joka kerta ja käyttäjän tietoihin ei pääse enää käsiksi.
