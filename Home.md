Tukki-tikettijärjestelmä on [Digivertaisverkko](https://www.oamk.fi/fi/tutkimus-ja-kehitys/tki-ja-hanketoiminta/hankkeet/digivertaisverkko)-hankkeen yhteydessä toteutettu tekninen työkalu, jonka tarkoituksena on tarjota opiskelijoille mahdollisimman matalan kynnyksen väylä kysyä kurssiin liittyviä kysymyksiä opettajilta. Jokainen lähetetty kysymys toimitetaan ainoastaan kaikille kurssin opettajille, jotka voivat sitten vastata kysymykseen joko yleisesti kommentoiden, pyytäen lisätietoa tai tarjoamalla ratkaisuehdotuksen. Digivertaisverkko on Euroopan sosiaalirahaston rahoittama hanke, joka on toteutettu Oulun Yliopiston ja Oulun Ammattikorkeakoulun yhteistyönä.

Tämän lisäksi järjestelmän avulla opettajat voivat luoda usein kysyttyjä kysymyksiä vastauksineen kurssille, jotka ovat näkyvillä kaikille kurssin osallistujille. Tämä mahdollistaa sen, että opettajat voivat helposti tarjota vastauksia kurssilla eniten askarruttaviin kysymyksiin, ja opiskelijat löytävät ne mahdollisimman helposti.

Järjestelmä mahdollistaa myös opettajille helpon tavan seurata opiskelijoiden tekemien kysymysten tilaa. Eli järjestelmä kokoaa kaikki opiskelijoiden luomat kysymykset yhteen paikkaan, josta kaikki opettajat löytävät ne helposti. He voivat myös nähdä helposti, jos joku on jo vastannut johonkin kysymykseen tai jos on tullut uusia kysymyksiä, joihin ei ole vielä vastattu ollenkaan. Näin vältetään päällekkäiset vastaukset ja varmistetaan samalla, että jokaiselle opiskelijalle on vastattu.

Järjestelmään on toteutettuna tällä hetkellä seuraavat ominaisuudet:
* Opiskelijoille ja opettajille mahdollisuus lukea kysymyksiä. Kysymyksiin voi liittää myös liitetiedostoja. Kysymyksen kysyjä voi myös muokata kysymystään jälkikäteen sekä poistaa sen halutessaan, jos kysymykseen ei ole lisätty kommentteja.
* Opiskelijoille mahdollisuus lähettää kysymys kurssin opettajille. Kysymys on näkyvillä ainoastaan kurssin opettajille, eli muut kurssin opiskelijat eivät voi nähdä toistensa kysymyksiä. Opettajat sen sijaan näkevät kaikkien kurssin osallistujien kysymykset.
* Opettajille mahdollisuus vastata opiskelijan kysymykseen yleisesti kommentoiden, pyytäen lisätietoa tai tarjoamalla ratkaisuehdotuksen. Opiskelijoille on ainoastaan mahdollista lisätä vastaus.
* Opettajille mahdollisuuden lisätä usein kysytyn kysymyksen, joka on näkyvillä kaikille kurssille osallistujille. Usein kysytyn kysymyksen voi luoda joko tyhjästä, tai vaihtoehtoisesti käyttää opiskelijan luomaa kysymystä pohjana. Opettajat voivat myös muokata ja poistaa usein kysyttyjä kysymyksiä.
* Opettajat voivat lisätä haluamiaan lisäkysymyksiä kysymyslomakkeelle ja asettaa niihin vastausvaihtoehtoja.
* Järjestelmässä on tuki usealle eri käyttöliittymän kielelle. Tällä hetkellä tuettuna on suomi ja englanti.
* Järjestelmä lähettää automaattisesti sähköposti-ilmoituksia.
* Kysymyksen tila on toteutettu, eli tila seuraa kysymyksen reaaliaikaista tilaa.
* Järjestelmään voi kirjautua käyttämällä järjestelmää Moodlen kautta ulkoisena työkaluna, jolloin käyttäjien ei tarvitse luoda ja muistaa omia henkilökohtaisia tunnuksiaan, vaan tunnistautumiseen käytetään Moodlesta saatuja tietoja. Tämän lisäksi järjestelmä ohjaa käyttäjän oikealle kurssialueelle automaattisesti.

## Käyttöliittymä yleisesti

Järjestelmän [Aloitusnäkymä](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Aloitusn%C3%A4kym%C3%A4), kun järjestelmän avaa Moodlen kautta:

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/626dbbf3-8791-476a-89d5-8f81b44f7349)

Käyttöliittymän yläreunassa on sininen palkki, jossa vasemman laidan Tukki-logoa klikkaamalla pääsee aina kurssin aloitusnäkymään. Aloitusnäkymään pääsee myös klikkaamalla käyttöliittymästä löytyvää "**Alkuun**"-painiketta.

Oikeassa laidassa on valikkoikoni ja käyttäjän senhetkinen rooli järjestelmän sisällä. Valikkoikonia klikkaamalla avautuu valikko, josta löytyy:
- Painike järjestelmän avaamiseksi uuteen erilliseen välilehteen. **Ainoastaan upotusnäkymässä.**
- Kielen vaihtaminen englannin- ja suomen kielen välillä.
- [Profiilisivu](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Profiilisivu)
- [Kurssin asetukset](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Kurssin-asetukset). **Ainoastaan opettajien näkymässä.**
- Painike ulos-/sisäänkirjautumista varten. **Ainoastaan uuden välilehden näkymässä.** Sisäänkirjautuminen toimii, jos käyttäjällä
on [ulkoiset tunnukset](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Kirjautuminen-ulkoisilla-tunnuksilla) käytössään.

**Uuden välilehden** näkymä on lähes identtinen **upotuksessa** olevan näkymän kanssa. Uuden välilehden näkymässä kurssin nimi on aina esillä jokaisessa näkymässä sekä oikean yläkulman valikkoikoni korvautuu profiili-ikonilla ja roolin lisäksi käyttäjän nimikin on nähtävillä.

Järjestelmän alatunnisteessa on myös linkki **tietosuojaselosteeseen**, josta löytyy tietoa järjestelmän keräämästä datasta ja miten sitä käytetään.

Järjestelmässä on destruktiivisia operaatioita, esimerkiksi kysymyksen poistamista, varten sellainen toiminto, että käyttäjän on klikattava kaksi kertaa painiketta suorittaakseen operaation. Ensimmäinen painallus muuttaa painikkeen tekstiä ja väriä, muttei suorita itse operaatiota. Toinen painallus suorittaa operaation.

Myös näkymästä poistuminen vaatii varmistuspainalluksen, jos näkymässä on tallentamatonta tietoa. Esimerkiksi jos käyttäjä on aloittanut kysymyksen kirjoittamisen ja klikkaa **Alkuun**-painiketta, niin järjestelmä varmistaa käyttäjältä, että onko tämä varmasti poistumassa näkymästä.

## Ensimmäinen kirjautuminen

Kun järjestelmän avaa oppimisjärjestelmän (esimerkiksi Moodlen) LTI-rajapinnan kautta, niin käyttäjälle esitetään uuden tilin luomisnäkymä:

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/e59f49e2-d470-4196-b16b-2125294b82cf)

Näkymässä kerrotaan lyhyesti käyttäjälle, että mitä dataa käyttäjästä tallennetaan järjestelmään ja pyydetään tutustumaan tietosuojaehtoihin. Käyttäjä voi tässä vaiheessa päättää, että luoko itselleen tilin järjestelmään vai haluaako käyttää järjestelmää ilman järjestelmän sisäistä tiliä.

Järjestelmä vaatii käyttäjätilin luomisen, jotta kaikki järjestelmän toiminnot olisivat käytettävissä. Tiedot käyttäjätilin luomista varten tulee oppimisjärjestelmästä (esimerkiksi Moodlesta) LTI-rajapinnan kautta. Käyttäjälle luodaan tili, kun **Luo tili**-painiketta klikataan. Tämän jälkeen järjestelmään pääsee käsiksi ainoastaan oppimisjärjestelmän kurssialueen kautta ilman erillisiä tunnuksia.

Jos käyttäjä ei kuitenkaan halua luoda tiliä järjestelmään, niin käyttäjä voi klikata **Jatka kirjautumatta**-painiketta. Tällöin järjestelmässä näkee ainoastaan usein kysytyt kysymykset eikä järjestelmän kautta voi kysyä opettajilta kysymyksiä. Lisäksi painikkeen klikkaaminen aiheuttaa sen, ettei kyseiselle käyttäjälle näytetä enää tilin luomisnäkymää. Jos käyttäjä tässä tilanteessa kuitenkin haluaa luoda käyttäjätunnuksen, niin aloitusnäkymässä on usein kysyttyjen kysymysten listan yläpuolella painike **Luo tili**, jota klikkaamalla käyttäjälle näytetään yllä oleva näkymä uudelleen ja tilin luominen onnistuu sitä kautta tavallisesti.
