# Mapulace · Kartendateien 2

Kartenarchive der Website Mapulace. Die Dateien liegen im Release `karten`; der Ablauf `seite.yml` prüft sie gegen `pruefsummen.txt` und veröffentlicht sie in Stücken zu 8 MiB auf GitHub Pages (`<Archiv>-<Anfang der Prüfsumme>/000.bin` und so weiter).

## Quellen und Lizenzen

- `fluesse.pmtiles` enthält Daten von [OpenStreetMap](https://www.openstreetmap.org/copyright), © OpenStreetMap-Mitwirkende. Diese abgeleitete Datenbank steht unter der [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Geändert: Auswahl und Rang der Flüsse nach Natural Earth (gemeinfrei), der Verlauf überwiegend aus OpenStreetMap.
- `hoehen.pmtiles`, `tiefen.pmtiles`, `berge.pmtiles`, `boden-hell.pmtiles` und `boden-dunkel.pmtiles`: Die Küstenlinie stammt aus OpenStreetMap; dieser Anteil steht ebenfalls unter der [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Höhen und Tiefen aus GEBCO_2026 (gemeinfrei), vereinfacht. Bodenarten: © ESA WorldCover project 2020 / Contains modified Copernicus Sentinel data (2020) processed by ESA WorldCover consortium ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), vereinfacht.
- `menschen.pmtiles`: GHS-POP R2023A, European Commission, JRC ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), je Land auf die Zahlen der UN gebracht (World Population Prospects 2024, [CC BY 3.0 IGO](https://creativecommons.org/licenses/by/3.0/igo/)); dazu Orte von GeoNames ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)) und Länderflächen von Natural Earth. Keine Daten von OpenStreetMap.
- `satellit.pmtiles`: NASA Earth Observatory, bearbeitet. Die NASA unterstützt oder empfiehlt diese Website nicht. Keine Daten von OpenStreetMap.
- Herunterladen: vollständige Dateien im [Release `karten`](https://github.com/Cehha79/mapulace-karten-2/releases/tag/karten).
