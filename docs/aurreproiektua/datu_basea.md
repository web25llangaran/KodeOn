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
Bi datu base ezberdin erabiliko dira, hauek Odoo-ren JSON-2 API-ren bitartez erlazionatuko direlarik:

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
Beraz bi datu base ezberdinekin arituko gara lanean. Bakoitza bere ezaugarri taula eta atributuekin.

Baina, odoo_id, egoera eta pisukidea_da bezalako atributuekin eta garapen egoki bateaz, datuen konsistentzia eta segurtasuna bermatuko dira.


