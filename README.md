## Daten

Die Rohdaten sind nicht im Repo (zu gross). Sie liegen auf dem S-Laufwerk der FHNW und werden lokal nach `data/rohdaten/` kopiert. `data/rohdaten/` und `data/processed/` sind im `.gitignore`.

| Datei                                               | Inhalt                                     | Quelle           |
| --------------------------------------------------- | ------------------------------------------ | ---------------- |
| `ag-b-00.03-37-area-all-gpkg.gpkg`                  | Arealstatistik vor Revision 4              | BFS              |
| `arealstatistik-zeitreihe_2056.gpkg`                | Arealstatistik nach Revision 4             | BFS              |
| `swissBOUNDARIES3D_1_5_LV95_LN02.gpkg`              | Kantonsgrenzen (Layer `tlm_kantonsgebiet`) | swisstopo        |
| `dhm25_grid_raster.asc`                             | Höhenmodell DHM25, 25 m, LV03              | swisstopo        |
| `landesforstinventar-produktionsregionen_2056.gpkg` | LFI-Produktionsregionen (L1–L5)            | WSL / geodienste |
| `bauzonen.gpkg`                                     | Bauzonen Schweiz (harmonisiert)            | ARE              |

## Nachschlagetabellen (`data/lookup/`)

- `kohlenstoff_6-4.csv`: Kohlenstoffvorrat pro CC (je nach Höhenzone bzw. NFI-Region), aus NID 2026
- `nolu_nolc_cc_6-5.csv`: Zuordnung Nutzung (NOLU04) × Bedeckung (NOLC04) → 17 Kombinationskategorien (CC), aus NID 2026, Tab. 6-5

## Skripte (`analysis/`), in dieser Reihenfolge ausführen

| Skript                   | Was es macht                                                           | Ergebnis                   |
| ------------------------ | ---------------------------------------------------------------------- | -------------------------- |
| `00_datenexploration`    | Datenerkundung                                                         | Erkundungsvisualisierungen |
| `00b_lookup_cc`          | Erkundung Tab. 6-5                                                     | –                          |
| `01a_lage`               | Untersuchungsgebiet (6 Kantone), Höhe, Höhenzone, NFI-Region pro Punkt | `punkte_lage.csv`          |
| `01b_cc`                 | CC pro Punkt und Jahr, vor und nach Revision, plus Lage; Übergänge pro Periode | `punkte_cc_lage.csv`, `uebergaenge.csv` |
| `02_matrizen`            | ...                                                                    |                            |
| `03_raum`                | ...                                                                    |                            |
| `04_kohlenstoff`         | ...                                                                    |                            |
| `04b_kohlenstoff_lookup` | Erkundung Tab. 6-4                                                     | –                          |
| `05_plausibilisierung`   | ...                                                                    |                            |

## Software und Pakete

| Software / Paket | Version | Wofür |
| --- | --- | --- |
| R | 4.5.2 | Analyse |
| RStudio | 2026.10.0 | Entwicklungsumgebung |
| Quarto | 1.10.19 | Notebooks und Bericht rendern |
| sf | 1.1.3 | Vektordaten, räumliche Joins |
| terra | 1.9.50 | Höhenmodell, Hangneigung |
| dplyr | 1.2.1 | Datenaufbereitung |
| tidyr | 1.3.2 | Datenaufbereitung |
| ggplot2 | 4.0.3 | Grafiken |
| patchwork | 1.3.2 | Grafiken kombinieren |
| scales | 1.4.0 | Achsen und Farbskalen |
| RColorBrewer | 1.1.3 | Farbpaletten |
| circlize | 0.4.18 | Sehnendiagramm (02_matrizen) |
| leaflet | 2.2.3 | Interaktive Karte (00_datenexploration) |
| knitr | 1.52 | Tabellen |
| here | 1.0.2 | Dateipfade |
| Zotero | 10.0.8 | Literaturverwaltung (Bericht) |

## Abkürzungen und Spaltennamen

- `RELI`: Punkt-ID der Arealstatistik
- `FJxx`: Flugjahr der Erhebung xx
- `ccxx_o` / `ccxx_r`: CC vor (original) bzw. nach (revidiert) Revision 4
- Höhenzonen: Z1 ≤ 600 m, Z2 ≤ 1200 m, Z3 > 1200 m
- NFI-Regionen: L1 Jura, L2 Mittelland, L3 Voralpen, L4 Alpen, L5 Alpensüdseite

## GitHub Page

`quarto render` rendert alle Notebooks nach `html_githubpage/` (nicht im Repo). Von dort kopiert das Repo [bericht](https://github.com/5230-VP-GIS/bericht) sie auf die Projekt-Website, siehe README dort.
