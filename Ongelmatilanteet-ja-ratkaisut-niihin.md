Tälle sivulla on koostettu yleisimmät ongelmatilanteet ja ratkaisuvaihtoehdot.

## Aloitusnäkymässä näkyy "Et ole kirjautunut sisään"-virheviesti, kun yritän avata järjestelmää Moodlen (tai muun opetusjärjestelmän) kautta.
Järjestelmä käyttää kolmannen osapuolen evästeitä kirjautumiseen ja kirjautumistilan seuraamiseen, kun järjestelmä on upotettuna opetusjärjestelmään (esimerkiksi Moodleen). Tällä hetkellä seuraavat selaimet tai selaimen asetukset eivät tue kolmannen osapuolen evästeitä:
* Safari
* Selaimet yksityisen selaamisen tilassa
* Jotkin mobiiliselaimet

**Ratkaisu:** Käytä tuettua ja meidän testaamaa verkkoselainta, joita tällä hetkellä on:
* Chrome
* Firefox
* Microsoft Edge

**Ratkaisu (opettajat):** Aseta Moodlessa kurssialueen opettajan roolissa työkalun oletusnäyttötavaksi "Uusi ikkuna" tai "Nykyinen ikkuna". Tällöin työkalu ei aseta kolmannen osapuolen evästeitä. Lisätietoa sivulla [Upottaminen Moodleen ulkoisena työkaluna](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Upottaminen-Moodleen-ukoisena-ty%C3%B6kaluna).

## Editorin kanssa on ongelmia!
Katso sivulta [viestin kirjoittaminen](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Viestin-kirjoittaminen) ohjeita editorin käyttöön.

## Haluan muokata käyttäjän roolia tai poistaa käyttäjän kurssilta.
Käyttäjien roolin muuttaminen tai kurssialueelta poistaminen ei ole tällä hetkellä tuettuna järjestelmässä. Jos tällainen tilanne tulee eteen, niin ole opettajana yhteydessä järjestelmän ylläpitäjiin.

**Miten kiertää ongelmaa:** Jos pelkkä käyttäjän poistaminen kurssilta riittää, niin poista kyseinen käyttäjä opetusjärjestelmän kurssialueelta tai piilota aktiviteetti tältä käyttäjältä. Tällöin kyseisellä käyttäjällä ei ole _helppoa_ tapaa päästä järjestelmän sisällä kurssialueelle. Tämä ei kuitenkaan estä kokonaan käyttäjän pääsyä järjestelmän sisällä kurssialueelle, mutta vaikeuttaa sitä huomattavasti.

## Lisäsin kuvan viestin kirjoituskenttään, enkä voi lähettää kysymystä/kommenttia.
Viestikenttään mahtuu vain tietynkokoinen kuva. Jos kuva on tiedostokooltaan liian suuri, niin järjestelmä ei lähetä viestiä. Tähän liittyen tulee virheviesti viestikentän alapuolelle. Kun kuva on sopivan kokoinen viestiin, niin tämä virheviesti katoaa ja viestin voi lähettää.

Eli, koeta tehdä kuvasta pienempi tai lisää se liitetiedostoksi. Katso myös sivulta [viestin kirjoittaminen](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Viestin-kirjoittaminen) ohjeita editorin käyttöön.

## Olen opettaja, mutta en saa sähköposti-ilmoituksia kurssialueelle luoduista kysymyksistä.
Kun järjestelmään kirjautuu opetusjärjestelmän (esimerkiksi Moodlen) kautta, niin tällöin käyttäjän rooli otetaan LTI-rajapinnan antaman datan perusteella. Jotta käyttäjä voi olla opettaja järjestelmän sisällä, niin hänellä täytyy olla opettajan oikeudet myös opetusjärjestelmässä. Myös ainakin Moodlessa "opettaja ilman muokkausoikeutta" saa opettajan roolin järjestelmässä. Tämä tarkoittaa myös sitä, että jos olet avannut järjestelmän **ENSIMMÄISTÄ** kertaa opiskelijan roolissa, niin tällöin myös rooli järjestelmän sisällä on **opiskelija**.

**Ratkaisu:** Avaa järjestelmä Moodlen kautta opettajan roolissa. Kun tämän on tehnyt missään vaiheessa edes yhden kerran, niin tämän jälkeen opettajan rooli ei voi enää muuttua opiskelijan rooliksi.

**HUOM!** Opettajien pitää myös olla tarkkana, että keille opiskelijoille antaa opettajan roolin, sillä tätä ei voi kumota myöhemmin! Jos tämä täytyy kumota, ole yhteydessä järjestelmän ylläpitäjään!

## Sähköposti-ilmoituksessa oleva linkki ei toimi.
Sähköposti-ilmoituksessa oleva suora linkki kysymykseen toimii ainoastaan silloin, jos käyttäjä on kirjautuneena järjestelmään sisään. Useimmat selaimet jättävät kirjautumisen aktiiviseksi, jolloin sähköpostiviestissä oleva linkkikin toimii. Jos kirjautuminen on vanhentunut tai evästeet on poistettu, niin tällöin sähköposti-ilmoituksessa oleva linkkikään ei toimi.

**Ratkaisu:** Jos käytät järjestelmää opetusjärjestelmän (esimerkiksi Moodlen) kautta, niin avaa järjestelmä sieltä, ja avaa kyseinen kysymys sitä kautta. Jos käytät ulkoisia tunnuksia, niin kirjaudu ensin niillä sisään ja avaa kysymys linkillä vasta sen jälkeen.

## Sähköposti-ilmoituksia tulee aivan liikaa!
Voit muuttaa sähköposti-ilmoitusten asetuksia [profiilisivulla](https://github.com/Digivertaisverkko/UKK-tiketit/wiki/Profiilisivu).

## Ulkoinen käyttäjätunnus: Haluan muuttaa muille näkyvän nimeni tai sähköpostiosoitteeni.
Järjestelmä ei tällä hetkellä tue ulkoisten käyttäjien muille näkyvän nimen tai sähköpostiosoitteen muuttamista. Jos tälle on kuitenkin tarvetta, niin ole yhteydessä kutsun lähettäneeseen henkilöön tai kurssin opettajaan. Opettajat taas voivat olla yhteydessä järjestelmän ylläpitäjään, joka voi suorittaa salasanan nollaamisen.

## Ulkoinen käyttäjätunnus: Olen unohtanut ulkoisen tunnuksen salasanani.
Järjestelmä ei tällä hetkellä tue salasanan nollaamista. Ole yhteydessä kutsun lähettäneeseen henkilöön, tai kurssin opettajaan. Opettajat taas voivat olla yhteydessä järjestelmän ylläpitäjään, joka voi suorittaa salasanan nollaamisen.