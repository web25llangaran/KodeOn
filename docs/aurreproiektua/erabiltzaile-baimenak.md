# Erabiltzaile eta baimenak

<br>

## Aurkibidea

1. [Sarrera](#1-sarrera)
2. [Pisukideapp - erabiltzileak eta baimenak](#2-pisukideapp---erabiltzileak-eta-baimenak)
3. [Odoo - erabiltzaileak eta baimenak](#3-odoo---erabiltzaileak-eta-baimenak)
4. [Ondorioa](#4-ondorioa)

<br>

## 1. Sarrera
Dokumentu honetan, pisukideapp web app-a eta Odoo plataforman arituko diren erabiltzaileak, hauen rolak eta baimenak deskribatuko dira.
<br>
Bi erabiltzaile multzo desberdindu behar dira proiektu honetan:

- Pisukideapp web app-ko erabiltzaileak: Pisuaren eguneroko kudeaketaz arduratuko da, pisuko zereginak, gastuak, ...

- Odoo plataformako erabiltzaileak: App-aren kudeaketa nagusia.

<br>

Atzealde operatiboan Odoo integratuko da. Odoo-k jasoko du informazio guztia. Aplikazioa erabili nahi duten erabiltzaileak pisukideapp web app-an arituko dira, ez dute Odoo-ko plataformara sarbiderik izango, nahiz eta hemen jasota egongo diren kontaktu gisa.

<br>

## 2. Pisukideapp - erabiltzileak eta baimenak
Beraz, aurrez adierazi bezala, erabiltzaile hau egunerokotasunean bere pisuaren kudeaketaz arduratuko da pisukideapp web app-an.

Erabiltzaile honek bi rol ezberdin izango ditu:

- Arduraduna: Pisuaren ardura izango du web app-an.

- Kidea: Pisuko kide soil bat izango da web app-an.

<br>

Rola pisuan sartzean hartzen da, ez izena ematean: pisua sortzen duena **arduraduna** da, eta kodearekin batzen dena, **kidea**.

Baimenak, ondorengoa kontuan izanik: Beti norberaren pisuaren barruan (beste pisuetako daturik ez da inoiz ikusten).

| Zer | Arduraduna | Kidea |
|---|---|---|
| Pisua | Sortu, ikusi, aldatu | Ikusi |
| Kideak | Ikusi, pisutik atera | Ikusi |
| Zereginak | Dena, edozein kiderenak | Guztiak ikusi. Bereak sortu, aldatu eta eginda markatu. Ezin du ezabatu.<br>`user_id=null` denean, aldatu bere izenean jartzeko. |
| Gastuak | Dena, edozein kiderenak | Guztiak ikusi. Bereak sortu, aldatu eta kendu.<br>`user_id=null` denean, aldatu bere izenean jartzeko. |
| Zorrak | Ikusi. Berari zor zaizkionak itxi | Ikusi. Berari zor zaizkionak itxi |
| Iragarkiak | Sortu, aldatu, kendu | Ikusi |
| Oharrak (aukerakoa) | Dena | Guztiak ikusi. Bereak sortu, aldatu eta kendu |

**«Bereak» zer den:**

- **Zereginetan:** berari esleituta daudenak.
- **Gastuetan:** berak ordaindutakoak.
- **Oharretan:** berak idatzitakoak.


<br>

## 3. Odoo - erabiltzaileak eta baimenak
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


## 4. Ondorioa
Bi erabiltzaile multzo ezberdin definitu dira, Odoo-ko erabiltzaileak eta pisukideapp-ko ereabiltzaileak. Eta hauek, aldi berean rol ezberdinak izango dituzte.