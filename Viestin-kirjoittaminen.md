# Viestin kirjoittaminen

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/dd18b7f3-8edc-4b5d-ab0f-8f95fe91f31d)

Järjestelmässä on toteutettuna monipuoliset ominaisuudet omaava tekstinsyöttö. Tekstinsyöttökenttään voi kirjoittaa puhdasta perustekstiä tai kopioida tekstiä toisesta lähteestä sisältäen lähdetekstin muotoilut. Tekstinsyöttökenttä mahdollistaa myös seuraavat mahdollisuudet tekstin muotoilemiseen työkalupalkin kautta (vasemmalta oikealle):
1. Tekstin lihavointi
2. Tekstin kursivointi
3. Tekstin alleviivaus
4. Tekstin yliviivaus
5. Tekstin lohkolainaus
6. Järjestetty lista
7. Järjestämätön bullettilista
8. Kuva linkillä
9. Linkki
10. Tekstin muotoilun muuttaminen koodityyppiseksi. Tarkoitettu pidemmille koodinpätkille, jotka halutaan upottaa viestiin.

Lisäksi käyttäjä voi liittää leikepöydältä pienen kuvan tekstinsyöttökenttään. Jos kuva (tai useampi kuva samassa viestissä) on liian iso, niin tekstinsyöttökentän alapuolelle tulee virheviesti ja viestiä ei voi lähettää ennen kuin käyttäjä on poistanut liian ison kuvan viestistä.

# Lähdekoodin lisääminen

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/39ea3aba-ca8f-4b8a-b601-90e67068cec7)

Lähdekoodin kirjoittaminen kommenttikenttään vaatii sen, että käyttäjä klikkaa **koodi**-painiketta työkalupalkista (yllä olevassa kuvassa sinisellä korostettu painike). Tämä muuttaa editorin tilan perinteisestä rikkaan tekstin editorista lähdekoodieditoriksi kyseisessä tekstikappaleessa, joka on rajattu katkoviivalla. Kyseisen alueen sisälle kirjoitettu lähdekoodi muotoillaan automaattisesti helpottamaan kommentin lukijaa.

Lähdekoodin lisäämisen tilasta pääsee pois kolmella eri tavalla.
1. Käyttäjä voi klikata **koodi**-painiketta. **HUOM!** Tämä poistaa kokonaan lähdekoodin muotoilut KOKO katkoviivoin rajatulta alueelta.
2. Käyttäjä voi käyttää Control + ENTER pikanäppäintä poistuakseen lähdekoodin muokkaustilasta.
3. Käyttäjä voi klikata rajatun lähdekoodialueen alapuolelta, jolloin sinne tulee näkyville kursori. Kursorin muoto riippuu selaimesta. Esimerkiksi Microsoft Edge -selaimella esiin tulee tavallinen kursori sekä alaviiva alla olevan kuvan mukaisella tavalla. Kursorin tullessa näkyviin voi käyttäjä alkaa kirjoittamaan tavalliseen tapaan tekstiä ja se tulee lähdekoodialueen alapuolelle.

![image](https://github.com/Digivertaisverkko/UKK-tiketit/assets/113898258/b564f6fa-5f6d-4dd9-993d-49e1b438c6b1)

Tällä hetkellä toiminnallisuudessa on sellainen rajoite, että jos käyttäjä on kirjoittanut useamman rivin koodia ja klikkaa uudelleen **koodi**-painiketta tarkoituksenaan poistua siitä tilasta, poistaa editori muotoilun kokonaan käytöstä katkoviivalla rajatulla alueella olevalta lähdekoodilta.