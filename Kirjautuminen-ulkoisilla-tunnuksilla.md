Käyttäjät, jotka eivät halua tai voi kirjautua järjestelmään Moodlen kautta, voivat kirjautua käyttäen ulkoisia tunnuksia. Tämä toiminto vaatii sen, että kurssin opettaja on erikseen kutsunut käyttäjän kurssialueelle. Kun opettaja on kutsunut käyttäjän kurssille [kurssin asetusten](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Kurssin-asetukset#ulkoisen-k%C3%A4ytt%C3%A4j%C3%A4n-kutsuminen-kurssille) kautta, niin kutsutulle käyttäjälle tulee annettuun sähköpostiosoitteeseen kutsulinkki, jota kautta järjestelmä luo tunnuksen ja lisää kyseisen tunnuksen kurssialueelle. Jos käyttäjällä on entuudestaan tunnus annetulla sähköpostiosoitteella joko opetusjärjestelmän (esimerkiksi Moodlen) kautta tai ulkopuolisena käyttäjänä, niin järjestelmä pyytää kirjautumaan näillä tunnuksilla sisään ennen kurssialueelle lisäämistä.

Toiminnossa on kuitenkin seuraavat rajoitteet:
* Salasanan nollaaminen ei ole tällä hetkellä tuettuna.
* Käyttäjänimen ja sähköpostiosoitteen muuttaminen ei ole tällä hetkellä mahdollista.
* Jos annetulla sähköpostiosoitteella on jo tunnus luotuna, niin uutta tunnusta ei voi luoda eikä vanhaa tunnusta voi nollata uudelleenkäytettäväksi. Tämä tilanne voi tulla eteen esimerkiksi silloin, jos käyttäjä on aiemmin luonut käyttänyt järjestelmää opetusjärjestelmän kautta. Yksi mahdollinen ratkaisu tähän tilanteeseen on käyttää jotain muuta sähköpostiosoitetta.

Jos näiden rajoitteiden kanssa tulee ongelmia, niin ole yhteydessä sinut kurssille kutsuneeseen opettajaan!

## Rekisteröitymisnäkymä

Rekisteröitymisnäkymään pääsee ainoastaan sähköpostin välityksellä tulleen kutsulinkin avulla. Jos kuitenkin kutsussa olevalla sähköpostiosoitteella on jo olemassa joko ulkoinen tunnus tai LTI-rajapinnan (esimerkiksi Moodlen) kautta luotu tunnus, niin järjestelmä näyttää käyttäjälle kirjautumisnäkymän.

Näkymän yläosassa on pieni ohjeteksti lomakkeen täyttämiseksi. Tekstissä mainitaan kurssin nimi, johon käyttäjä on kutsuttu. Alla olevassa kuvassa käyttäjä on saanut kutsun kurssille "Pilottitesti". Jos käyttäjä ei halua liittyä kurssille, niin tällöin tässä vaiheessa ei tarvitse myöskään tehdä tunnusta. Eli käyttäjä lisätään kurssille **ainoastaan silloin**, kun käyttäjä luo tunnukset.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/9d6417f8-6116-428e-8487-31dd04b252f5)

Rekisteröitymisnäkymässä näkyy esitäytettynä käyttäjän sähköpostiosoite, jota ei voi muuttaa. Tämä on se sähköpostiosoite, johon kutsu tuli. Tämä sähköpostiosoite toimii myös kirjautumisessa käyttäjätunnuksena.

Käyttäjän pyydetään täyttämään seuraavat tiedot:
* Muille käyttäjille näkyvä nimi. Suositus on, että käytettäisiin oikeaa nimeä tai jotain sellaista, josta kurssin opettaja tunnistaa käyttäjän.
* Salasana.
* Checkbox tietosuojaselosteen ehtojen hyväksymisestä. Jos ehtoja ei hyväksy, niin rekisteröitymistä ei saateta loppuun asti.

Tili luodaan klikkaamalla **Luo tili**-painiketta.

## Kirjautumisnäkymä

Kirjautumisnäkymään pääsee ainoastaan siten, että avaa verkkoselaimessa kurssin aloitusnäkymän. Esimerkiksi https://example.org/course/1/list-tickets. Kurssin aloitusnäkymässä tulee ilmoitus, että käyttäjä ei ole kirjautunut sisään. Kyseisen ilmoitusviestin ohessa on **Kirjaudu sisään**-painike, jota klikkaamalla pääsee kirjautumisnäkymään. Toinen vaihtoehtoinen tapa päästä kirjautumisnäkymään on klikata oikeassa yläkulmassa olevassa päävalikossa **Kirjaudu sisään**-painiketta.

Jos käyttäjä on kirjautunut sisään jollain toisella tunnuksella, niin tällöin oikeassa yläkulmassa olevan päävalikon kautta voi kirjautua ulos järjestelmästä.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/a3afab0f-888b-4bd9-b7e2-673e37d48fc9)

Kirjautumisnäkymässä käyttäjää pyydetään syöttämään käyttäjätunnus ja salasana. Käyttäjätunnuksena toimii sähköpostiosoite, jolla käyttäjätunnus on luotu ja salasanana toimii se salasana, jonka käyttäjä on asettanut rekisteröitymisnäkymässä.

**HUOM!** Opetusjärjestelmän (esimerkiksi Moodlen) LTI-rajapinnan kautta luoduilla tunnuksilla **EI OLE MAHDOLLISTA** kirjautua sisään järjestelmään tällä tavalla! Tällöin käyttäjän pitää avata järjestelmä kyseisen opetusjärjestelmän kurssialueen kautta.

## Kurssille lisäämisen hyväksyminen

Jos käyttäjällä on aiemmin luodut tunnukset ja käyttäjä klikkaa sähköpostiin saamansa kutsuviestin linkkiä, niin tällöin käyttäjä ohjataan erilliseen näkymään, jossa käyttäjää pyydetään hyväksymään kutsu kurssialueelle. Jos olet kirjautuneena järjestelmään jollain toisella käyttäjätunnuksella kutsulinkkiä avatessasi, niin järjestelmä pyytää kirjautumaan sillä tunnuksella sisään, joka on sidottu siihen sähköpostiosoitteeseen, johon tunnus on tullut. Kutsulinkki toimii siis ainoastaan sen käyttäjätunnuksen kanssa, johon kutsulinkki on lähetetty!

Kun kutsulinkin avaa oikealla käyttäjätunnuksella, niin tulee seuraava näkymä:

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/fa24abe3-f6e4-4925-a4dc-cadf93499e06)

Näkymässä kerrotaan, että mille kurssille kurssialueelle liittymiseen kutsu on ja mahdollisuus kieltäytyä kutsusta tai liittyä kurssille. Kieltäytymiseen riittää myös se, ettei tee mitään. Klikkaamalla **Liity kurssille**-painiketta järjestelmä lisää käyttäjän kurssille ja ohjaa käyttäjän järjestelmän aloitusnäkymään.