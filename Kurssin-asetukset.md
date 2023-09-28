**Opettajien** näkymässä pääsee päävalikon kautta yksittäisen kurssin asetusnäkymään klikkaamalla **Kurssin asetukset**-painiketta. Tällä hetkellä kurssin asetuksissa on mahdollista lisätä kysymyslomakkeelle vapaamuotoinen ohjeistus, lisätä tai muokata kysymyslomakkeen lisäkenttiä, import/export UKK:ita, import/export kurssin asetukset ja kutsua ulkopuolisia käyttäjiä kurssille.

## Kysymysten lisäohje opiskelijoille

Järjestelmässä on mahdollista kirjoittaa opiskelijoille laajempi ohjeistus kysymyslomakkeen täyttämiseksi, joka näkyy [uuden kysymyksen luomisnäkymässä](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Yksitt%C3%A4isen-kysymyksen-n%C3%A4kym%C3%A4) viestikentän alapuolella.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/a1b19eea-575a-44ea-bde4-13fb6fd8769b)

Opettaja voi kirjoittaa vapaamuotoisen ohjetekstin ja klikkaamalla **Tallenna**-painiketta, järjestelmä tallentaa syötetyn ohjetekstin.

## Lisäkenttien lisääminen ja muokkaaminen

Jokaisella kurssilla on mahdollista muokata kysymyslomakkeen lisäkenttiä. Oletuksena kysymyslomakkeella ei ole yhtäkään lisäkenttää. Jokaisessa kysymyksessä on aina otsikko ja viesti, joita ei voi muokata. Tässä näkymässä opettajat voivat lisätä uusia lisäkenttiä tai muokata jo olemassa olevia lisäkenttiä. Uudet ja muokatut lisäkentät tulevat käyttöön aina uusille kysymyksille ja vanhat kysymykset käyttävät niitä lisäkenttiä, jotka niille on määritelty sillä hetkellä.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/3c400342-62e0-4e0a-88a3-3bf5f586b133)

Opettajat voivat lisätä uusia kenttiä klikkaamalla **Lisää kenttä**-painiketta. Opettajat voivat myös muokata olemassa olevaa lisäkenttää painamalla halutun lisäkentän otsikon rivin oikeasta reunasta __kynä__-ikonia. Lisäkenttien järjestystä voi myös muuttaa ottamalla kiinni halutun lisäkentän otsikon rivin oikeasta reunasta löytyvästä __raahaus__-ikonista ja siirtämällä lisäkentän haluttuun kohtaan listassa. Tehtyjen muutosten tallentaminen onnistuu klikkaamalla **Tallenna**-painiketta.

### Yksittäisen lisäkentän asetusnäkymä

Yksittäisen lisäkentän asetusnäkymään pääsee joko muokkaamalla olemassa olevaa lisäkenttää tai kun haluaa luoda uuden lisäkentän.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/98ad7977-5435-4581-853f-b10fa89d8ff8)

Yksittäisen lisäkentän asetusnäkymässä opettajat voivat lisätä lisäkentille seuraavat asiat:
* Lisäkentän nimi.
* Monivalinta-checkbox, eli tarjoaako lisäkenttä valmiiksi erilaisia vastausvaihtoehtoja käytettäväksi alasvetovalikossa. Näistä huolimatta kysyjä **VOI AINA** syöttää oman vastauksen käsin.
* Info-teksti, joka näytetään kysymyksen luomisnäkymässä lisäkentän vieressä vihjeenä _kysymysmerkki_-ikonin yhteydessä.
* Pakollinen-checkbox, eli täytyykö kysyjän täyttää kenttä, jotta kysymyksen voi lähettää.
* Esitäytettävä-checkbox, eli asettaako järjestelmä automaattisesti edellisen vastauksen lisäkentän vastauskenttään. Tästä huolimatta kysyjä **VOI AINA** muuttaa vastaustaan. Tämä toiminto voi olla hyödyllinen esimerkiksi silloin, kun käyttäjän GitHub repon linkki halutaan liittää kysymykseen mukaan ja se pysyy läpi kurssin samana.

Näiden alapuolelta löytyy **Peru**-painike, jolla tehdyt muutokset unohdetaan ja käyttäjä palaa takaisin kurssin asetusnäkymään. Sekä **Lähetä**-painike, jota klikatessa lisäkentän asetukset tallennetaan.

Luodun lisäkentän voi poistaa klikkaamalla näkymän oikeassa yläreunassa olevaa **Poista**-painiketta.

## Kurssin siirtäminen

Kurssin siirtäminen osiosta löytyvät työkalut kurssille lisättyjen UKK:iden ja asetusten lataaminen tiedostona järjestelmästä tietokoneelle ja tietokoneelta järjestelmään. Tämä mahdollistaa UKK:iden ja kurssin asetusten varmuuskopioimisen sekä siirtämisen kurssilta toiselle.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/a405ec70-14a3-45bb-ac2d-2c17361106f4)

Kurssille lisätyt UKK:t ja kurssin asetukset voi ladata omalle tietokoneelle JSON-muodossa klikkaamalla **Lataa tiedostona**-painiketta. Molemmille tiedostoille on näkymässä omat painikkeet. Tietokoneelle ladatun JSON-tiedoston taas voi lisätä kurssille klikkaamalla **Lisää tiedostosta**-painiketta ja valitsemalla omalta tietokoneelta lisättävän JSON-tiedoston. 

**HUOM!** Tiedoston **TÄYTYY** sisältää oikeaa dataa, jotta tämä toiminto toimii. Eli varmista, että lataat järjestelmää oikeaa tiedostoa!

### UKK:iden lataamis- ja lisäystoiminto

UKK:iden lataamistoiminto lataa **KAIKKI** kurssin UKK:t sisältäen niihin liittyvät lisäkentät arvoineen, mutta **EI** sisällä liitetiedostoja. UKK:iden lisäämistoiminto lisää UKK:t sellaisenaan kurssialueelle ja näyttää niihin liitetyn otsikon, kysymyksen ja vastauksen sekä mahdolliset lisäkentät arvoineen. Jos haluat lisäämisen jälkeen muokata tai poistaa UKK:ita, niin voit tehdä sen [yksittäisen UKK:n näkymässä](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Yksitt%C3%A4isen-UKK:n-n%C3%A4kym%C3%A4) samalla tavalla, kuin muidenkin UKK:iden kanssa.

**HUOM!** UKK:iden mukana tulleita lisäkenttiä ei kuitenkaan lisätä järjestelmään siten, että ne olisivat käytettävissä lisäkenttäasetuksissa tai yksittäisen kysymyksen näkymässä.

### Kurssiasetusten lataamistoiminto

Kurssiasetusten lataamistoiminto lataa avoinna olevan kurssin **KAIKKI** lisäkentät asetuksineen sekä kysymyslomakkeelle lisätyn vapaamuotoisen ohjetekstin. Kurssiasetusten lisäämistoiminto lisää lisäkentät asetuksineen sekä kysymyslomakkeen kuvauksen sellaisenaan kurssille ja ne ovat sen jälkeen muokattavissa kurssin asetuksissa.

## Ulkoisen käyttäjän kutsuminen kurssille

Kurssilla opettajan roolissa oleva käyttäjä voi kutsua kurssialueelle ulkopuolisia käyttäjiä, eli sellaisia käyttäjiä, jotka eivät tule kurssialueelle opetusjärjestelmän (esimerkiksi Moodle) kautta. Teknisesti tällä tarkoitetaan käyttäjiä, jotka eivät tunnistaudu järjestelmään LTI-rajapinnan kautta.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/aebed4a0-f959-48ee-9e61-fc506ffacf54)

Kurssilla opettajan roolissa oleva käyttäjä voi lisätä ulkopuolisen käyttäjän kurssille syöttämällä kyseisen käyttäjän sähköpostiosoitteen tekstikenttään ja valitsemalla kentän alapuolelta ulkopuolisen käyttäjän rooliksi joko __opiskelija__ tai __opettaja__. Tämän jälkeen järjestelmä lähettää kyseiseen sähköpostiosoitteeseen erillisen kutsulinkin sisältävän sähköpostiviestin, jota kautta kyseinen ulkopuolinen käyttäjä voi rekisteröityä järjestelmään käyttäjäksi (jos kyseisellä käyttäjällä ei ole vielä tiliä) ja järjestelmä lisää käyttäjän kurssialueelle. Rekisteröitymisnäkymästä ja ulkoisen käyttäjän kirjautumisesta kurssille sisään lisää sivulla [Kirjautuminen ulkoisilla tunnuksilla](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Ulkoinen-k%C3%A4ytt%C3%A4j%C3%A4).

Tämä toiminto on erityisen kätevä seuraavissa tilanteissa:
* Kutsuttava käyttäjä ei pääse syystä tai toisesta tunnistautumaan järjestelmään opetusjärjestelmän kautta.
* Käyttäjälle voidaan luoda erillinen ulkoinen tunnus, jotta järjestelmään ei tarvitsisi mennä opetusjärjestelmän kautta.
* Kurssille halutaan lisätä opetusjärjestelmän ulkopuolinen käyttäjä, esimerkiksi yrityksen edustaja työharjoittelukurssin yhteydessä.

Tässä toiminnossa on kuitenkin rajoitteita, jotka kannattaa ottaa huomioon:
* Järjestelmä ei tällä hetkellä tue rekisteröityneen käyttäjän salasanan nollausta ja käyttäjänimen tai sähköpostiosoitteen muuttamista.
* Järjestelmässä ei tällä hetkellä ole mitään näkymää, josta opettaja näkee kurssille lisätyt ulkoiset käyttäjät, eikä opettaja voi poistaa näitä käyttäjiä kurssilta.

Jos toimintoa käyttäessä tulee ongelmia yllä mainittujen rajoitteiden kanssa, niin ole yhteydessä järjestelmän ylläpitäjiin!