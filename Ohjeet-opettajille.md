# 1. Aloitusnäkymä

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/8ff28c57-c8a4-4fdc-b1af-4d1cca0f4bc1)

Kun käyttäjä käynnistää järjestelmän, niin käyttäjä ohjataan automaattisesti oikean kurssin aloitusnäkymään. Eli sen kurssin, johon järjestelmä on lisätty ulkoisena työkaluna. Kyseisessä näkymässä näkyvät **kurssilla esitetyt kysymykset**, kurssilla **usein kysytyt kysymykset** sekä ohjeet ja linkki palautteen antamista varten. Kurssilla esitetyt kysymykset ovat opiskelijoiden lähettämiä kysymyksiä, kun taas usein kysytyt kysymykset ovat opettajien itsensä lisäämiä kysymyksiä sisältäen vastauksen niihin.

Aloitusnäkymän listassa näkyvät esitetyt kysymykset koostuvat neljästä sarakkeesta: 
1. Kysymyksen senhetkinen tila
2. Kysymyksen otsikko
3. Kysymyksen lähettäjä
4. Päivämäärä, jolloin kysymys on luotu

Alemmassa listassa näkyvät usein kysytyt kysymykset koostuvat kolmesta sarakkeesta:
1. Kysymyksen otsikko
2. Päivämäärä, jolloin kysymys on lisätty
3. Kysymyksen tyyppi

Sarakkeen otsikkoa klikkaamalla käyttäjä voi päättää, että minkä perusteella kysymykset järjestetään listassa. Yksittäisten kysymysten lista on oletuksena järjestetty kysymyksen alkuperäisen luontipäivämäärän mukaan. Usein kysyttyjen kysymysten lista on oletuksena järjestetty kysymyksen tyypin perusteella.

Yksittäisen kysymyksen sekä usein kysytyn kysymyksen saa auki, kun halutun kysymyksen otsikkoa klikkaa listassa.

Käyttöliittymän oikeassa yläkulmassa on painike ”**Avaa uudessa välilehdessä**”, joka avaa järjestelmän uuteen välilehteen pitäen käyttäjän kirjautuneena sekä avaamalla saman sivun, jossa käyttäjä oli painiketta painaessa. Tämä ominaisuus on tarkoitettu helpottamaan tilanteita, jossa Moodlessa oleva upotus ei varaa riittävästi tilaa järjestelmän sujuvaa käyttöä varten.

# 2. Yksittäisen kysymyksen näkymä

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/c0525a3a-203b-49f5-b90e-08097482295a)

Kun on klikannut haluttua kysymystä, niin ruudulle avautuu kyseisen kysymyksen tarkemmat tiedot. Sivulla näkyvät kysymyksen otsikko, tila ja viesti. Näiden tietojen alapuolella on kysymykseen liittyvä viestiketju kysymyksen kysyneen opiskelijan ja kurssin opettajien välillä. Kommenteissa opettaja voi **kommentoida**, **pyytää lisätietoa** tai tarjota **ratkaisuehdotuksen** kysymykseen. Nämä näkyvät yllä olevassa kuvassa valintapainikkeina kommenttikentän alapuolella.

Yllä olevassa kuvassa näkyy korostettuna opettajan antama ratkaisuehdotus opiskelijan kysymykseen. Kommenttien alapuolella on tekstinsyöttöä varten laatikko uuden kommentin lisäämistä varten. Näkymässä on myös ”**Alkuun**” painike, jolla pääsee kurssin päänäkymään. Lisäksi opettajien näkymästä löytyy ”**Kopioi UKK:ksi**” painike, jonka avulla opettaja voi tehdä opiskelijan kysymyksestä uuden usein kysytyn kysymyksen. Painike avaa uuden usein kysytyn kysymyksen luontinäkymän, jossa kentät on esitetäytetty opiskelijan lähettämän kysymyksen tiedoilla sekä valmiiksi valittuna vastauksena viimeisin opettajan tarjoama ratkaisuehdotus. Näkymässä näkyy myös koko alkuperäinen kysymys kommentteineen, joten opettajan on helpompi palata takaisin alkuperäisen kysymyksen tietoihin vaihtamatta näkymää erikseen. Alkuperäisen kysymyksen kysyjän ja vastauksen antaneen opettajan nimeä ei julkaista uuden usein kysytyn kysymyksen yhteydessä.

Kysymyksen kysyjälle on näkyvillä painikkeet ”**Muokkaa**” ja ”**Poista**”. Muokkaaminen avaa näkymän, jossa kysymyksen sisältöä voi muokata vapaasti, pois lukien liitetiedostojen lisääminen ja poistaminen. Poista painikkeella luodun kysymyksen voi poistaa, jos kysymykseen ei ole lisätty kommentteja.

## 2.1. Kysymyksen tila

Kysymyksen senhetkinen tila näkyy aloitusnäkymän listassa, sekä ratkaisuehdotus -tyyppinen kommentti näkyy myös kyseisen kommentin yhteydessä. Tällä hetkellä kysymyksellä voi olla viisi eri tilaa:
1. Lähetetty
2. Luettu
3. Kommentoitu
4. Lisätietoa pyydetty
5. Ratkaistu

Kysymyksen tila on aina aluksi **lähetetty**, kun opiskelija on lähettänyt kysymyksen järjestelmään. Kysymyksen tila muuttuu automaattisesti **luettu **tilaan, kun joku kurssin opettajista on avannut kysymyksen ensimmäisen kerran. Tämän jälkeen kysymyksen tila muuttuu kommentoinnin perusteella.

Kun opettaja vastaa kysymykseen, niin hän voi samalla määritellä kommentin tyypin: **kommentti**, **lisätietoa tarvitaan** tai **ratkaisuehdotus**. Kommentin tyypin määrittely muuttaa samalla myös kommentin tilaa. Kommentti tyyppi muuttaa kysymyksen tilan kommentoiduksi. Lisätietoa tarvitaan muuttaa tilan lisätietoa pyydetyksi. Ratkaisuehdotus taas muuttaa tilan ratkaistuksi. Opiskelijalle ei ole tällaista ominaisuutta heidän omassa näkymässään.

Jos opiskelija kommentoi tämän jälkeen itse kysymykseen, niin tällöin kysymyksen tila muuttuu takaisin lähetetty tilaan. Tämä tapahtuu joka kerta, kun opiskelija lisää kysymykseen uuden kommentin.

## 2.2. Kommentointi

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/c62008c8-30f7-4871-b5d7-9175e401cf7e)

Viestiketjun jälkeen tulee tekstikenttä minkä avulla on mahdollista lisätä uusi kommentti viestiketjuun painamalla ”**Lähetä**”- nappia. Kommentin lähettäminen onnistuu vain, jos tekstinsyöttökentässä on sisältöä. Järjestelmässä on toteutettuna monipuoliset ominaisuudet omaava tekstinsyöttö. Tekstinsyöttökenttään voi kirjoittaa puhdasta perustekstiä tai kopioida tekstiä toisesta lähteestä sisältäen lähdetekstin muotoilut. Tekstinsyöttökenttä mahdollistaa myös seuraavat mahdollisuudet tekstin muotoilemiseen työkalupalkin kautta (vasemmalta oikealle):
1. Tekstin lihavointi
2. Tekstin kursivointi
3. Tekstin alleviivaus
4. Tekstin yliviivaus
5. Tekstin muotoilun muuttaminen koodityyppiseksi. Tarkoitettu korostamaan lyhyitä koodinpätkiä.
6. Tekstin lohkolainaus
7. Järjestetty lista
8. Järjestämätön bullettilista

## 2.3. Lähdekoodin lisääminen kommenttiin

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/12150624-0c44-475e-9d24-638493baf689)

Lähdekoodin kirjoittaminen kommenttikenttään vaatii sen, että käyttäjä painaa ”Lähdekoodi” painiketta työkalupalkista. Tämä muuttaa editorin tilan perinteisestä rikkaan tekstin editorista lähdekoodieditoriksi kyseisessä tekstikappaleessa, joka on rajattu katkoviivalla. Kyseisen alueen sisälle kirjoitettu javascript koodi muotoillaan automaattisesti helpottamaan kommentin lukijaa.

Lähdekoodin lisäämisen tilasta pääsee pois kolmella eri tavalla.
1. Käyttäjä voi klikata ”Lähdekoodi” -painiketta. **HUOM!** Tämä poistaa kokonaan lähdekoodin muotoilut KOKO katkoviivoin rajatulta alueelta.
2. Käyttäjä voi käyttää Control + ENTER pikanäppäintä poistuakseen lähdekoodin muokkaustilasta.
3. Käyttäjä voi klikata rajatun lähdekoodialueen alapuolelta, jolloin sinne tulee näkyville kursori. Kursorin muoto riippuu selaimesta. Esimerkiksi Microsoft Edge -selaimella esiin tulee tavallinen kursori sekä alaviiva alla olevan kuvan mukaisella tavalla. Kursorin tullessa näkyviin voi käyttäjä alkaa kirjoittamaan tavalliseen tapaan tekstiä ja se tulee lähdekoodialueen alapuolelle.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/b564f6fa-5f6d-4dd9-993d-49e1b438c6b1)

Tällä hetkellä toiminnallisuudessa on kolme rajoitetta:
1. Tällä hetkellä tuettuna on ainoastaan Javascript.
2. Jos käyttäjä on kirjoittanut ”Lähdekoodi” alueelle useamman rivin koodia ja painaa uudelleen ”Lähdekoodi” nappia tarkoituksenaan poistua siitä tilasta, poistaa editori Lähdekoodi muotoilun kokonaan käytöstä rajatulla alueella olevalta lähdekoodilta.

## 2.4. Liitteiden lisääminen viestiin

Järjestelmä tukee erillisten liitetiedostojen lisäämistä uusiin kysymyksiin, uusiin usein kysyttyihin kysymyksiin sekä yksittäisiin kommentteihin. Liitetiedostoilla on 100 megatavun kokorajoitus. Liitetiedostojen lisääminen onnistuu painamalla viestikentän alapuolella olevaa ”**Liitä tiedostoja**” painiketta. Liitteitä voi lisätä ja poistaa niin pitkään, kun ei ole vielä lähettänyt viestiä. Viestin lähettämisen jälkeen liitteitä ei voi enää lisätä eikä poistaa, eli esimerkiksi usein kysytyn kysymyksen muokkaamisen yhteydessä liitetiedostoja ei voi enää lisätä eikä poistaa.

# 3. Yksittäisen usein kysytyn kysymyksen näkymä

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/f5632fb2-9961-4f33-b908-d15e67551e37)

Yksittäisen usein kysytyn kysymyksen saa auki, kun haluttua kohdetta klikkaa hiirellä. Klikkauksen jälkeen sivulle aukeaa näkymä missä näkyvät kysymyksen otsikko, tehtävä, ongelman tyyppi, itse kysymys ja opettajan määrittelemä vastaus. Näkymässä on myös ”Alkuun” painike, jolla pääsee takaisin aloitusnäkymään.

Opettajille on myös näkyvillä ”**Muokkaa**” painike, joka avaa uuden usein kysytyn kysymyksen luontinäkymän, jossa on kentät valmiiksi täytettynä muokattavan UKK:n kenttädatalla. Näkymästä löytyy myös ”**Poista**” painike, jonka avulla avattu yksittäinen UKK voidaan poistaa.

Lisäksi näkymässä on ”**Kopioi linkki**” painike, jonka avulla avatun yksittäisen UKK:n linkki voidaan kopioida leikepöydälle, jos siihen halutaan linkata jostain muualta. Tämä toiminnallisuus on erityisen kätevä, kun järjestelmää käytetään upotuksena Moodlessa.

# 4. Uusi kysymys -näkymä

Kun käyttäjä haluaa lisätä uuden kysymyksen, niin se onnistuu painamalla “**Uusi Kysymys**”- nappia. Napin painaminen aukaisee käyttäjälle uuden sivun mihin syötetään kysymyksen tiedot.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/351af57e-147b-47d7-bd8d-ce6715311350)

Uuden kysymyksen luomiseen tarvitsee täyttää neljä eri tekstikenttää: 
1. Otsikko 
2. Tehtävä 
3. Ongelman tyyppi 
4. Viesti
Kysymys lähetetään painamalla “**Lähetä opettajille**” nappia, kunhan käyttäjä on laittanut sisältöä vaadittuihin tekstikenttiin. Kun uusi kysymys on lähetetty, niin käyttäjä ohjataan takaisin aloitusnäkymään.

# 5. Uusi UKK -näkymä

Kun opettaja haluaa lisätä uuden kysymyksen, niin se onnistuu painamalla “**Uusi UKK**”- nappia. Tämä toiminto on käytettävissä ainoastaan opettajilla. Napin painaminen aukaisee käyttäjälle uuden sivun mihin syötetään kysymyksen tiedot. 

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/ecd913ee-26de-4eb7-945d-4eb0f05117b2)

Uuden kysymyksen luomiseen tarvitsee täyttää neljä eri tekstikenttää: 
1. Otsikko 
2. Tehtävä 
3. Ongelman tyyppi 
4. Viesti
Kysymys lähetetään painamalla “**Julkaise**” nappia, kunhan käyttäjä on laittanut edes jotain sisältöä vaadittuihin tekstikenttiin. Kun uusi kysymys on lähetetty, niin käyttäjä ohjataan takaisin aloitussivulle eli kysymysten listausnäkymään.

Toinen tapa tehdä uusi usein kysytty kysymys on luoda uusi UKK käyttäen pohjana opiskelijan aiemmin kysymää kysymystä. Tämä tapahtuu avaamalla haluttu opiskelijan kysymä kysymys ja painamalla ”**Kopioi UKK:ksi**” nappia. Tämän jälkeen käyttäjä ohjataan uuden usein kysytyn kysymyksen luomisnäkymään, jossa on täytettynä valmiiksi UKK:n kentät alkuperäisillä kysymyksen tiedoilla, pois lukien nimitiedot. Tällöin näkymän alaosaan tulee myös esille alkuperäinen kysymys kommentteineen.

# 6. Kurssin asetukset

Opettajien näkymässä pääsee aloitusnäkymän kautta kurssin asetusnäkymään painamalla hammasratasikonia oikeasta yläkulmasta.

## 6.1. Kysymyslomakkeen lisäkenttien asetukset

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/857fe861-af18-4138-9fb8-ec287a50fcc6)

Jokaisella kurssilla on mahdollista muokata uuden kysymyksen lomakenäkymän lisäkenttiä. Jokaisessa kysymyksessä on aina otsikko ja viesti, mutta näiden lisäksi oletuksena on myös erilliset kentät tehtävää ja ongelman tyypin ilmaisemista varten. Mutta opettajat voivat halutessaan muokata olemassa olevia kenttiä tai lisätä uusia tämän näkymän kautta.

Tässä näkymässä opettajat voivat lisätä uusia kenttiä painamalla ”**Lisää kenttä**” painiketta. Opettajat voivat myös muokata olemassa olevaa lisäkenttää painamalla halutun lisäkentän otsikon rivin oikeasta reunasta kynä ikonia. Lisäkenttien järjestystä voi myös muuttaa ottamalla kiinni halutun lisäkentän otsikon rivin oikeasta reunasta löytyvästä raahaus ikonista ja siirtämällä lisäkentän haluttuun kohtaan listassa. Tehtyjen muutosten tallentaminen onnistuu painamalla ”**Tallenna**” painiketta.

## 6.2. Yksittäisen lisäkentän asetusnäkymä

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/3b7311c7-b88a-4792-bfde-f7944516d7ac)

Yksittäisen lisäkentän asetusnäkymään pääsee joko muokkaamalla olemassa olevaa lisäkenttää tai kun haluaa luoda uuden lisäkentän.

* Yksittäisen lisäkentän asetusnäkymässä opettajat voivat lisätä lisäkentille seuraavat asiat:
* Lisäkentän nimi
* Monivalinta -checkbox, eli tarjoaako lisäkenttä valmiiksi erilaisia vastausvaihtoehtoja käytettäväksi. Joka tapauksessa käyttäjä VOI AINA syöttää oman vastauksen käsin
* Info-teksti, joka näytetään kysymyksen luomisnäkymässä lisäkentän vieressä tooltippinä kysymysmerkki-ikonin yhteydessä.
* Pakollinen -checkbox, eli täytyykö kysymyksen luojan täyttää kenttä, jotta tämä voi lähettää kysymyksen

Näiden alapuolelta löytyy ”**Peru**” painike, jolla tehdyt muutokset unohdetaan ja käyttäjä palaa takaisin kurssin asetusnäkymään, sekä ”**Lähetä**” painike, jota painaessa lisäkentän asetukset tallennetaan.
