## Sisäänkirjautumis testi

### Testitapaus ID: Test001
*  Testitapauksen suunnittelija: Roni
*  Testitapauksen hyväksyjä: Roni
*  Luontipvm : 30.03.2017
*  Versio 0.1  30.3.2017 - Roni - testitapus tehty

### Testin kuvaus
Tarkistetaan, että kirjautuminen toimii ja että kirjautujasta riippuen näyttää oikeat tiedot.

### Testin tavoite
Testataan eri oppilas ja opettaja tunnuksilla, että kirjautumiset eivät menee ristiinrastiin ja että opettaja ei saa oppilaan ruutuja auki ja oppilas ei saa opettajan ruutuja auki.

### ALkutilanne
Palvelu päällä, kirjautumissivulla, odottaa syötettä käyttäjänimi kenttään.

### Testiaskeleet

testaa eri tunnuksia.

|Testiaskel|Arvioitu tulos|
|:---------|-------------:|
|Kirjoita tunnukset|Sisäänkirjautuminen onnnistuu|
|Kirjaudu sisään|Tunnuksesta riippuen joko ope tai oppilastila|
|Kirjaudu ulos|Uloskirjautuminen onnistuu|
|Toistoa 3-20|Toimii ilman virheitä|
### Huomio testissä

* Huomioi: Kirjautumisen aikana käyttäjä tunnus ja salasana vastaavat toisiaan.
* Huomioi: Oikea sivu kirjautumisen jälkeen (vastaa opiskelija / opettaja sivua)
* Huomioi: Kirjautumisen aikana kulkeva liikenne Wiresharkissa (Mitä näkyy mitä ei?)
### Testin tulos
Kaikki kirjautumiset menevät oikeille sivuille ja tunnukset toimivat
