# Sovelluskehitys-kurssin harjoitustyön eteneminen
Oli vaikea keksiä, minkälaisen sovelluksen voisi tehdä Vue.js kehystä ja avointa rajapintaa (API) käyttäen. Saatavilla olevat avoimet rajapinnat vaikuttivat liian laajoilta ja monimutkaisilta. Sitten sain vinkin Helsingin Sanomien keräämästä koronavirusdatasta. Se vaikutti riittävän yksinkertaiselta ja pieneltä aineistolta. 
Päätin kokeilla, saanko haettua kyseisen datan web-sivulleni.  

Datan hakemisen jälkeen lisäsin uusia ominaisuuksia vaiheittain. Keskityin aluksi javascript-koodin toimintaan. Etukäteen olin suunnittellut vain sen, että haen datan taulukkoon. Myöhemmin tein sivun ulkonäköön liittyviä parannuksia. Tein CSS-koodia ja lisäsin kuvia. Kaavioiden tekeminen osoittautui liian aikaa vieväksi enkä halunnut upottaa muiden tekemiä kaavioita sivuilleni. Linkkilistassa on kuitenkin linkkejä kaavioihin. Työ eteni kokeillen ja Vuen ominaisuuksia opetellen.

**Vaihe 1:** Datan hakeminen Vue-sovellukseen ja tallentaminen info-taulukkoon. Käytin Axios http-clientia. Axiosin käyttöön löytyi ohjeita Vuejs:n sivulta https://vuejs.org/v2/cookbook/using-axios-to-consume-apis.html. 

**Vaihe 2:** Datan järjestämien html-sivulle. Käytin taulukon `<tr>`-tagia ja siinä direktiiviä v-for. Päätin ottaa datasta id:n, päivämäärän, sairaanhoitopiirin ja tartuntamaan. Nämä ovat datassa englanniksi. 

**Vaihe 3:** Päivämäärän muokkaus. Taulukkoon tarvittiin vain vuosi, kuukausi ja päivä. Luultavasti päivä ja kuukausikin olisi riittänyt. Päivämäärän filtteröintiin löytyi ohjeita netistä. Huomionarvoista on, että kuukaudet alkavat nollasta. 

**Vaihe 4:** Datan kääntäminen. Dataa alkoi olla sen verran paljon, että halusin sen alkavan viimeisimmistä riveistä. Netistä löytyi erilaisia ohjeita. Päädyin yksinkertaiseen käskyyn ` this.info = response.data.confirmed.slice().reverse()` 

**Vaihe 5:** Otsikon ja tekstien lisääminen ja CSS-tiedoston tekeminen. Taulukon rivien alle tuli oranssit viivat. 

**Vaihe 6:** Datamäärän rajaaminen. Datarivejä alkoi olla jo niin paljon, että niitä kaikkia ei välttämättä halua nähdä. Computed-kohtaan lisäsin `limitedInfo(){ return this.limit ? this.info.slice(0,this.limit) : this.info }`. LimitedInfo tulee oletuksena, taulukon alareunassa on nappula "näytä enemmän", josta saa näkyviin kaikki rivit. Kun sitä painetaan, nappula katoaa ja esiin tulee nappula "näytä vähemmän". 

**Vaihe 7:** Tartuntamäärät. Taulukko antoi liian vähän informaatiota, halusin tietää sairaanhoitopiirien tartuntamäärät ja tartuntojen kokonaismäärän. Yritin ängetä lukumääriä laskevia funktioita Vue-sovelluksen methods-kohtaan, mutta sieltä en saanut niitä toimimaan. Päädyin laittamaan ne mounted() -funktion sisälle, jossa lukumäärät lasketaan siinä vaiheessa, kun data ladataan. Sairaanhoitopiirien nimistä tein taulukon etukäteen. Aluksi tallensin pelkät lukumäärät, mutta myöhemmin päädyin yhdistämään sairaanhoitopiirien nimet ja tartuntojen lukumäärät samaan tauluun. Html-sivulla hain tiedot `<div>`:n sisälle. 

**Vaihe 8:** Sivulle tarvittiin joku kuva, esimerkiksi Suomen kartta, jossa on sairaanhoitopiirit. Löysin kuntaliiton sivuilta https://www.kuntaliitto.fi/sites/default/files/media/file/Ervat_Sairaanhoitopiirit2019.pdf kartan, jonka muokkasin kuvankäsittelyohjelmalla. Tarkoituksena oli, että kuvassa olisi interaktiivisuutta. Tein muokkaamaani kuvaan linkkejä Thinglink-sivustolla, mutta kuvan julkaiseminen olikin maksullista, joten en voinut käyttää sitä. Kuva jäi siis staattiseksi kuvaksi. 

**Vaihe 9:** Recovered-data, valikko ja yläreunan kuva. Sivulle tarvittiin lisää sisältöä. Päätin listata myös recovered -datan, vaikka siihen ei ehkä tule enää uusia tietoja. Sivun yläreunaan halusin saada jonkun aiheeseen sopivan kuvan, jonka löysinkin Pixabaystä. Leikkasin siitä kuvankäsittelyohjelmassa sopivan palan. Tein yläreunaan myös navigointilinkit.

**Vaihe 10:** CSS-tiedoston muokkausta ja linkit. Laiton sivun alareunaan linkkejä ja testasin sivun ulkonäköä erilaisilla CSS-asetuksilla. 

**Vaihe 11:** Viimeisimmät tartunnat. Halusin vielä tietää kuluvan päivän tartunnat. Tässäkin tapauksessa päädyin lasketaan ne mounted -funktion sisällä. Yritin kyllä monenlaisia muitakin ratkaisuja. Huomasin, että minun täytyy muuttaa päivämäärä ISO 8601 muotoon, koska haetussa datassa se oli siinä muodossa. Lisäksi huomasin, että voin ottaa vain päivämäärän alkuosan, koska mukana oli kellonaika. Se onnistui melko helposti `this.today= date.toISOString().slice(0,10);`. Olisinpa tiennyt sen jo vaiheessa 3.

**Vaihe 12:** Sivun keskittäminen ja taustaväri. Halusin saada sivun keskelle ruutua ja se vaati jälleen netin tutkiskelua. Ohjeita luettuani, tajusin, että eihän sivua voi keskittää, jos sen leveyttä ei ole määritelty. CSS-koodissa lisäsin rivit `margin: 0 auto; width: 80%`;.  Taustaväriksi otin yläreunan kuvasta poimitun värin. 

**Vaihe 13:** Tiedostojen siirtäminen Filezillalla palvelimelle ja päivitykset githubiin. Sivut olivat nyt valmiit eikä siirrossa ollut ongelmia.

**Vaihe 14:** Sivujen latautumiseen liittyvän ongelman ratkaiseminen. Sivujen latautumisvaiheessa tapahtuva virheilmoituksen `{{message}}` välähtely jäi vielä vaivaamaan. Virheilmoituksen oli tarkoitus latautua message-muuttujasta, jos dataa ei saada ladattua. Päätin kokeilla, pystyisikö ongelman ratkaisemaan komponentin avulla. Tein komponentin, joka sisältää melko korkean divin ja sen sisällä olevan viestin. Nyt sivu lataa kyseisen komponentin virhetilanteessa. Mitään välähtelyä ei enää esiinny. Tartuntamäärät vielä välähtelevät, mutta päätin antaa niiden välähdellä. 

Sovelluksen tekeminen eteni iteratiivisesti ja sovellusta vähitellen kehittäen. Yllä olevan listan perusteella saattaa vaikuttaa, että työ sujui helposti ja nopeasti, mutta ei todellakaan. Työn aloittamisvaiheessa Vuen periaatteet ja datan käsittely olivat vielä täysin epäselviä. Luultavasti listastani puuttuu monta vaihetta, sillä tein sovellusta parin viikon aikana lähes joka päivä. Aikomus oli tehdä sivuille vielä jonkinlainen diagrammi, mutta koska aikaa ei ole loputtomasti, päätin tyytyä taulukoihin.   

