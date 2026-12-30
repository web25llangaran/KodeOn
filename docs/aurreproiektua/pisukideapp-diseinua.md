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
7. [Edukien lizentzia](#7-edukien-lizentzia)
8. [Erabilgarritasuna eta irisgarritasuna](#9-erabilgarritasunaren-eta-irisgarritasuna)
9. [Bibliografia eta webgrafia](#10-bibliografia-eta-webgrafia)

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

### 5.2. Tipografia<br>

Letra-tipo bakarra erabiliko da aplikazio osoan: **Figtree**, Google Fonts-etik hartuta. Forma geometriko eta borobilduak ditu, logoarenaren antzekoak, eta tamaina txikietan ere ondo irakurtzen da.

| Elementua | Tamaina | Lodiera | Lerro-altuera |
| :--- | :----: | :----: | :----: |
| **Orriaren izenburua (H1)** | 44px | Bold (700) | 1.15 |
| **Atalaren izenburua (H2)** | 24px | Bold (700) | 1.3 |
| **Pisuaren izena** | 20px | Bold (700) | 1.3 |
| **Txartelen eta zerrendako elementuen izenburua** | 18px | SemiBold (600) | 1.4 |
| **Sarrerako testua** | 18px | Regular (400) | 1.5 |
| **Testu-gorputza eta eremuak** | 16px | Regular (400) | 1.5 |
| **Botoiak** | 16px | SemiBold (600) | 1.2 |
| **Menua, oineko estekak eta eremuen etiketak** | 14px | SemiBold (600) | 1.5 |
| **Bigarren mailako datuak** | 14px | Regular (400) | 1.5 |
| **Egoera-etiketak** | 13px | SemiBold (600) | 1.5 |

**Erabiltzeko irizpideak:**

- **Izenburu nagusia:** H1 bakarra orri bakoitzean, -0,02em-ko letra-tartearekin. Mugikorrean 32px izango ditu.
- **Zenbatekoak:** SemiBold pisuarekin eta eskuinean lerrokatuta, erraz alderatzeko (adib., 36,00 €).
- **Datak:** formatu bera zerrenda guztietan: urtea/hilabetea/eguna (adib., 2026/12/29).
- **Letra larriak:** ez da testu osorik letra larriz idatziko.
- **Tamaina unitateak:** kodean `rem` erabiliko da, erabiltzaileak nabigatzailean aukeratutako tamaina errespetatzeko.

### 5.3. Ikonoak<br>

Webguneak itxura profesionala, atsegina eta irisgarria izateko, ikonoek irizpide hauek bete behar dituzte:

- **Estilo-koherentzia bateratua:**

   - Webgune osoan ikono-familia bera erabiliko da: **Lucide**.

   - Ertz borobildudun ikonoak erabiliko dira, tipografiarako gomendatutako estiloarekin bat egiteko.

- **Argitasuna eta intuitibotasuna:**

   - Ikonoa berez ulertu behar da.

- **Formatua, SVG nahitaez:**

   - React-en `lucide-react` liburutegiaren bidez txertatuko dira. Kalitaterik galdu gabe handitzen dira, eta kolorea CSS bidez aldatzen da.

**Tamainak:**

| Erabilera | Ikonoa | Kutxa |
| :--- | :----: | :--- |
| **Botoien barruan** | 20px × 20px | Botoiarena |
| **Atalen eta txartelen izenburuetan** | 20px × 20px | 40px × 40px, 12px-ko ertz borobildua |
| **Zerrendako elementuetan** | 20px × 20px | 40px × 40px, atzealdea #F5F6FA |

- **Kolore-armonia:**

Aurreikusitako paletako tonuak erabiliko dira. Atal nagusien kutxak horiak izango dira (#FFC145). Gainerakoak, zuriak edo gris argiak.

### 5.4. Botoiak<br>

- **Botoi-hierarkia eta koloreak:**

| Botoi mota | Atzealdea | Ertza | Testua | Hover | Erabilera |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Nagusia** | Horia (#FFC145) | Gabe | Tinta (#14192E) | #F5B32E | Orriko ekintza nagusia: «Sartu», «Izena eman», «Gorde aldaketak», «Pisura batu», «Pisua sortu» |
| **Ertzduna** | Zuria (#FFFFFF) | 1px, tinta | Tinta (#14192E) | #F5F6FA | Bigarren mailako ekintzak: «Saioa hasi», «Kode berria sortu», «Pisuan jarraitu», «Utzi» |
| **Ertzduna, epela** | Zuria (#FFFFFF) | 1px, tinta | Tinta (#14192E) | #FFF0D2 | Ertzduna bera, hori argiko banden barruan: «Ikusi iragarkiak» |
| **Ertzik gabea** | Gardena | Gabe | Tinta (#14192E) | #F5F6FA | Zerrendetako ekintzak eta goiburua: editatu, ezabatu, «Profila», «Saioa itxi» |
| **Suntsitzailea** | Tinta (#14192E) | 1px, tinta | Zuria (#FFFFFF) | #5B6178 | Baieztapen-orrietan bakarrik: «Ezabatu», «Pisutik irten» |

- **Botoien neurri teknikoak:**

| Mota | Altuera | Padding-a | Testu-tamaina |
| :--- | :----: | :----: | :--- |
| **Testuduna** | 44px | 16px alboetan | 16px (SemiBold) |
| **Ikonoa bakarrik** | 44px | 44px × 44px-ko laukia | Testurik gabe |

Botoiaren 44px-ko altuera hatzarekin eroso sakatzeko aukeratu da.

- **Estiloa eta forma:**

   - Ertz borobildua (border-radius): 12px. Goxoagoak eta hurbilagoak dira


- **Gehitzeko botoiak:**

   - Elementu berri bat gehitzeko, ikonoa bakarrik duen botoi ertzduna erabiliko da.

   - Ikonoak elementua eta «+» ikurra elkartuko ditu, eta sagua gainean jartzean izena erakutsiko du.

| Ekintza | Ikonoa (Lucide) | Esanahia |
| :--- | :--- | :--- |
| **Zeregina gehitu** | `ListPlus` | Zeregin berria |
| **Gastua gehitu** | `CirclePlus` | Gastu berria |
| **Oharra gehitu** | `FilePlus` | Ohar berria |
| **Pisukidea gonbidatu** | `UserPlus` | Pisukidea gonbidatu |

- **Interaktibitatea:**

   - Hover (sagua gainean dela): atzealdearen kolorea aldatuko da. Ez da itzalik erabiliko.

   - Focus (teklatuarekin): 2px-ko marra tinta kolorekoa, botoitik 2px-ra.

### 5.5. Irudiak<br>

- **Ilustrazioak:** hasierako orrian bakarrik. Lerrokoak, tinta kolorekoak, hori eta berde ukitu txikiekin.

- **Pisuaren argazkia:** karratua, 112px × 112px, 12px-ko ertz borobilduarekin. Argazkirik ez badago, etxe-ikono grisa erakutsiko da #F5F6FA atzealdearen gainean.

- **Iragarkietako argazkiak:** argi naturalekin eta gela osoa erakustea gomendatzen da (hau erabiltzailearen ardura da).

- **Erabilgarritasunari** dagokionez:

   - Argazkiak WebP edo AVIF formatuan emango dira, gehienez 150 KB-koak. Logoa eta ilustrazioak, SVG formatuan.


- **Irisgarritasunari** dagokionez:

   - Informazioa ematen duten irudiek deskribapen-testua (`alt`) izango dute (adib., «Ametzola pisuaren argazkia»).

   - Irudi apaingarriek `alt=""` izango dute, pantaila-irakurgailuek ez irakurtzeko.

   - Irudi bakoitzak `width` eta `height` izango ditu, orria kargatzean edukia mugi ez dadin.

<br>

## 6. Prototipoa

Prototipoa Figma.com IAren bidez burutu da, eta ondorengo estekan aurkitzen da: [Figma prototipoa](https://www.figma.com/make/paVRaVaLae6bxmMRm9jpJt/Pisukideapp-Diseinua?p=f&t=L1BIk3Hxt3uOYyCb-0)

<br>

## 7. Edukien lizentzia

Edukien lizentziari dagokionez, ondorengo lerrotan jasota geratzen da erabiliko diren lizentzia iturriak:

- **Tipografia:**
  
  Google Fonts erabiliko da letra motentzat. Hau kode irekiko lizentzia da. Dohakoa.

- **Ikonoak:**

  Lucide familia, ISC lizentzia du, software libreko lizentzia bat da. Dohakoa.
  
- **Irudiak:**

  Webgune honetarako irudiak erabiltzaileek igotakoak izango dira.

  <br>

## 8. Erabilgarritasuna eta irisgarritasuna

   Pisukideapp web app-a garatzean erabilgarritasuna ardatz nagusietako bat izango da, erabiltzaile-profil anitza (gazteak eta weberako ohitura gutxiko pertsona helduak) kontuan hartuta.

Kontuan hartu beharrekoak:

ISO 9241-11: efikazia (partekatutako pisuen kudeaketa garbia, etxeko lanak banatu eta erregistratu, baita gastuen kudeaketa fidagarri eta samurra), efizientzia (klik eta esfortzu gutxi) eta gogobetetasuna (esperientzia positiboa).

Nielsenen 10 heuristikoak: 

- Egoeraren ikusgarritasuna: Zeregin eta gastu bakoitzak bere egoera erakutxiko du; eginda/egiteko, ordainduta/ordaindu gabe, ...

- Hizkuntza ulergarria: Hitz teknikoak ekidin eta egunerokoak erabiliko dira: Nire pisua, zorrak, pisura batu, ...

- Kontrola eta askatasuna: Zeregin bat editatu edo ezabatzean Utzi botoia, ....

- Koherentzia: Botoi horiak ekintza nagusia adieraziko du beti («Sartu», «Gorde aldaketak»), arkatza beti editatzeko da, ...

- Erabilera malgutasuna: Azken oharrak Nire pisua orrian egongo dira, beste orrira joan beharrik gabe ...

- Erroreen prebentzioa: Ezabatu aurretik, baieztapena eskatuko da, formularioek «(aukerakoa)» eta «Gutxienez 8 karaktere» adierazten dute, ...

- Menuak ikusgai: Sei atal nagusiak beti ikusgai egongo dira goiburuan. Erabiltzaileak ez du gogoratu beharko non dagoen gauza bakoitza.

- Diseinu minimalista: Hondo zuria, hori gutxi eta helburu batekin, eta txartel bakoitzean beharrezko informazioa bakarrik, ...

- Akatsen konponbidea: Zorrak dituenak pisutik irten nahi badu, mezuak arazoa eta irtenbidea emango dizkio: «Pisutik irten aurretik, kitatu zorrak bi noranzkoetan».

   Gaur egunera egokitzeko ere kontutan izan dira:
   
- Irisgarritasuna: alt testuak, aria-label atributuak, kontraste nahikoa eta teklatuarekin nabigatzeko aukera.
  
- Mobile first eta abiadura: botoi handiak, beheko nabigazio barra iraunkorra, irudi arinak (WebP/AVIF) eta 2 segundo azpiko karga.
  
- Irakurketa-ereduak: informazio garrantzitsuena eta ekintza-deiak toki egokian jarriko dira.

Emango diren pausoak:

- Analisi heuristikoa: prototipoa Nielsenen 10 printzipioen arabera berrikusi, eta aurkitutako arazoak zuzendu.
  
- Irisgarritasun-berrikuspena kodea garatzean: kontrastea, testu-tamainak eta alt testuak egiaztatu.
  
- Irisgarritasuna bermatzeko tresna automatikoen erabilpena:

   - VS Code-n: axe Accessibility Linter, kodea garatu bitartean, idaztean, irisgarritasun akatsak bilatzen ditu.

   - Colour Contrast Analyzer: Estilo gidan aukeratutako koloreen arteko kontrastea nahiko dela ziurtatzeko.

   - Nabigatzaile luzapenak: WAVE, Lighthouse.

- Irisgarritasuna bermatzeko eskuzko frogak burutuko dira txantiloi bat jarraituaz sprint bakoitzaren amaieran:

   - Teklatu proba.

   - Zooma eta reflow.

   - Testu tartea.

   - Irudiak.

   - Egitura.

   - Formularioak.

   - Multimedia eta mugimendua.

   - Hizkuntza, ARIA, egoerak.
  
- Hobekuntzak eta berriz probatzea: emaitzen arabera diseinua doitu eta aldaketak berrikusi.

<br>

## 9. Bibliografia eta webgrafia

Pisukideapp webgunearen diseinua burutzerako orduan, ondorengo iturriak kontsultatu dira:

- Erabilgarritasuna, diseinu-printzipioak, irisgarritasuna, estilo-gida, tipografia eta baliabide teknikoak:

   - Miguel Altuna Lanbide Heziketa (2026-2027) ikasmateriala.
   - Tipografia: [Google Fonts](https://fonts.google.com/)
   - Koloreak: [Realtimecolors](https://www.realtimecolors.com/)
   - Ikonoak: [Lucide Icons](https://lucide.dev/icons/)
   - [IA Figma](https://www.figma.com/)
   - [IA Claude](https://claude.ai/)
