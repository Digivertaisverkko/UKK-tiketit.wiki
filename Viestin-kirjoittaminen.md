# Viestin kirjoittaminen

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/701e0171-2365-4e33-a1b8-05611fc2305a)

Järjestelmässä on toteutettuna monipuoliset ominaisuudet omaava tekstinsyöttö. Tekstinsyöttökenttään voi kirjoittaa puhdasta perustekstiä tai kopioida tekstiä toisesta lähteestä sisältäen lähdetekstin muotoilut. Tekstinsyöttökenttä mahdollistaa myös seuraavat mahdollisuudet tekstin muotoilemiseen työkalupalkin kautta (vasemmalta oikealle):
1. Tekstin lihavointi
2. Tekstin kursivointi
3. Tekstin alleviivaus
4. Tekstin yliviivaus
5. Tekstin muotoilun muuttaminen koodityyppiseksi. Tarkoitettu korostamaan lyhyitä koodinpätkiä.
6. Tekstin lohkolainaus
7. Järjestetty lista
8. Järjestämätön bullettilista
9. Kuva linkillä
10. Linkkki
11. Lähdekoodi. Tarkoitettu pidemmille koodinpätkille, jotka halutaan upottaa viestiin.

Lisäksi käyttäjä voi liittää leikepöydältä pienen kuvan tekstinsyöttökenttään. Jos kuva (tai useampi kuva samassa viestissä) on liian iso, niin tekstinsyöttökentän alapuolelle tulee virheviesti ja viestiä ei voi lähettää ennen kuin käyttäjä on poistanut liian ison kuvan viestistä.

# Lähdekoodin lisääminen kommenttiin

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/3b687007-a92a-4a76-b5f3-d5c219912348)

Lähdekoodin kirjoittaminen kommenttikenttään vaatii sen, että käyttäjä painaa ”**Lähdekoodi**” painiketta työkalupalkista. Tämä muuttaa editorin tilan perinteisestä rikkaan tekstin editorista lähdekoodieditoriksi kyseisessä tekstikappaleessa, joka on rajattu katkoviivalla. Kyseisen alueen sisälle kirjoitettu javascript koodi muotoillaan automaattisesti helpottamaan kommentin lukijaa.

Lähdekoodin lisäämisen tilasta pääsee pois kolmella eri tavalla.
1. Käyttäjä voi klikata ”Lähdekoodi” -painiketta. **HUOM!** Tämä poistaa kokonaan lähdekoodin muotoilut KOKO katkoviivoin rajatulta alueelta.
2. Käyttäjä voi käyttää Control + ENTER pikanäppäintä poistuakseen lähdekoodin muokkaustilasta.
3. Käyttäjä voi klikata rajatun lähdekoodialueen alapuolelta, jolloin sinne tulee näkyville kursori. Kursorin muoto riippuu selaimesta. Esimerkiksi Microsoft Edge -selaimella esiin tulee tavallinen kursori sekä alaviiva alla olevan kuvan mukaisella tavalla. Kursorin tullessa näkyviin voi käyttäjä alkaa kirjoittamaan tavalliseen tapaan tekstiä ja se tulee lähdekoodialueen alapuolelle.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/b564f6fa-5f6d-4dd9-993d-49e1b438c6b1)

Tällä hetkellä toiminnallisuudessa on kolme rajoitetta:
1. Tällä hetkellä tuettuna on ainoastaan Javascript.
2. Jos käyttäjä on kirjoittanut ”Lähdekoodi” alueelle useamman rivin koodia ja painaa uudelleen ”Lähdekoodi” nappia tarkoituksenaan poistua siitä tilasta, poistaa editori Lähdekoodi muotoilun kokonaan käytöstä rajatulla alueella olevalta lähdekoodilta.