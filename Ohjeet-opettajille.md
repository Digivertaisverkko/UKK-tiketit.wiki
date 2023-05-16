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
