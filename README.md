# Nerdhome Breeze

Lokale wifi-adapters voor airco's, met ESPHome in Home Assistant. Geen cloud, geen app: het printje gaat op de service- of wifi-aansluiting van de binnenunit en praat rechtstreeks met de airco.

| Variant | Aansluiting | Print | Firmware |
|---|---|---|---|
| **Breeze voor Toshiba** | CN22 (wifi-poort, 5 V, 9600 8E1) | [`toshiba/`](toshiba/README.md), 24 × 34 mm | [`esphome/breeze-toshiba.yaml`](esphome/breeze-toshiba.yaml) |
| **Breeze voor Daikin** | S21 (12–15 V, 2400 8E2) | [`daikin/`](daikin/README.md), 28 × 42 mm | [`esphome/breeze-daikin.yaml`](esphome/breeze-daikin.yaml) |
| **Breeze Multi** | RS485-bus én 5 V serieel, één merk tegelijk | printbestanden staan niet in deze repository | per merk, zie hieronder |

Alle printjes gebruiken een ESP32-C6-MINI-1U (wifi 6, U.FL-antenne) en USB-C voor de eerste keer flashen. De Toshiba- en Daikin-print zijn klein en passen op één merk. De Multi past op alle merken, met per merk een eigen kabel:

| Merk | Poort op de Multi | Firmware |
|---|---|---|
| Toshiba (CN22) | J3 | [`breeze-toshiba.yaml`](esphome/breeze-toshiba.yaml) |
| Daikin (S21) | J3 | [`breeze-daikin.yaml`](esphome/breeze-daikin.yaml) |
| Mitsubishi Electric (CN105) | J3 | [`breeze-mitsubishi.yaml`](esphome/breeze-mitsubishi.yaml) |
| Haier, hOn-app | J3 | [`breeze-haier.yaml`](esphome/breeze-haier.yaml) |
| Haier, SmartAir2-app | J3 | [`breeze-haier-smartair2.yaml`](esphome/breeze-haier-smartair2.yaml) |
| Midea, Comfee, Carrier met donglepoort | J3 | [`breeze-midea.yaml`](esphome/breeze-midea.yaml) |
| Midea, Carrier met X/Y/E-klemmen | J1 | [`breeze-midea-xye.yaml`](esphome/breeze-midea-xye.yaml) |
| Samsung (F1/F2) | J1 | [`breeze-samsung.yaml`](esphome/breeze-samsung.yaml) |

Je hebt één printje per binnenunit nodig. Alleen bij Samsung is één per buitendeel genoeg.

**Status:** alle printjes zijn revisie 1.0 en nog niet in hardware getest.

## Firmware

De ESPHome-config staat in [`esphome/`](esphome/) en wordt op twee manieren gebruikt.

**1. Eigen config per binnenunit (voor ESPHome-gebruikers)**
`breeze-<merk>.yaml` bevat alles wat voor elke unit van dat merk gelijk is. Elke unit krijgt in de ESPHome Builder een kleine eigen yaml (voorbeelden: [`toshiba-woonkamer.yaml`](esphome/toshiba-woonkamer.yaml), [`daikin-voorbeeld.yaml`](esphome/daikin-voorbeeld.yaml), [`samsung-voorbeeld.yaml`](esphome/samsung-voorbeeld.yaml), [`multi-voorbeeld.yaml`](esphome/multi-voorbeeld.yaml) voor de andere merken) met alleen naam, API-sleutel en wifi. De rest komt via `packages:` van GitHub (`refresh: 1d`).

1. Zet de waarden uit [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example) in de `secrets.yaml` van de ESPHome Builder, met per unit een eigen API-sleutel (`openssl rand -base64 32`).
2. Maak per unit een kopie van het voorbeeld en pas `name`, `friendly_name` en de naam van de API-sleutel aan.
3. Eerste keer via USB-C flashen (deksel eraf, print los van de airco; niet herkend? houd BOOT ingedrukt bij het insteken). Daarna gaan updates via wifi.

**2. Kant-en-klare firmware (voor klanten, zonder compileren)**
GitHub Actions bouwt `breeze-<merk>.factory.yaml` bij elke wijziging in `esphome/` en elke 1e van de maand met de nieuwste ESPHome, en publiceert op GitHub Pages:

- Webinstaller: https://jasperbom.github.io/nerdhome-breeze/ (Chrome/Edge, via USB, wifi meteen instellen via Improv)
- Update-kanalen: `…/firmware/<variant>/manifest.json`, met als variant `toshiba`, `daikin`, `samsung`, `mitsubishi`, `midea`, `midea-xye`, `haier` of `haier-smartair2`

Units met deze firmware krijgen in Home Assistant een update-entiteit *Firmware*; elke nieuwe build verschijnt daar als update. Met *Take control* in de ESPHome Builder stap je over op route 1.

### Wat Breeze voor Toshiba in Home Assistant zet

- Het airco-entity (standen, temperatuur, ventilator, zwenken verticaal én horizontaal) en het vermogensniveau.
- **Actie**: of de unit echt koelt, verwarmt, ontvochtigt, ventileert of stilstaat (*inactief*), op basis van de compressor in het buitendeel.
- **Presets**: Eco, Boost (Hi POWER), Silent 1 en 2, Slapen, Comfort, Fireplace 1 en 2. Vorstbeveiliging (8 °C) en de vloerstand staan bewust uit.
- **Lamellen verticaal**: vaste stand (boven t/m onder) of zwenken.
- **Plasmafilter** aan/uit. Heeft de binnenunit geen plasmafilter, dan meldt hij nooit een stand en blijft de schakelaar op *Onbekend*.
- **Zelfreiniging**: aan zolang de unit zich na koelen of drogen droogblaast (ca. 30 minuten, ventilator laag, airco staat op uit).
- **Wifi-lampje** op de binnenunit aan/uit; de stand wordt onthouden.
- **Ruimtetemperatuur**: de unit meldt hele graden, elke minuut opgevraagd en afgevlakt met een glijdend gemiddelde over 10 minuten.
- **Buitentemperatuur** van de buitenunit (alleen als het buitendeel aan staat).
- **Energie vandaag** (kWh) uit de eigen meter van de unit en een geschat **Vermogen** (W), op modellen met energiemeting. De unit krijgt daarvoor de klok van Home Assistant.
- **Draaiuren** (totaal) en **Draaiuren sinds onderhoud**, met een instelbaar **Onderhoudsinterval** (standaard 250 uur), een melding **Onderhoud nodig** en een knop **Onderhoud uitgevoerd** die de teller op nul zet. Een uur telt mee zodra de unit aan staat, in elke stand.
- **Diagnose, standaard verborgen**: compressorbelasting en -stroom, pers- en zuiggastemperatuur, warmtewisselaar buiten en binnen (TC, TCJ) en ventilatortoerental. Deze komen uit statusberichten die niet elk model stuurt; zet ze in Home Assistant aan als je unit ze levert.
- **Typenummer, serienummer en softwareversie** van binnen- en buitendeel, zoals de unit ze zelf doorgeeft (handig bij support en garantie).
- **Van de Breeze zelf**: chiptemperatuur, IP-adres, wifi-netwerk, wifi-signaal, ESPHome-versie en uptime.

Wat een unit niet ondersteunt (bijvoorbeeld horizontale lamellen of een preset), negeert hij. Losse ESPHome-entiteiten kunnen in Home Assistant niet op *Niet beschikbaar* staan; dat kan alleen het hele apparaat.

### Wat Breeze voor Samsung in Home Assistant zet

Elk binnendeel en het buitendeel worden een eigen apparaat onder de Breeze.

- **Binnendeel**: het airco-entity (standen, temperatuur, ventilator, zwenken, presets Sleep, Eco, Boost, Stil en WindFree), ruimtetemperatuur, luchtvochtigheid, zelfreiniging, displayverlichting en de filtermelding met resetknop.
- **Buitendeel**: buitentemperatuur, vermogen, energie, stroom, compressorfrequentie en foutcode van het hele systeem.
- **Oudere modellen (Non-NASA)**: presets zijn alleen uit te lezen, en zelfreiniging en displayverlichting ontbreken.

De kant-en-klare firmware en *Take control* gaan uit van één binnendeel met de standaardadressen ([`breeze-samsung-standaard.yaml`](esphome/breeze-samsung-standaard.yaml)). Voor multisplit, andere adressen of een ouder model vervang je die import door de lijst uit [`samsung-voorbeeld.yaml`](esphome/samsung-voorbeeld.yaml); de adressen staan in de log onder *Discovered devices*.

Wat een model niet ondersteunt, blijft op *Onbekend* staan.

## Licenties

De firmware gebruikt de ESPHome-componenten [esphome_toshiba_suzumi](https://github.com/pedobry/esphome_toshiba_suzumi) en [esphome-daikin-s21](https://github.com/asund/esphome-daikin-s21), beide GPL-3, en [esphome_samsung_hvac_bus](https://github.com/omerfaruk-aran/esphome_samsung_hvac_bus) (MIT), plus [ESPHome-Midea-XYE](https://github.com/HomeOps/ESPHome-Midea-XYE) (MIT) als aangepaste kopie in [`esphome/components/midea_xye/`](esphome/components/midea_xye/NERDHOME.md). Mitsubishi, Midea (donglepoort) en Haier gebruiken de eigen componenten van ESPHome. Wie gecompileerde firmware verspreidt, moet de broncode beschikbaar stellen; dat gebeurt hier: de config staat in deze repository en de componenten worden bij het bouwen van GitHub gehaald. De Toshiba-component staat als aangepaste kopie (met plasmafilter) in [`esphome/components/toshiba_suzumi/`](esphome/components/toshiba_suzumi/NERDHOME.md), met de oorspronkelijke GPL-3-licentie en een overzicht van de wijzigingen. Merknamen worden alleen beschrijvend gebruikt ("voor Toshiba", "voor Daikin" enzovoort); dit product is niet van of goedgekeurd door de genoemde fabrikanten.
