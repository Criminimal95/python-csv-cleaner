# CSV Data Cleaner & HTML Report Tool

Ein kleines Python-Referenzprojekt für Datenbereinigung und Automatisierung.

## Funktionen

- CSV-Dateien einlesen
- Spaltennamen in `snake_case` normalisieren
- komplett leere Zeilen entfernen
- doppelte Zeilen entfernen
- Leerzeichen in Textfeldern bereinigen
- fehlende Werte pro Spalte auswerten
- bereinigte CSV-Datei exportieren
- HTML-Report erzeugen

## Installation unter Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Beispiel ausführen

```bash
python3 main.py \
  --input sample_data/messy_customers.csv \
  --output output/clean_customers.csv \
  --report output/report.html
```

## Deutsche CSV-Dateien mit Semikolon

```bash
python3 main.py \
  --input daten.csv \
  --output output/clean.csv \
  --report output/report.html \
  --separator ';'
```

## Encoding-Probleme

Falls eine Datei nicht mit UTF-8 lesbar ist:

```bash
python3 main.py \
  --input daten.csv \
  --output output/clean.csv \
  --report output/report.html \
  --encoding latin1
```

## Projektstruktur

```text
csv_excel_cleaner/
├── main.py
├── requirements.txt
├── README.md
├── sample_data/
│   └── messy_customers.csv
└── output/
```

## Portfolio-Nutzen

Dieses Projekt zeigt:

- Python-Grundlagen
- Pandas-Datenverarbeitung
- CLI-Argumente
- Fehlerbehandlung
- Datenqualitätsanalyse
- automatische Report-Erstellung
