# Datu Basea

<br>

## Aurkibidea

1. [Sarrera](#1-sarrera)
2. [MySQL - pisukideapp](#2-mysql---pisukideapp)
3. [PostgreSQL - Odoo](#3-postgresql---odoo)
4. [Ondorioa](#4-ondorioa)

<br>

## 1. Sarrera
Dokumentu honetan, pisukideapp web app-a eta Odoo plataformaren arteko integrazio eta funtzionamendu egokirako, beharrezko diren datu baseen diseinua jaso da.
<br>
Bi datu base ezberdin erabiliko dira:

- Pisukideapp web app-a MySQL datubaseaz arituko da lanean.

- Odoo plataforma PostgreSQL, datubaseaz, defektuz erabiltzen duena. Hau egokitu egingo da proiektu honen beharretara.

<br>

## 2. MySQL - pisukideapp
Datu base hau hutsetik sortuko da, pisukideapp webgunearen behar berezietarako diseinatuz.

Diseinu honetan kontuan izango da Odoo app-a PostgreSQL datu baseaz elkarlanean arituko dela. Hori dela datu baseko entitateek (taulaek) hainbat atributu bereziren beharra izango dute:

- Egoera

- Odoo-id

<br>

Urrengo irudian pisukideapp-ko db-aren entitate erlazio eredua definitu da: 

![Pisukideapp - DB - Entitate erlazio eredua](../irudiak/DB/pisukideapp-EntitateErlazioEredua.png)

<br>

Honetan oinarrituz ondorengo eredu relazionala sortu da:

![Pisukideapp - DB - Eredu relazionala](../irudiak/DB/pisukideapp-EreduRelazionala.png)

<br>

## 3. PostgreSQL - Odoo
Pisukideapp-eko datu basea ez bezala, PostgreSQL datubasea ez da hutsetik hasiko, nahiz eta erregistroak hutsik egon Odoo plataformara egokitutako hainbat taula izango ditu dagoeneko. Eta burutu beharreko lana, hau egokitzea izan da, elkarlan egoki bat emateko bi app-en artean.

Horretarako, adibidez, postgreSQL-eko taula bat egokitu behar izan da, res.partner (kontaktuena), atributu hauek gehituz: pisua_id, rola, pidukidea_da. Baita modulo berriak sortu ere, dagokien modeloekin (datu basean taulak bezela funtzionatuko dutenak).

Detailez definitzen dira diseinu hauek urrengo irudietan.

Odoo plataforman, elkar lanerako sortuko diren moduloak definitzen direneko irudia:

![Odoo moduloak](../irudiak/DB/OdooModuloak.png)

<br>

Honetan oinarrituz ondorengo modeloak sortu dira modulo horiekin lanean aritzeko:

![Odoo modeloak](../irudiak/DB/OdooModeloak.png)

<br>

## 4. Ondorioa
Beraz bi datu base ezberdinekin arituko gara lanean. Bakoitza bere ezaugarri taula eta atributuekin. Baina, odoo_id eta egoera bezalako atributu eta garapen egoki bateaz, datuen konsistentzia eta segurtasuna bermatuko dira.

Atzealde operatiboan Odoo integratuko da. Odoo-k jasoko du informazio guztia. Aplikazioa erabili nahi duten erabiltzaileak pisukideapp web app-an arituko dira, ez dute Odoo-ko plataformara sarbiderik izango, nahiz eta hemen jasota egongo diren kontaktu gisa.

Odoo plataforman aldiz bi erabiltzaile sortu beharko dira: **KodeOn** eta **Laravel API**.  **admin** berezkoa da, eta bisitariak (odooko web orria ikusteko) ez du kontu beharrik.

| Nor | Sortu? | Nola sartzen da | Zertarako |
|---|---|---|---|
| `admin` | Ez, badago | Emaila eta pasahitza | Moduluak instalatu eta Odoo konfiguratu |
| KodeOn | Bai | Emaila eta pasahitza | Odoon sortutako modulo berriak kudeatzeko |
| Laravel API | Bai | API gakoa, `.env` fitxategian | Laravelek datuak irakurri eta bidali ahal izateko |
| Bisitaria | Ez | Ez da sartzen | Odoo-ko web orria ikusteko |

**Baimenak**

Baimenak taldeei emango zaizkie, eta erabiltzailea taldean sartzen da. Bi taldeak `pisukide_oinarria` moduluan sortzen dira.

| Modeloa | KodeOn taldea | Laravel API taldea | Bisitaria |
|---|---|---|---|
| `pisukide.pisua` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |
| `res.partner` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |
| `pisukide.zeregina` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |
| `pisukide.gastua` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |
| `pisukide.zorra` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |
| `pisukide.iragarkia` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | Web orria ikusi bakarrik |
| `pisukide.oharra` | Ikusi, sortu, aldatu | Ikusi, sortu, aldatu | — |


