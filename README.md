# Vorhersage-von-Kraftstoffpreisen-in-Berlin

Gruppenprojekt im Kurs Data Mining (HTW Berlin, WiSe 2026/27): Vorhersage des stündlichen Medianpreises für E10 und Diesel je Berliner Tankstelle, 24 Stunden im Voraus (Regression). Für eine Vorhersage zum Zeitpunkt t werden nur Informationen verwendet, die zum Zeitpunkt t − 24 h bekannt sind.

Teil 1 (Zwischenabgabe) im Notebook `Vorhersage-von-Kraftstoffpreisen-in-Berlin.ipynb`:

1. Deskriptive Analyse der Trainingsteile
2. Merkmale (inkl. leckagefreier Merkmalskonstruktion)
3. Gütemaße (MSE/RMSE, monetäres Maß)
4. Benchmark (Beschreibung)

Teil 2 (in Arbeit) im selben Notebook:

5. Änderungen gegenüber der Zwischenabgabe
6. Externe Merkmale (Rohöl, Großhandelspreise, Marge, Feiertage, Ferien; Werte stehen direkt im Notebook)
7. Kreuzvalidierung mit 8 Tagen Lücke und Gütemaße
8. Benchmark und Obergrenze der Ersparnis
9. Random Forest (Merkmale, Hyperparameter, Ergebnis, Merkmalswichtigkeit, endgültiges Modell)

## Daten

Die Daten liegen nicht im Repository. Trainingsdatei und revidierte Testdatei (Stand 17.12.2026) aus dem Kurs unter folgenden Pfaden ablegen:

```
data/berlin_gasstation_prices_2024-11-11_to_2026-11-08_train.csv
data/berlin_gasstation_prices_2024-11-11_to_2026-11-08_test_revised.csv
```

Aufteilung nach Vorgabe der Lehrenden: Getestet wird in den Zeiträumen 12.01.–22.02.2026 und 28.09.–08.11.2026 (lokale Kalendertage), sowohl in der Trainings- als auch in der Testdatei. Trainiert und validiert wird nur mit den übrigen Zeiträumen der Trainingsdatei; von der Testdatei werden nur die Zeilen in den Testzeiträumen verwendet. Die ersten 8 Tage jedes Testzeitraums werden nicht bewertet. Das Notebook trennt die Daten direkt nach dem Laden. Die 18 Tankstellen der Trainingsdatei, die auf der Ignorierliste stehen, werden am Ende von Abschnitt 1.3 entfernt.

## Ausführen

```
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 Vorhersage-von-Kraftstoffpreisen-in-Berlin.ipynb
```

(Pfade für Windows; unter Linux/macOS `.venv/bin/python` verwenden.) Alternativ das Notebook in Jupyter oder PyCharm öffnen und alle Zellen von oben nach unten ausführen. Der Durchlauf dauert einige Minuten und benötigt einige GB Arbeitsspeicher. Die Kreuzvalidierungen des Random Forest (Abschnitt 9) rechnen dagegen mehrere Stunden. Ihre Ergebnisse liegen deshalb im Ordner `ergebnisse/`, und das Notebook rechnet nur, was dort fehlt. Wer alles neu rechnen will, löscht den Ordner und setzt beim Befehl oben `timeout=-1`.

Optional kann aus dem Notebook mit `nbconvert --to html` eine HTML-Ansicht mit den gespeicherten Ergebnissen erzeugt werden. Das ist nur ein Export zum Lesen/Teilen und führt das Notebook nicht aus.
