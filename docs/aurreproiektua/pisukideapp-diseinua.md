# pisukideapp

<br>

## Aurkibidea

1. [Sarrera](#1-sarrera)
2. [User profila](#2-user-profila)
3. [Krokisa](#3-krokisa)       
   3.1. [Mobila](#31-mobila)<br>
   3.2. [Eskritorioa](#32-eskritorioa)
4. [Nabigazio mapa](#4-nabigazio-mapa)
5. [Estilo gida](#5-estilo-gida)     
   5.1. [Koloreak](#51-koloreak) <br>
   5.2. [Tipografia](#52-tipografia) <br>
   5.3. [Ikonoak](#53-ikonoak) <br>
   5.4. [Botoiak](#54-botoiak) <br>
   5.5. [Irudiak](#55-irudiak) <br>
6. [Prototipoa](#6-prototipoa)


<br>

## 1. Sarrera
Dokumentu honetan, pisukideapp web app-aren diseinua jaso da.
<br>
Erabiltzaile profilak, krokisak, nabigazioa mapa, prototipoa, erabilgarritasuna eta irisgarritasuna zehaztu dira, mobil first kontuan izanik.

Web app hau, pisu partekatuetan ematen den eguneroko kudeaketa erraztu eta etxebizitzaren funtzionamendu orokorra koordinatzeko sortuko da. Etxeko zereginak antolatu eta gastuak modu garden eta eraginkorrean banatuz.

<br>

## 2. User profila
Nahiz eta hasiera baten web app-aren ideia unibertsitateko ikasleen artean antzeman den beharrizan batetatik sortu den, negozio ideia bezala, hau edozein ingurunetara hedatzeko prest utzi nahi da.
<br>
Beraz, hau kontuan izanik, Web app-ra hurbilduko den erabiltzailea anitza izango dela kontuan izan behar da, adin eta egoera sozio-ekonomikoa definitu gabeko pertsona izango da. 
<br>
Gazteak orokorrean esperientzia handiarekin hurbilduko dira web app-ra, baino bada perfil helduago bat, webguneekiko harreman txikia izanik nahikoa ezezagutzarekin hurbilduko dena. Hori dela eta, ezin bestekoa den irisgarritasunaz gain, web app-a diseinatu eta garatzean, honen erabilgarritasuna kontu handian hartuko da.

Horretaz gain, Web app honetako erabiltzaileen artean bi profil nagusi identifikatu dira:
- **Arduraduna:** Honek, partekatutako pisu horretako ardura izango du pisukideapp web aplikazioan. Berau izango da pisua sortu eta administratzaile lanak burutuko dituena pisu horri dagokionez.
- **Kidea:** Arduradun batek sortu duen pisu batetako kidea izango da pisukideapp web aplikazioan. Konpartitutako pisuan arduraduna ez diren beste pertsona guztien profila izango da hau. Norberaren gastu eta zereginak kudeatuko dituelarik app-an.

<br>

## 3. Krokisa

Krokisa burutzean **Mobile first** izan da kontutan. Web app-aren erabilerarik ugariena mobil bidez izango dela uste bait da.
Ondorengo irudietan jaso da webguneak izango duen eskema, bertan ez dira kontutan izan ez kolore, ez tipografia, etab. Hauek estilo-gida eta prototipoan zehaztuko bait dira.

### 3.1. Mobila

Mobileko krokisa burutzen erabilgarritasuna eta irisgarritasuna izan dira kontutan. Hamburger menuaz gain, botoi handiak erabiliz.

Mobile krokisak orri nagusia, nire pisua eta zereginak orrientzat:

![Mobile prototipoa, 3 orri](../irudiak/Diseinua/Krokisa/MobilKrokisak.png)



### 3.2. Eskritorioa

Eskritorioan pantaila zabalera aprobetxatzen da. Ematen den informazioa errepikakorra izan ez dadin zainduz.
Orri guztietan goiburu bera definitu da, logoa, menua -hau ez da agertuko erregistrorik gabe- eta erregistro aukerak ezarriz. Footerra ere berdina izango da orri guztietan.

Eskritorio krokisa, hasiera:
Eskritorioa-Zereginakorria
![Eskritorio krokisa, hasiera](../irudiak/Diseinua/Krokisa/Eskritorioa-Orrinagusia.png)

Eskritorio krokisa, nire pisua orria:

![Eskritorio krokisa, nire pisua](../irudiak/Diseinua/Krokisa/Eskritorioa-Nirepisuaorria.png)

Eskritorio krokisa, zereginak:

![Eskritorio krokisa, zereginak](../irudiak/Diseinua/Krokisa/Eskritorioa-Zereginakorria.png)

<br>

## 4. Nabigazio mapa

Web app-ak zazpi orri nagusi izango ditu: Hasiera, nire pisua, zereginak, gastuak, zorrak, iragarkiak eta oharrak orriak. Hauetaz gain, erregistro orria, eta lau puntu nagusien -zereginak, gastuak, iragazkiak eta oharrak- CRUD-ak jasotzen direneko orriak ere.
Hauek hiru mailatan banatuko dira:

1. Maila: Hasiera orria.
2. Maila: Nire pisua, zereginak, gastuak, zorrak, iragarkiak eta oharrak.
3. Maila: puntu nagusien CRUD-ak.

Webgunearen antolaketa eta nabigazioaren parte garrantzitsuena definitu da ondorengo irudian:

![Nabigazio mapa](../irudiak/Diseinua/NabigazioMapa.png)

Irudian adierazitako loturez gain kontutan izan behar dira eman daitezkeen lotura (nabigazio) horizontal guztiak, web app-ko goiburuan dagoen menuaren bidez.

<br>

## 5. Estilo gida

Estilo gida honetan, **pixukideapp**, pisu partekatu baten kudeaketa integralerako plataforma burutzeko jarraituko diren diseinu arau eta gomendioak jaso dira.
Web app honetan ezer aportatu nahi bada edo inplementazioan parte hartuko bada, bertan zehaztutako jarraibideak zehatz mehatz bete behar dira.

Estiloaren oinarria: **garbia, minimalista, gaztea baina serioa, hondo zuri askorekin.**

### 5.1. Koloreak<br>

Pisu bat partekatzeak dirua, etxeko lanak eta ohiturak partekatzea esan nahi du, eta horrek tirabirak sor ditzake. Horregatik, pisukideapp-en koloreek giro atsegina eta orekatua helarazi nahi dute, gaiak lasai eta argi kudeatzeko. Bi kolorek ematen diote izaera aplikazioari: horiak eta berdeak.

**Horia** da markaren kolorea. Kolore beroen artean distiratsuena eta energia gehien ematen duena da: alaitasuna, berotasuna eta zoriontasuna iradokitzen ditu. Ekintza nagusietan erabiltzen da, etxeko kudeaketa zama gisa baino gehiago elkarrekin egiten den zerbait bezala aurkezteko.

**Berdea** da bigarren mailako kolorea. Lasaigarria, orekatua eta freskagarria da: egonkortasuna eta harmonia adierazten ditu. Zeregin bat eginda edo gastu bat ordainduta dagoenean agertzen da, pisuko kontuak orekan daudela erakusteko.

Bi kolore horiek indarra izan dezaten, gainerakoa neutroa da: zuriak garbitasuna eta argitasuna ematen ditu, eta tintak seriotasuna eta konfiantza.

| Funtzioa | Kolorea | Hex kodea | Sentsazioa | Helburua |
| :--- | :--- | :----: | :--- | :--- |
| **Kolore nagusia** | Horia | #FFC145 | Alaitasuna, berotasuna, energia eta zoriontasuna | Marka eta ekintza nagusiak: logoa, botoi nagusiak, ikono nabarmenak eta azpimarrak |
| **Bigarren mailako kolorea** | Berdea | #2EDC9A | Lasaitasuna, oreka, egonkortasuna eta harmonia | Ondo dagoena adieraztea: «Eginda», «Ordainduta» |
| **Atzeko plano nagusia** | Zuria | #FFFFFF | Garbitasuna, argitasuna eta ordena | Orriak, txartelak eta formularioak |
| **Testua eta egitura** | Tinta | #14192E | Seriotasuna, konfiantza eta sendotasuna | Testuak, ertzak eta ekintza suntsitzaileak |
| **Bigarren mailako testua** | Grisa | #5B6178 | Diskrezioa | Informazio osagarria: datak, egileak, azalpenak |
| **Bigarren mailako atzeko planoa** | Gris argia | #F5F6FA | Arintasuna eta lasaitasuna | Atalak bereiztea: panelak, oina eta ikono-kutxak |
| **Banda nabarmenak** | Hori argia | #FFFCF5 | Goxotasuna eta hurbiltasuna | Arreta leunki erakartzea: iragarkiak eta azken oharrak |
| **Banda nabarmenen ertza** | Hori argiaren ertza | #EADBC0 | Berotasun leuna | Hori argiko banden ertza eta barruko marrak |
| **Errorea** | Gorria | #C62F3B | Alerta eta premia | Errore- eta blokeo-mezuak bakarrik. Ez da botoietan erabiliko |
| **Txartelen ertza** | Ertz-grisa | #E3E5EC | Ordena, argitasuna eta zehaztasuna | Txartelen ertzak eta zerrendetako bereizleak |
| **Eremuen ertza** | Eremu-grisa | #858BA0 | Ordena, argitasuna eta zehaztasuna | Formularioetan non idatzi behar den erakustea |

![pisukideapp-en kolore-paleta: bost kolore nagusi eta sei osagarri](../irudiak/Diseinua/EstiloGidaKOLOREAK.png)

Paleta [Realtime Colors](https://www.realtimecolors.com/?colors=14192e-ffffff-ffc145-2edc9a-5b6178&fonts=Figtree-Figtree) tresnan probatu da, koloreek webgune batean elkarrekin nola funtzionatzen duten ikusteko:

![Paleta Realtime Colors tresnan aplikatuta](../irudiak/Diseinua/EstiloGidaKoloreakRealtimeColors.png)

**Erabiltzeko irizpideak:**

- Horiaren eta berdearen gainean, testua beti tinta kolorekoa izango da (#14192E).
- Horia eta berdea ez dira inoiz testurako erabiliko hondo argien gainean.
- Egoera bat ez da kolorearekin bakarrik adieraziko: testua ere izango du beti.

**Kontrastea (WCAG 2.2, AA maila: gutxienez 4,5:1):**

| Testua | Atzealdea | Kontrastea |
| :--- | :--- | :----: |
| Tinta | Zuria | 17,4:1 |
| Tinta | Gris argia | 16,1:1 |
| Tinta | Horia | 10,7:1 |
| Tinta | Berdea | 9,8:1 |
| Grisa | Zuria | 6,1:1 |
| Grisa | Gris argia | 5,7:1 |
| Gorria | Zuria | 5,4:1 |
