# 2. Kenttätyöskentely QFieldissä

<img src="img/image7.png" alt="QFieldin muokkaustilan kytkeminen päälle" width="247"/> <img src="img/image4.png" alt="QField valikkonäkymä" width="247"/>

<img src="img/image3.png" alt="QField käyttöliittymä" width="247"/> <img src="img/image6.png" alt="QFieldin muokkaustilan kytkeminen päälle" width="247"/>

## 2.1 QField-sovelluksen käyttäjän paikannuksen ohjeistus

Varmista ennen maastoon menoa, että puhelin antaa QFieldille paikannusoikeudet:

1.  **Sijaintioikeudet:** Avaa puhelimen *Asetukset → Sovellukset → QField → Käyttöoikeudet → Sijainti*.
    - Valitse: **Salli vain sovellusta käytettäessä**.
    - Kytke päälle: **Käytä tarkkaa sijaintia** (*Precise location*). Jos tämä ei ole päällä, puhelin arpoo sijainnin tukiasemien perusteella useiden satojen metrien tarkkuudella.
2.  **Virransäästön ohitus:** Avaa puhelimen *Akku / Virransäästö* -asetukset ja aseta QFieldin kohdalle **Rajoittamaton** (*Unrestricted*). Tämä estää puhelinta sammuttamasta GPS-piiriä näytön sammuessa tai taustalla ollessa.
3.  **Mobiilidata ja esteettömyys:** Käynnistä puhelimen sijaintipalvelut avoimen taivaan alla 1–2 minuuttia ennen mittauksia, jotta GPS lataa satelliitit

## 2.2 Paikannustilat ja näytön symbolit QFieldissä

Paikannustoimintoja ohjataan karttanäytön alareunan **tähtäinpainikkeella**:

<img src="img/image5.png" alt="Paikannustilat" width="450"/> <img src="img/image9.png" alt="Paikannustilat" width="450"/>

## 2.3 Mittauspisteen löytäminen ja mittaus

Tässä osiossa kerrotaan, miten löydät oikean pohjavesiputken kartalta, mitä pisteen välilehdet näyttävät ja miten tallennat uuden mittauksen.

!!! note "Huomio"
    Sovelluksella lisätään mittauksia olemassa oleville pohjavesiputkille. Uusia putkia ei voi lisätä, eikä putkien sijaintia tai tietoja voi muuttaa.

### 2.3.1 Kartan pisteet ja näkymät

Pohjavesiputket näytetään kartalla kolmella symbolilla. Symbolien selitteet näet QFieldin tasopaneelista.

| Symbolin selite | Merkitys |
|---|---|
| Aktiivinen käsin mitattava putki | Putki, joka mitataan käsin. |
| Automaattimittaus | Putkessa on automaattinen mittalaite (loggeri). |
| Lopetettu putki | Putkea ei enää mitata. |
| Mitattu viimeisen 2 viikon aikana | Sininen ympyrä: putkelle on tallennettu mittaus viimeisen 14 vuorokauden aikana. Myös mittaus, jonka syy on esimerkiksi *este*, korostaa putken. |

Kartta avautuu **Aktiiviset pisteet** -näkymään, jossa lopetetut putket on piilotettu. Saat kaikki putket näkyviin näin:

1.  Avaa tasopaneeli vasemman yläkulman valikosta.
2.  Valitse paneelin yläosan näkymävalikosta **Kaikki pisteet**.
3.  Palaa oletusnäkymään valitsemalla **Aktiiviset pisteet**.

Putkien tunnukset näkyvät kartalla, kun lähennät mittakaavaan 1:2 500 tai lähemmäs.

Sininen ympyrä näyttää, mitkä putket on jo käyty mittaamassa viimeisen kahden viikon aikana. Tietokanta merkitsee putken mitatuksi heti, kun mittaus on tallennettu. Kartan korostus ei kuitenkaan päivity QFieldissä samalla hetkellä, koska QField lukee putkien tiedot palvelimelta projektia avattaessa. **Uusi korostus näkyy, kun suljet projektin ja avaat sen uudelleen.** Mittauslista ja Mittaa-välilehden tiedot päivittyvät heti.

### 2.3.2 Pisteen haku

Voit hakea pisteen karttanäkymän yläreunan hakukentästä:

- **Osoite:** kirjoita katuosoite. Haku käyttää Helsingin kaupungin osoiteaineistoa.
- **Putken tunnus:** kirjoita tunnus muodossa *numero/nimi*, esimerkiksi *4384/02P*.
- **Koordinaatit:** kirjoita koordinaatit hakukenttään, niin QField siirtää kartan kyseiseen kohtaan.

Valitse hakutuloksista oikea kohde, niin kartta siirtyy sen kohdalle. Kohteen etsimisestä maastossa kerrotaan osiossa 2.4.

### 2.3.3 Pisteen tiedot

Kun napautat putkea kartalla ja avaat sen lomakkeen, näet kolme välilehteä.

**Mittaa**

- Yläreunan sininen kortti näyttää putken tunnuksen sekä merkinnät lopetetusta putkesta, automaattimittauksesta ja lukosta.
- Kortin alla näkyvät viimeisin mittaus (taso etumerkin kanssa ilman yksikköä, esimerkiksi *+19.68*) ja muutos edelliseen mittaukseen metreinä, esimerkiksi *-0.12 m*.
- Kortin oikean yläkulman pyöreällä nuolipainikkeella päivität tiedot.
- Alla on putken mittauslista. Siinä näkyy 10 mittausta, uusin ensin.
- Listan rivillä näkyy järjestysnumero, mittauspäivä ja taso etumerkin kanssa (esim. *+19.68*). Jos tasoa ei ole, rivillä näkyy syy, esimerkiksi *este*.
- Vanhin mittaus on #0001 ja uusin saa suurimman numeron.
- Kellonaika näkyy, jos mittaukselle on tallennettu aika. Vanhoissa mittauksissa on vain päivämäärä.

**Diagrammi**

- Kuvaaja näyttää putken mittaustulokset aikajanalla. X-akselilla näkyvät kuvaajan alku- ja loppupäivä.
- Valitse tarkasteltava aikaväli painikkeilla **6kk**, **1v** tai **Kaikki**, tai valitse alku- ja loppupäivä kalenterista.
- Napauta kuvaajaa nähdäksesi yksittäisen mittauksen päivän ja arvon.
- Painikkeilla **−** ja **+** muutat kuvaajan kokoa.

!!! note "Huomio"
    Kuvaajassa ja mittauslistassa näkyy putken koko mittaushistoria. Jos putkella on pitkä historia, kuvaajan avautuminen voi kestää hetken.

**Putkikortti**

Putkikortissa ovat putken perustiedot:

- **Yläreuna:** putken tunnus ja lisätieto sekä merkintä, jos putki on lopetettu.
- **Piste ja sijainti:** putken tyyppi (pohjavesi, orsivesi tai muu), kaivo, nimi, alue, lisätieto ja koordinaatit.
- **Tasot ja mitat** (ilman m-yksikköä): mittaustaso ja mittauskohta (*Ei tietoa*, jos mittauskohtaa ei ole tallennettu), maanpinta, suodattimen alapää, yläosan rakenne, putkiaine, halkaisija, suodatinmalli ja suodattimen pituus sekä mitattu ylin ja alin taso.
- **Lisätietoja ja ylläpito:** lopetettu, automaattimittaus, ei pilkkilistaan, mittaustiheys ja lukon omistaja (tyhjä, jos omistajaa ei tiedetä).
- **Asennus ja arkistotiedot:** asennuspäivä, asentaja, ensimmäinen ja viimeisin mittaus, ja putkikortin tallentaja.

Kentät, joissa ei ole tietoa, voivat puuttua kortista. Numerot näytetään kahdella desimaalilla ja koordinaatit yhdellä. Yläosan rakenne, putkiaine, halkaisija ja suodatinmalli näytetään sellaisina kuin ne on tallennettu.

Mittauskohta kertoo, mistä putken mittaustaso on mitattu:

| Lyhenne | Mittauskohta |
|---|---|
| PP | Putken päästä |
| SP | Suojaputken päästä |
| MP | Maan pinnasta |

### 2.3.4 Mittauksen tallentaminen

1.  Valitse kartalta oikea pohjavesiputki ja avaa sen lomake.

2.  Siirry **Mittaa**-välilehdelle.

3.  Laita muokkaustila päälle.

    <img src="img/editing_mode.gif" alt="QFieldin muokkaustilan kytkeminen päälle" width="247"/>

4.  Napsauta mittauslistan **+**-painiketta.<br> <img src="img/havainto_relaatiowidget.png" alt="Relaatio widget" width="450"/>

5.  Täytä mittauksen tiedot:

    | Kenttä | Täyttö |
    |---|---|
    | Syy | Oletuksena *ok*. Valitse tarvittaessa *este*, *kuiva*, *jäässä*, *ylivuoto* tai *tukossa*. |
    | Mittauskohta | Tulee putken tiedoista (PP, SP tai MP). Kenttää ei voi muuttaa. |
    | Syvyys (m) | Kirjoita mitattu syvyys mittauskohdasta vedenpintaan. |
    | Taso (m) | Lasketaan automaattisesti: putken mittaustaso miinus syvyys. Jos syvyyttä ei anneta, taso jää tyhjäksi. Kun syy on *este*, *jäässä* tai *tukossa*, taso jää aina tyhjäksi. |
    | Kommentti | Vapaa lisätieto. Pakollinen, kun syy on *este*. |
    | Tallentaja | Kirjoita nimikirjaimesi, 2–6 merkkiä (esim. *sMKO*). Lomake hyväksyy vain nimikirjaimia: kirjaimet ja piste, ei numeroita eikä välilyöntejä. Lomake muistaa ne seuraavaan mittaukseen. |
    | Viimeisin muokkaus, Tallennusajankohta | Täyttyvät automaattisesti. |

6.  Tarkista lomakkeen ilmoitukset ennen tallennusta:

    - Lomake vertaa uutta tasoa edelliseen mittaukseen. Jos ero on yli 0,5 m, lomake näyttää punaisen varoituksen.
    - Tallennettaessa QField näyttää ilmoituksen *"Pehmeitä rajoitteita ei voitu täyttää"*. Tarkista lukema. Jos se on oikein, voit tallentaa mittauksen.
    - Jos syy on *este* eikä kommenttia ole kirjoitettu, mittausta ei voi tallentaa. Kirjoita esteen selite kommenttikenttään.
    - Jos putkelle ei ole tallennettu mittaustasoa, lomake varoittaa, ettei tasoa voi laskea syvyydestä.

7.  Vahvista ja tallenna mittaus napsauttamalla <img src="img/image14.png" alt="check mark" width="30"/>.

8.  Päivitä Mittaa-välilehden sininen kortti nuolipainikkeella tai avaa putken lomake uudelleen. Viimeisin mittaus ja muutos päivittyvät vasta tämän jälkeen. Kartan korostus päivittyy, kun avaat projektin uudelleen.

### 2.3.5 Mittauksen muokkaaminen

- Vain putken viimeisintä mittausta voi muokata, ja sitä voi muokata 72 tuntia tallennuksesta.
- Lomakkeen yläosa kertoo, onko mittaus muokattavissa. Jos mittaus on lukittu, lomake kertoo syyn.
- Tallennettuja mittauksia ei voi poistaa. Jos mittaus on virheellinen eikä sitä voi enää muokata, ilmoita siitä pääkäyttäjälle.

## 2.4 Kohteen etsintä maastossa (Tarkkuusnäkymä ja äänipalaute)

Kun etsit maastosta olemassa olevaa pistettä (esim. piilotettua pohjavesikaivoa tai vanhaa mittauspistettä), QField tarjoaa tarkan navigointityökalun ja äänipalautteen kohteen löytämiseksi senttimetrien tarkkuudella.

**1. Tarkkuusnäkymä (Precise View):** Kun navigoit valittuun kohteeseen ja saavut määritetyn tarkkuuskynnyksen sisäpuolelle, näytön navigointipaneelin alapuolelle avautuu automaattisesti pyöreä **Tarkkuusnäkymä (Stakeout dial)**.

- Näkymä ohjaa sinut tarkan kohdekoordinaatin päälle visuaalisen tutkakehän avulla.
- QField tulkitsee kohteen saavutetuksi ja värjää näkymän taustan vihreäksi, kun etäisyys kohteeseen miinus paikannuslaitteesi tarkkuus alittaa kymmenesosan (1/10) asettamastasi tarkkuuskynnyksestä. *(Esim. Jos kynnys on 1.0 m ja GPS-tarkkuus 0.05 m, laite näyttää vihreää 0.15 metrin säteellä kohteesta).*

**2. Äänipalaute (Audio feedback):** Jotta sinun ei tarvitse tuijottaa näyttöä kävellessäsi viimeisiä metrejä, QField käyttää äänimerkkejä (ping) heti, kun saavut tarkkuuskynnyksen alueelle. Mitä lähemmäksi kohdetta siirryt, sitä tiheämmin äänimerkki piippaa (kuten auton peruutustutka).

**3. Navigointiasetusten määrittäminen:** Voit säätää tarkkuuskynnystä ja näkymän asetuksia navigointipaneelin yläpalkista painamalla **Asetukset-kuvaketta (☰)**:

- **Äänipalaute (Audio proximity feedback):** Kytkee äänimerkit päälle tai pois.
- **Käännä näkymää (Rotate view):** Määrittää, pyöriikö tutkakehä liikkumisesi mukana vai onko se lukittu pohjoiseen.
- **Käännön lähde (Rotation source):**
  - *Kompassi (Compass):* Kääntää näkymää puhelimen oman magneettikompassin avulla.
  - *Liike (Movement):* Kääntää näkymää GPS-liikkeen suunnan mukaan. Aktivoiduu vasta liikkuessa yli 0.8 km/h, jotta paikallaan seisominen ei pyöritä kompassia.
- **Tarkkuuskynnyksen valitsin (Precision picker):** Tästä voit asettaa etäisyyden, josta tarkkuusnäkymä ja äänipalaute aktivoituvat (esim. 1.0 m).

### 2.4.1 Paikannusasetukset

Virheellisten sijaintitallennusten estämiseksi QFieldiin kannattaa asettaa kiinteät tarkkuusrajat:

1.  Avaa QFieldin päävalikko (hampurilaiskuvake vasemmassa yläkulmassa) ja valitse **Asetukset (hammasratas) → Paikannus (Positioning)**.
2.  Määritä seuraavat asetukset:
    - **Aktivoi tarkkuusindikaattori:** Aseta sopivat arvot Huonon tarkkuuden raja-arvoksi ja Erinomaisen tarkkuuden raja-arvoksi. Tällöin jos satelliittisignaali on liian heikko (esim. sankassa metsässä tai rakennuksen vieressä), QField varoittaa eikä salli pisteen luontia ilman erillistä hyväksyntää.
    - **Ota käyttöön keskimääräinen paikannusvaatimus**
      1.  **Havaintojen vähimmäismäärä:** Aseta tähän esim. 10 havaintoa.
    - **Antennikorkeuden kompensaatio:** Jos puhelinta tai GNSS-sauvaa pidetään mittaustangon päässä, syötä tähän sauvan pituus metreinä, jotta korkeuslukema lasketaan oikein maanpinnalle.

## 2.5 Ulkoisen tarkkuus-GNSS-vastaanottimen käyttö (Valinnainen)

Jos käytössä on erillinen RTK-tarkkuuslaite (kuten Emlid Reach, Trimble, Leica tai Garmin GLO), sen avulla voidaan saavuttaa huomattavasti puhelimen omaa GPS:ää tarkempi sijainti:

1.  Yhdistä vastaanotin puhelimen Bluetooth-asetuksissa.
2.  Avaa QFieldin **Asetukset → Paikannus → Laite (Device)**.
3.  Vaihda *Sisäinen GNSS (Internal)* asetukseen **Bluetooth-laite** ja valitse listalta liitetty vastaanotin.
4.  QField alkaa lukea suoraan laitteen NMEA-dataa, jolloin sijaintitarkkuus kartalla putoaa parhaimmillaan senttimetritasolle ja Z-korkeuslukema vastaa suoraan takymetrimittausta.

## 2.6 Aineiston synkronointi ja laadunvalvonta

1.  **Mobiililaitteessa:** Varmista kenttätyön päätteeksi, että kaikki avoimet lomakkeet on vahvistettu ja tallennettu.
2.  **Synkronointi takaisin järjestelmään:**
    - **Reaaliaikainen WFS/PostGIS:** Muutokset tallentuvat suoraan tietokantaan, kun laite on verkossa.
    - **Offline / GeoPackage -työnkulku:** Yhdistä mobiililaite tietokoneeseen ja suorita QGISissä **Synchronize from QField** -toiminto.
3.  **Laadunvalvonta QGISissä:** Avaa pohjavesipiste-taso ja varmista, että uudet havainnot näkyvät oikein kytkeytyneinä attribuuttitaulukon relaationäkymässä.
