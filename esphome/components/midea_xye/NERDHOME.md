# midea_xye, Nerdhome-versie

Aangepaste kopie van [HomeOps/ESPHome-Midea-XYE](https://github.com/HomeOps/ESPHome-Midea-XYE), versie v0.2.19 (`892bd25b3a9937bfc4162754c5e172f75204d76f`), MIT-licentie (zie [LICENSE](LICENSE)).

## Waarom een kopie

Het origineel accepteert alleen het Arduino-framework. ESPHome ondersteunt dat niet op de ESP32-C6 van de Breeze. De code gebruikt geen Arduino-functies; alleen de afscherming stond in de weg.

## Wijzigingen

- `#ifdef USE_ARDUINO` is in alle bronbestanden `#if defined(USE_ARDUINO) || defined(USE_ESP_IDF)` geworden.
- `cv.only_with_arduino` is uit `climate.py` gehaald.

Verder is er niets veranderd. Bij een nieuwe versie: bestanden overnemen en deze twee stappen herhalen.
