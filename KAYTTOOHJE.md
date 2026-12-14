<div align="center">

<img src="docs/screenshots/icon.png" width="84" height="84" alt="TeeVee Player Logo" />

# TeeVee Player – Käyttöönotto- ja pikaopas

Selkeä opas TeeVee Playerin asentamiseen Microsoft Storesta, oman IPTV-soittolistan lisäämiseen ja sovelluksen ominaisuuksiin.

[![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Hanki%20sovellus-0284c7?style=for-the-badge&logo=microsoft)](https://apps.microsoft.com/detail/9P408HBRG545)
[![Alusta](https://img.shields.io/badge/Windows%2010%20%2F%2011-64--bit-0ea5e9?style=for-the-badge&logo=windows)](https://apps.microsoft.com/detail/9P408HBRG545)

[🛒 **Hanki Microsoft Storesta**](https://apps.microsoft.com/detail/9P408HBRG545) &nbsp;&bull;&nbsp;
[🌐 **Kotisivut**](https://teevee-player.netlify.app) &nbsp;&bull;&nbsp;
[📝 **Muutosloki**](CHANGELOG.md) &nbsp;&bull;&nbsp;
[🇬🇧 **In English**](README.md)

</div>

---

## Ilmainen vs. Pro (Kertamaksu Microsoft Storessa)

Voit käyttää TeeVee Playerin perusversiota **ilmaiseksi ilman mainoksia, seurantaa tai aikarajaa**. Halutessasi voit avata kaikki edistyneet työkalut **yhdellä pysyvällä kertamaksulla** suoraan sovelluksen sisältä Microsoft Storen kautta – ei kuukausimaksuja, ja lisenssi säilyy Microsoft-tililläsi kaikilla Windows-koneillasi.

| Ominaisuus | Ilmainen perusversio | TeeVee Player Pro (Kertamaksu) |
| :--- | :---: | :---: |
| **Omat soittolistat (M3U / M3U8 URL, Tiedosto, Xtream Codes)** | 1 oma lista (+ demolistan korvaus) | **Rajattomasti soittolistoja** |
| **XMLTV-ohjelmaopas (EPG)** | 1 lähde (Nyt / Seuraavaksi + taustapäivitys) | **Rajattomasti lähteitä + 7 vrk Monikanavaopas** |
| **Live-TV, Elokuvat, Sarjat & 7 vrk Arkisto (Catchup)** | ✅ Sisältyy | ✅ Sisältyy |
| **Pikahaku, Suosikit, Katseluhistoria & Toistomuisti** | ✅ Sisältyy | ✅ Sisältyy |
| **Direct3D11 4K GPU-kiihdytys, F11-koko ruutu & F10-minisoitin** | ✅ Sisältyy | ✅ Sisältyy |
| **Sisäänrakennetut tekstitykset (`DVB`, `Teletext`, `SRT`, `WebVTT`) & Trailerit** | ✅ Sisältyy | ✅ Sisältyy |
| **Varmuuskopiointi ja palautus (`.json`, sis. kanavajärjestys)** | ✅ Sisältyy | ✅ Sisältyy |
| **Monikanavainen EPG-aikajana (kuvat, juonikuvaukset, arkisto)** | — | ✅ **PRO** |
| **Kanavien ja ryhmien mukautus (järjestely, nimeäminen, piilotus) & PIN-lukko** | — | ✅ **PRO** |
| **Paikallinen Live-TV DVR-tallennus ja ajastus (`.ts`)** | — | ✅ **PRO** |
| **Kuva kuvassa (PiP) -kaksoistoisto kelluvassa ikkunassa** | — | ✅ **PRO** |
| **Chromecast / Google Cast -suoratoisto tekstityksillä** | — | ✅ **PRO** |
| **OpenSubtitles-tekstityshaku lennosta** | — | ✅ **PRO** |
| **Kaikki tulevat Pro-päivitykset ilman tilausmaksuja** | — | ✅ **Sisältyy** |

> 💡 **Huom:** Microsoft Storen kautta tehtävät Pro-ostot toimivat ainoastaan **Microsoft Storesta asennetussa versiossa**.

---

## 1. Asennus ja sovelluksen käynnistäminen

![TeeVee Player toistonäkymä](docs/screenshots/player_image1.png)

1. **Asennus yhdellä klikkauksella:** Avaa [**TeeVee Player Microsoft Storessa**](https://apps.microsoft.com/detail/9P408HBRG545) ja napsauta **Hanki / Asenna**. Allekirjoitettu paketti sisältää valmiiksi LibVLC-moottorin ja kaikki koodekit – erillistä Java- tai VLC-asennusta ei tarvita.
2. Käynnistä **TeeVee Player** Windowsin Käynnistä-valikosta.
3. Sovellus avautuu suoraan päänäkymään, lataa tallennetun soittolistasi ja **muistaa automaattisesti viimeksi käyttämäsi ikkunan koon ja sijainnin** käynnistysten välillä.

---

## 2. Soittolistan lisääminen ja tallentaminen

1. **Avaa lisäysikkuna:**
   - Napsauta yläpalkin asetuksista (**Soittolistat ja asetukset**) tai vasemman yläkulman **`+`**-painikkeesta (*Lisää soittolista*).

2. **Valitse soittolistan lähde:**
   - **M3U URL:** Liitä palveluntarjoajaltasi saama linkki (esim. `http://.../get.php?...` tai `.m3u8`).
   - **Tiedosto (.m3u):** Paina **Selaa...** ja valitse koneellasi oleva `.m3u`- tai `.m3u8`-tiedosto.
   - **Xtream Codes:** Syötä palvelimen osoite, käyttäjätunnus ja salasana. Toimii suoraan sekä Live-TV:lle, elokuville, sarjoille että arkistolle.

3. **Viimeistele asetukset:**
   - Anna soittolistalle nimi (esim. *Oma IPTV*) ja valitse tuotavat sisällöt (**Live-TV**, **Elokuvat**, **Sarjat**).
   - Halutessasi voit liittää myös erillisen XMLTV/EPG-ohjelmaoppaan osoitteen (Ilmaisversiossa 1 XMLTV-lähde, **`[PRO]`**-versiossa rajattomasti).

4. **Tallenna:**
   - Paina **"Tallenna ja tuo kanavat"**. Sovellus tuo kanavat ja kategoriat paikalliseen SQLite-tietokantaan heti katseltavaksi.

---

## 3. Soittolistojen, asetusten ja mukautusten hallinta

Yläpalkin rataskuvakkeesta (**Asetukset ja soittolistat**) avautuu hallintakeskus:

- **Aktiivisen listan vaihto `[PRO]`:** Ilmaisversiossa voit lisätä yhden oman soittolistan (ja korvata valmiin demolistan). **`[PRO]`**-versiossa voit tallentaa rajattomasti rinnakkaisia soittolistoja ja vaihtaa niitä suoraan yläpalkin pikavalikosta.
- **Päivitä kanavat:** Päivitä soittolista ja EPG manuaalisesti milloin tahansa (listat päivittyvät myös automaattisesti taustalla).
- **Varmuuskopiointi ja palautus (`.json`):** Voit viedä soittolistasi, asetuksesi sekä kanavien ja kategorioiden mukautetun järjestyksen kevyenä `.json`-varmuuskopiotiedostona ja palauttaa ne milloin tahansa myös tyhjään tietokantaan.

### Kanavien ja ryhmien mukautus & Lapsilukko `[PRO]`

![Kanavien ja ryhmien mukautus](docs/screenshots/settings_image4.png)

Hallintaikkunan **Muokkaa kanavia ja ryhmiä** -välilehdellä voit räätälöidä listasi juuri mieleiseksesi:
- **Järjestyksen muuttaminen:**
  - **Raahaamalla hiirellä:** Tartu rivin vasemmassa reunassa olevaan 6-pisteen kahvaan (`⠿`) ja vedä kohde haluamaasi kohtaan (lista rullaa automaattisesti ylä- ja alareunassa).
  - **Siirtopainikkeilla:** **`⇤`** (kärkeen), **`▲`** (ylös), **`▼`** (alas), **`⇥`** (loppuun).
  - **Massatoiminnot:** Valitse useita rivejä (myös Shift-valinnalla) piilottaaksesi, siirtääksesi tai palauttaaksesi kohteita kerralla.
- **Uudelleennimeäminen ja piilotus:** Napsauta rivin **kynäkuvaketta** nimetäksesi uudelleen tai **silmäkuvaketta** piilottaaksesi kohteen.
- **Lapsilukko (PIN-koodi):** Aseta 4-numeroinen PIN välilehdellä *Lapsilukko (PIN)* ja lukitse halutut kanavat tai ryhmät lukkokuvakkeesta.
- *Kaikki tekemäsi mukautukset tallennetaan paikallisesti, ja ne säilyvät tallessa myös soittolistojen taustapäivitysten sekä varmuuskopion palautuksen yli.*

---

## 4. Sovelluksen käyttö ja katselu

### A. Sisällön selaaminen ja kanavan valinta
- **Sisältötyypit:** Valitse vasemmalta ylhäältä **Suorana (Live)**, **Elokuvat**, **Sarjat** tai **Arkisto**.
- **Kategoriat ja reaaliaikainen haku:** Napsauta ryhmää tai kirjoita hakukenttään – kymmenien tuhansien kohteiden listat suodattuvat kirjoittaessasi ilman viivettä.
- **Toisto:** Napsauta kanavaa listasta. Kursori piiloutuu videon päältä automaattisesti toiston UI:n häivyttyä.

### B. Suosikkikanavat
- Lisää kanava suosikkeihin **tähtikuvakkeesta** ja suodata suosikit näkyviin Suosikkikanavat-näkymästä.

### C. Toisto ja kuvan säätö
- **Koko ruutu:** Paina **`F11`**, **`F`** tai kaksoisnapsauta videokuvaa. Poistu painamalla **`Esc`** tai **`F11`**.
- **Minisoitin:** Paina **`F10`** siirtyäksesi kompaktiin minisoittimeen.
- **Äänenvoimakkuus:** Säädä liukusäätimestä tai näppäimillä **`Nuoli ylös / alas`**, ja mykistä painamalla **`M`**.
- **Kuvasuhde:** Vaihda kuvasuhdetta alapalkista tai näppäimellä **`C`** (*Oletus*, *16:9*, *4:3*, *16:10*, *21:9*, *Sovita ruutuun*).
- **Live-kanavien vaihto:** Alapalkin **`|◄`** ja **`►|`** -painikkeilla selaat kanavia omassa järjestyksessäsi; elokuvissa ja sarjoissa ne kelaavat 10 sekuntia taakse/eteen.

### D. Tekstitykset ja ääniraidat
- **Kieliraidat:** Paina **Ääni**-painiketta tai näppäintä **`A`** vaihtaaksesi ääniraitaa.
- **Sisäänrakennetut tekstitykset (Ilmainen):** Valitse lähetyksen omat **DVB-, Teletext-, SRT- tai WebVTT-tekstitykset** alapalkin **Tekstitys**-painikkeesta tai vaihda raitaa suoraan näppäimellä **`S`**. Mukana myös synkronointisäädin (`-0.5s` / `+0.5s`).
- **OpenSubtitles-haku `[PRO]`:** Jos lähetyksessä tai elokuvassa ei ole omaa tekstitystä, hae ja lataa ulkoinen tekstitys lennosta suomeksi, ruotsiksi tai englanniksi OpenSubtitles-välilehdeltä.

### E. Monikanavainen ohjelmaopas (Multi-EPG) `[PRO]`

![Monikanavainen TV-opas](docs/screenshots/epg_image2.png)

- **Oppaan avaaminen:** Napsauta Live-TV-ryhmän otsikkorivin sinistä **kalenterikuvaketta** avataksesi oppaan erilliseen työpöytäikkunaan (Ilmaisversiossa 1 XMLTV-lähde näyttää Nyt/Seuraavaksi-tiedot sivupalkissa; täysi rinnakkainen aikajanaopas ja useat lähteet vaativat **`[PRO]`**-lisenssin).
- **7 päivän aikataulut & kuvakortit:** Valitse päivä yläpalkista, hyppää kuluvaan hetkeen **"Nyt"**-painikkeella, katso ohjelmakuvat ja synopsikset tai käynnistä eilisen arkisto-ohjelma yhdellä klikkauksella.

### F. Kuva kuvassa (Picture-in-Picture) `[PRO]`
- **Kaksoistoisto:** Siirrä lähetys kelluvaan, aina päällimmäisenä pysyvään pikkuruutuun toistonäkymän oikean yläkulman **PiP-kuvakkeesta**, ja katso pääikkunassa samalla toista kanavaa.
- **Vapaa koko & itsenäinen ääni:** Venytä kulmakahvasta (`360×240` – `1280×800`) tai vaihda pikakokoa (`480×330` ↔ `720×480`). PiP avautuu mykistettynä omilla äänenvoimakkuussäätimillä.
- **Vaihda päittäin (`⇄`):** Napsauta Swap-painiketta tai paina **`S`** PiP-ikkunan ollessa aktiivinen vaihtaaksesi kanavat päittäin pääikkunan kanssa.

### G. Google Cast / Chromecast `[PRO]`
- Napsauta yläkulman **Cast-kuvaketta** etsiäksesi lähiverkon Chromecast-, Android TV- ja Google TV -laitteet.
- Voit liittää mukaan OpenSubtitles-tekstitykset, jotka muunnetaan automaattisesti Chromecast-yhteensopiviksi (WebVTT).

### H. Paikallinen Live-TV DVR-tallennus ja ajastus `[PRO]`

![Kanavatiedot, EPG ja DVR-tallennus](docs/screenshots/info_image3.png)

- **Tallennuskansio:** Määritä asetuksista paikallinen tallennuskansio ja halutessasi automaattinen etu-/jälkiaika (0–10 min).
- **Välitön tallennus & samanaikainen katselu:** Aloita suoran lähetyksen tallennus (`.ts`) alapalkin **Tallenna**-painikkeesta, kanavan infodialogista (*Tallenna ohjelma*) tai TV-oppaasta. Sisäänrakennettu striimirele mahdollistaa saman kanavan katselun ja tallentamisen yhtä aikaa katkoksitta.
- **Ajastukset:** Ajasta tulevia ohjelmia Multi-EPG-oppaasta (`REC`) – Windowsin virransäästö estetään automaattisesti tallennuksen ajaksi.

---

## 5. Ohje, diagnostiikka ja lokitiedostot

Jos kohtaat ongelmia toistossa tai soittolistan tuonnissa:
1. Napsauta yläpalkin kysymysmerkkipainiketta (**`?`**).
2. Avaa osio **Diagnostiikka ja tuki**:
   - **Avaa lokikansio:** Avaa Windowsin lokikansion (`%LOCALAPPDATA%\TeeVeePlayer\logs\`).
   - **Vie diagnostiikka (ZIP):** Pakkaa lokit ja järjestelmätiedot tukea varten. Kirjautumistunnukset ja salasanat on suojattu ja maskattu automaattisesti.

---

## 6. Ohjelmistopäivitykset (Microsoft Store)

Microsoft Store -versiossa päivitykset hoituvat täysin automaattisesti ja turvallisesti ilman erillisiä asennustiedostoja:
1. **Automaattiset päivitykset:** Microsoft Store pitää sovelluksen ajan tasalla taustalla ja huolehtii allekirjoitetuista paketeista.
2. **Sovelluksen sisäinen ilmoitus:** TeeVee Player tarkistaa käynnistyessään myös suoraan Store-päivitykset ja näyttää yläpalkin pilvipainikkeessa merkin (`!`), kun uusi versio on saatavilla.
3. **Asennus yhdellä napsautuksella:** Voit käynnistää Store-päivityksen suoraan päivitysikkunasta – kaikki soittolistasi, suosikkisi, kanavajärjestyksesi ja asetuksesi säilyvät täysin tallessa.

---

## 7. Tärkeimmät pikanäppäimet

| Näppäin | Toiminto |
| :--- | :--- |
| **`F11`** / **`F`** / Kaksoisklikkaus | Koko ruudun tila päälle / pois |
| **`F10`** | Kompakti minisoitin päälle / pois |
| **`Esc`** | Poistu koko ruudusta / minisoittimesta, sulje dialogi tai PiP-ikkuna |
| **`Välilyönti`** / **`K`** | Toista / Tauko |
| **`Nuoli vasen / oikea`** (tai **`J`** / **`L`**) | Kelaa 10 sekuntia taaksepäin / eteenpäin |
| **`Nuoli ylös / alas`** | Äänenvoimakkuus +5 % / -5 % |
| **`M`** | Mykistys päälle / pois |
| **`C`** | Vaihda kuvasuhdetta (*Oletus* ➔ *16:9* ➔ *4:3* ➔ *16:10* ➔ *21:9* ➔ *Sovita ruutuun*) |
| **`A`** | Vaihda ääniraitaa |
| **`S`** | Vaihda tekstitysraitaa *(pääikkunassa)* / Vaihda pää- ja PiP-ikkuna päittäin *(PiP-ikkunan ollessa aktiivinen)* |

---

## 8. Järjestelmävaatimukset

- **Käyttöjärjestelmä:** Windows 10 (64-bit) tai Windows 11 (64-bit)
- **Suoritin:** Nykyaikainen kaksiytiminen x64-suoritin (Intel / AMD)
- **Muisti:** 4 Gt RAM (8 Gt suositeltu 4K-suoratoistolle)
- **Levytila:** ~300 Mt vapaata tilaa (sekä lisätilaa käytettäessä paikallista DVR-tallennusta)
- **Näyttö:** Vähintään 1280×720 (Full HD tai 4K suositeltu)
- **Verkko:** Laajakaistayhteys sujuvaan suoratoistoon

---

## 9. Turvallisuus, yksityisyys ja tuki

TeeVee Player on **itsenäinen Windows-työpöytäsovellus** ilman mainoksia, seurantakoodeja tai telemetriaa. Kaikki soittolistasi, tunnuksesi, EPG-välimuistisi ja tallenteesi pysyvät paikallisesti omalla Windows-tietokoneellasi (`%LOCALAPPDATA%\TeeVeePlayer`). Microsoft Store -paketti on Microsoftin allekirjoittama eikä aiheuta Windows SmartScreen -varoituksia.

- 🛒 **Microsoft Store:** [TeeVee Player Store-sivu](https://apps.microsoft.com/detail/9P408HBRG545)
- 🌐 **Viralliset kotisivut:** [teevee-player.netlify.app](https://teevee-player.netlify.app)
- 🔒 **Tietosuojaseloste:** [teevee-player.netlify.app/privacy.html](https://teevee-player.netlify.app/privacy.html#fi)
- ✉️ **Tukisähköposti:** [teevee.jannejb@gmail.com](mailto:teevee.jannejb@gmail.com)
