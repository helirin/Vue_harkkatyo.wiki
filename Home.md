# Sovelluskehitys-kurssin harjoitustyön eteneminen
Oli vaikea keksiä, minkälaisen sovelluksen voisi tehdä Vue.js kehystä ja avointa rajapintaa (API) käyttäen. Saatavilla olevat avoimet rajapinnat vaikuttivat liian laajoilta ja monimutkaisilta. Sitten sain vinkin Helsingin Sanomien keräämästä koronavirusdatasta. Se vaikutti riittävän yksinkertaiselta ja pieneltä aineistolta. 
Päätin kokeilla, saanko haettua kyseisen datan web-sivulleni.  

Datan hakemisen jälkeen lisäsin uusia ominaisuuksia vaiheittain. Keskityin aluksi javascript-koodin toimintaan. Etukäteen olin suunnittellut vain sen, että haen datan taulukkoon. Myöhemmin tein sivun ulkonäköön liittyviä parannuksia. Tein CSS-koodia ja lisäsin kuvia. Kaavioiden tekeminen osoittautui liian työlääksi enkä halunnut upottaa muiden tekemiä kaavioita sivuilleni. Linkkilistassa on linkkejä kaavioihin.

**Vaihe 1:** Datan hakeminen Vue-sovellukseen ja tallentaminen info-taulukkoon. Käytin Axios http-clientia. Axiosin käyttöön löytyi ohjeita Vuejs:n sivulta https://vuejs.org/v2/cookbook/using-axios-to-consume-apis.html. 

**Vaihe 2:** Datan järjestämien html-sivulle. Käytin taulukon `<tr>`-tagia ja siinä direktiiviä v-for. Päätin ottaa datasta id:n, päivämäärän, sairaanhoitopiirin ja tartuntamaan. Nämä ovat datassa englanniksi. 

**Vaihe 3:** Päivämäärän muokkaus. Taulukkoon tarvittiin vain vuosi, kuukausi ja päivä. Luultavasti päivä ja kuukausikin olisi riittänyt. Päivämäärän filtteröintiin löytyi ohjeita netistä. Huomionarvoista on, että kuukaudet alkavat nollasta. 

**Vaihe 4:** Datan kääntäminen. Dataa alkoi olla sen verran paljon, että halusin sen alkavan viimeisimmistä riveistä. Netistä löytyi erilaisia ohjeita. Päädyin yksinkertaiseen käskyyn ` this.info = response.data.confirmed.slice().reverse()` 

**Vaihe 5:** Otsikon ja tekstien lisääminen ja CSS-tiedoston tekeminen. Taulukon rivien alle tuli oranssit viivat. 

**Vaihe 6:** Datamäärän rajaaminen. Datarivejä alkoi olla jo niin paljon, että niitä kaikkia ei välttämättä halua nähdä. `limitedInfo(){ return this.limit ? this.info.slice(0,this.limit) : this.info }`. LimitedInfo tulee oletuksena, taulukon alareunassa on nappula "näytä enemmän", josta saa näkyviin kaikki rivit. Kun sitä painetaan, nappula katoaa ja esiin tulee nappula "näytä vähemmän". 

**Vaihe 7:** Taulukko antoi liian vähän informaatiota, halusin tietää sairaanhoitopiirien tartuntamäärät ja tartuntojen kokonaismäärän. Yritin ängetä lukumääriä laskevia funktioita Vue-sovelluksen methods-kohtaan, mutta sieltä en saanut niitä toimimaan. Päädyin laittamaan ne mounted() -funktion sisälle, jossa lukumäärät lasketaan siinä vaiheessa, kun data ladataan. Sairaanhoitopiirien nimistä tein taulukon etukäteen. Aluksi tallensin pelkät lukumäärät, mutta myöhemmin päädyin yhdistämään sairaanhoitopiirien nimet ja tartuntojen lukumäärät samaan tauluun. Html-sivulla hain tiedot `<div>`:n sisälle. 

**Vaihe 8:** Kuviakin saisi olla, esimerkiksi Suomen kartta, jossa on sairaanhoitopiirit. Löysin kuntaliiton sivuilta kartan, jota muokkasin kuvankäsittelyohjelmalla. Tarkoituksena oli, että kuvassa olisi interaktiivisuutta. Tein siihen linkkejä Thinglink-sivustolla, mutta kuvan julkaiseminen olikin maksullista, joten en voinut käyttää sitä. Kuva jäi siis staattiseksi kuvaksi. 

**Vaihe 9:**

