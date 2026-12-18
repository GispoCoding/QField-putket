# Muutosloki

Tälle sivulle kerätään tärkeimmät tiedot projektin ja dokumentaation uusista ominaisuuksista. 

**18.12.2026**: Projektiversio HKI_QField_1812 (päivitys)

- Taso jää tyhjäksi, jos syvyyttä ei anneta, ja aina, kun syy on este, jäässä tai tukossa.
- Kartan korostus *Mitattu viimeisen 2 viikon aikana* näkyy myös, kun mittauksen syy on esimerkiksi este. Korostus päivittyy, kun projekti avataan uudelleen.
- Tasot näytetään ilman m-yksikköä ja etumerkin kanssa (esim. +19.68) Mittaa-välilehdellä, mittauslistassa, kuvaajassa ja putkikortin tasoissa.
- Mittaa-välilehden yläreunasta on poistettu viimeisimmän mittauksen päivä. Tasoruudun otsikko on *Viimeisin mittaus*, ja muutos edelliseen näytetään metreinä (esim. 0.00 m).
- Lisätieto näkyy vain putkikortissa. Putkikortista on poistettu projekti, alue (yläreunasta), laskunumero, lukko-laatikko ja tallennuspäivämäärä.
- Jos mittauskohtaa ei tiedetä, näytetään *Ei tietoa*.
- Korjattu virhe, jossa putken uusin mittaus näytti ilmoituksen *Pisteelle on tallennettu uudempi mittaus* eikä sitä voinut muokata.
- Korjattu virhe, jossa putkikortin Lopetettu- ja Automaatti-laatikoissa luki kaikilla putkilla *Kyllä*.
- Putkikortti sekä Mittaa- ja Diagrammi-välilehdet lukevat tiedot uudelleen, jos putki vaihtuu lomakkeen ollessa auki.

**17.12.2026**: Projektiversio HKI_QField_1812

- Kuvaajassa ja mittauslistassa näkyy putken koko mittaushistoria, ei vain vuoden 2025 alusta.
- Mittauslistan järjestysnumerossa on neljä numeroa (#0001), jotta lista pysyy oikeassa järjestyksessä myös yli 999 mittauksen putkilla.
- Vanhan mittauksen taso ei enää tyhjene, jos mittausta tallennetaan uudelleen ilman syvyyttä.

**17.12.2026**: Projektiversio v15

- Putkikortti tilaajan kommenttien mukaiseksi: koordinaatit yhdellä desimaalilla, yläosan rakenne, putkiaine ja suodatinmalli näytetään tallennettuna tekstinä, ja palaute- ja tila-rivit on poistettu.

**17.12.2026**: Projektiversio v14

- Kartalla oranssi neliö korostaa putket, joille on tallennettu tasomittaus viimeisen kahden viikon aikana.
- Mittaa-välilehden edellinen taso ja muutos sekä poikkeamavaroitus käyttävät putken uusinta tietokantaan tallennettua mittausta.

**17.12.2026**: Projektiversio v13

- Putkikortissa näkyy uusi tieto **Ei pilkkilistaan** (Kyllä/Ei).
- Putken tyyppi (pohjavesi, orsivesi tai muu), kaivo, lopetettu ja automaattimittaus luetaan tilaajan vahvistamien sääntöjen mukaan.

**13.12.2026**: Projektiversio v12

- Lopetetut putket on piilotettu oletuksena. Kaikki putket saa näkyviin valitsemalla tasopaneelista näkymän **Kaikki pisteet**.
- Mittauksen taso lasketaan automaattisesti putken mittaustasosta ja syötetystä syvyydestä. Mittauskohta (PP, SP tai MP) tulee putken tiedoista.
- Syy-valinnat vastaavat tietokannan koodeja. Kun syy on este, jäässä tai tukossa, tasoa ei tallenneta.
- Esteestä on pakko kirjoittaa selite kommenttikenttään.
- Tallentajaksi kirjoitetaan nimikirjaimet, ja lomake muistaa ne seuraavaan mittaukseen.
- Mittauslistan järjestysnumerot alkavat vanhimmasta mittauksesta (#001), ja uusin mittaus saa suurimman numeron. Listassa näkyy myös kellonaika.
- Vain putken viimeisintä mittausta voi muokata 72 tunnin ajan tallennuksesta. Mittauksia ei voi poistaa.
- Putkia ei voi lisätä eikä niiden tietoja muuttaa.
- Kuvaajan x-akselilla näkyvät alku- ja loppupäivä.
- Putkikortissa numerot näytetään kahdella desimaalilla, ja kentille on annettu uudet nimet.

**29.10.2026**:
 
- Tehty tämä template.
- Testattu toimivaksi
