# Vorhersage-von-Kraftstoffpreisen-in-Berlin

Gruppenprojekt im Kurs Data Mining (HTW Berlin, WiSe 2026/27): Vorhersage des stündlichen Medianpreises für E10 und Diesel je Berliner Tankstelle, 24 Stunden im Voraus (Regression). Für eine Vorhersage zum Zeitpunkt t werden nur Informationen verwendet, die zum Zeitpunkt t − 24 h bekannt sind.

Teil 1 (Zwischenabgabe) im Notebook `Vorhersage-von-Kraftstoffpreisen-in-Berlin.ipynb`:

1. Deskriptive Analyse der Trainingsteile
2. Merkmale (inkl. leckagefreier Merkmalskonstruktion)
3. Gütemaße (MSE/RMSE, monetäres Maß)
4. Benchmark (nur Beschreibung, Umsetzung in Teil 2)

## Daten

Die Daten liegen nicht im Repository. Trainings- und Testdatei aus dem Kurs unter folgenden Pfaden ablegen:

```
data/berlin_gasstation_prices_2024-11-11_to_2026-11-08_train.csv
data/berlin_gasstation_prices_2024-11-11_to_2026-11-08_test.csv
```

Aufteilung nach Vorgabe der Lehrenden: Getestet wird in den Zeiträumen 12.01.–22.02.2026 und 28.09.–08.11.2026 (lokale Kalendertage), sowohl in der Trainings- als auch in der Testdatei. Trainiert und validiert wird nur mit den übrigen Zeiträumen der Trainingsdatei; von der Testdatei werden nur die Zeilen in den Testzeiträumen verwendet. Das Notebook trennt die Daten direkt nach dem Laden.

## Ausführen

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 Vorhersage-von-Kraftstoffpreisen-in-Berlin.ipynb
```

(Pfade für Windows; unter Linux/macOS `.venv/bin/python` verwenden.) Alternativ das Notebook in Jupyter oder PyCharm öffnen und alle Zellen von oben nach unten ausführen. Der Durchlauf dauert einige Minuten und benötigt einige GB Arbeitsspeicher.

Optional kann aus dem Notebook mit `nbconvert --to html` eine HTML-Ansicht mit den gespeicherten Ergebnissen erzeugt werden. Das ist nur ein Export zum Lesen/Teilen und führt das Notebook nicht aus.
