Järjestelmä voidaan upottaa Moodleen ulkoisena työkaluna kahdella eri tavalla. Jos olet Moodle-ylläpitäjä, niin suosittelemme upottamaan järjestelmän Moodleen käyttämällä LTI1.3:sta. Lisätietoa tästä löytyy UKK-tiketit-backend repon [READMESTA](https://github.com/Digivertaisverkko/UKK-tiketit-backend#integroiminen-moodleen).

Järjestelmä on syytä upottaa kurssialueelle näkyvälle paikalle kurssialueen etusivulle. Moodlen kurssialueelle oletuksena luodulle etusivulle järjestelmän linkin voi sijoittaa esimerkiksi "Uutiset"-linkin alapuolelle heti kurssialueen yläosaan. Tärkeintä on se, että järjestelmä on helposti löydettävissä ja että se on näkyvällä paikalla. Järjestelmän linkissä voi käyttää ihan vain järjestelmän nimeä "Tukki" tai siihen voi lisätä lyhyesti järjestelmän roolin kurssilla toteutettavasta kommunikoinnista, esimerkiksi "Tukki (Opiskelija-Opettajat)".

Järjestelmän upottamisen lisäksi opettajien kannattaa tutustua ohjeistukseen, miten [järjestelmää kannattaa käyttää kurssilla](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/J%C3%A4rjestelm%C3%A4n-k%C3%A4ytt%C3%A4minen-kurssin-yhteydess%C3%A4).

## Järjestelmän lisääminen kurssialueelle "ulkoinen työkalu" aktiviteettina

Järjestelmän upottaminen Moodleen ulkoisena työkaluna on helppoa. Tarvitset ainoastaan opettajan muokkaamisoikeudet kurssialueelle. Tämä ohje on tehty käyttäen Oulun yliopiston ja Oulun Ammattikorkeakoulun Moodle-instanssia. Toimintojen ja asetusten paikat ja nimet voivat olla eri instansseissa eri paikoissa ja eri tavalla, joten ota tämä huomioon ohjeita lukiessa. Ennen käyttöönottoa, ota yhteys Tukki-tikettijärjestelmän ylläpitäjiin saadaksesi tarvittavat asetukset ja mahdolliset lisäohjeet järjestelmän käyttöönottoon.

Aluksi lisää halutulle kurssialueelle haluamaasi paikkaan uusi aktiviteetti tyypiltään **Ulkoinen työkalu**. Tämän jälkeen ulkoisen työkalun asetuksista **lisää uusi ennalta määritetty työkalu**.
 
Tämän jälkeen lisää seuraavat asetukset ulkoisen työkalun konfigurointinäkymään:
* Työkalun nimi: Tukki-tikettijärjestelmä
* LTI version: LTI 1.0/1.1
* Oletusnäyttötapa: "Uusi ikkuna" TAI "Nykyinen ikkuna"
  * **HUOM!** Jos oletusnäyttötavaksi asettaa "Upotettu" tai "Upotettu ilman lohkoja", niin tällöin selain asettaa kolmannen osapuolen evästeet. Tämä taas aiheuttaa sen, ettei työkalu toimi selaimilla, joissa ne on oletuksena estetty. Tällä hetkellä sellaisia selaimia ovat ainakin Applen Safari, monet mobiiliselaimet ja monien selaimien yksityisen selaamisen tila. 

Seuraavat asetukset saat järjestelmän ylläpitäjiltä, kun pyydät Tukki-tikettijärjestelmän käyttöön vaadittavat parametrit:
* Työkalun URL-osoite
* Kuluttaja-avain
* Jaettu salaisuus

Muut asetukset voi pitää oletuksina.

Tämän jälkeen klikkaa **Tallenna muutokset**-painiketta. Tämän jälkeen varmista, että ennalta määritetyksi työkaluksi on asetettu juuri äsken lisäämäsi työkalu. Tämän jälkeen klikkaa **Tallenna ja näytä**-painiketta, joka avaa juuri lisäämäsi ulkoisen työkalun. Upotuksessa pitäisi aueta järjestelmän aloitusnäkymä, jossa näkyy kurssilla esitetyt kysymykset sekä usein kysytyt kysymykset. Jos näin ei tapahdu, niin varmista, että ulkoisen työkalun asetukset ovat oikein. Muussa tapauksessa ota yhteyttä järjestelmän ylläpitäjiin.