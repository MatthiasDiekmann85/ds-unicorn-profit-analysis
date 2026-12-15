# Unicorn Store – Warum der Store im Weihnachtsgeschäft Verlust machte

[Interaktive Profitanalyse auf Tableau Public öffnen](https://public.tableau.com/views/Unicorn_17537098370850/Unicorn) · [Handout zur Analyse (PDF)](presentation/handout/Unicorn_Handout.pdf)

Im Dezember 2018 machte der Unicorn Store trotz Weihnachtsgeschäft Verlust. Wir haben die Verkaufspositionen mit SQL, einer Tabellenkalkulation und Tableau untersucht. Unsere Frage war, welche Kundensegmente und Rabatte den Monatsverlust erklären und wo der Vertrieb ansetzen kann.

## Wo entstand der Verlust?

| Ausschnitt im Dezember 2018 | Gewinn in Geldeinheiten |
|---|---:|
| Gesamter Store | −7.339 |
| Firmenkunden (Segment Corporate) | −8.021 |
| Verkaufspositionen mit mehr als 40 % Rabatt | −16.151 |

Allein bei den Firmenkunden war der Verlust größer als im gesamten Store. Die übrigen Segmente glichen einen Teil davon aus. Besonders ins Gewicht fielen wenige hochpreisige, stark rabattierte Positionen. Ein Verkauf an einen Firmenkunden kann zugleich stark rabattiert sein. Die Verlustbeträge der beiden Gruppen lassen sich deshalb nicht addieren.

## Empfehlung für den Vertrieb

Bei hohen Rabatten sollte der Vertrieb bereits im Angebot sehen, welcher Gewinn pro Position zu erwarten ist. So kann er eine verlustbringende Position prüfen, bevor er den Rabatt freigibt. In der Tableau-Story lässt sich unser Weg vom Monatsergebnis bis zu einzelnen Verkäufen nachvollziehen.

[![Vorschau der Tableau-Story zur Profitanalyse](results/figures/tableau-story.png)](https://public.tableau.com/views/Unicorn_17537098370850/Unicorn)

## Datenquelle und eigene Auswertung

Wir haben eine bearbeitete Fassung des [Tableau-Beispieldatensatzes Sample – Superstore](https://help.tableau.com/current/pro/desktop/en-gb/find_good_datasets.htm) ausgewertet. Die Beträge oben beruhen auf den 9.994 Verkaufspositionen in Tableau und der Tabellenkalkulation. Der SQL-Export enthält 9.997 Zeilen. Die drei zusätzlichen Zeilen konnten wir keinem konkreten Verkauf zuordnen.

Die Story und das Handout lassen sich im Browser ansehen. Wer die verwendete Datei `Unicorn_for_Tableau.csv` hat, kann sie lokal unter `data/processed/` ablegen und in Tableau über **Verbinden → Textdatei** öffnen. Für eine eigene Analyse eignet sich auch das verlinkte Superstore-Beispiel. Die Ergebnisse können wegen der bearbeiteten Datenfassung abweichen.

## Analyse

- Das [Export-Notebook](notebooks/Unicorn_Export.ipynb) enthält die SQL-Auswertungen mit ihren gespeicherten Ergebnissen und den Export nach Google Sheets.
- Der [erste Analyseversuch](archive/notebooks/Erster_Versuch.ipynb) dokumentiert die ursprünglichen SQL-Abfragen und ihre Ergebnisse.

## Datenbankzugang

Zum Lesen der gespeicherten Ergebnisse ist kein Datenbankzugang erforderlich. Für eigene Abfragen die Datei `.env.example` im Projektordner nach `.env` kopieren und die fünf `UNICORN_DB_*`-Werte für PostgreSQL eintragen. Das Export-Notebook liest außerdem `UNICORN_OWNER_EMAIL` als Empfängeradresse für die Freigabe in Google Sheets. Die ausgefüllte `.env` bleibt lokal.

## Python-Umgebung für die Kursnotebooks

Mit `uv sync --locked` lässt sich die Umgebung für Python 3.11.16 einrichten. Für Jupyter registriert `uv run --locked python -m ipykernel install --user --name ds_unicorn_projekt --display-name "DS_Unicorn_Projekt (Python 3.11.16)"` den Projektkernel.

| Komponente | Lokale Version | Bezug zur Kursumgebung |
| --- | --- | --- |
| Python | 3.11.16 | 3.11 belegt, Patchstand als Näherung |
| pandas / NumPy | 2.2.2 / 2.0.2 | Belegt durch die Installationsausgabe im Export-Notebook |
| gspread / gspread-dataframe | 6.2.1 / 4.0.0 | Belegt |
| google-auth / requests | 2.38.0 / 2.32.3 | Belegt |
| SQLAlchemy / psycopg2-binary | 2.0.39 / 2.9.10 | Näherung für SQL-Zugriff und PostgreSQL-Treiber |
| ipykernel / nbclient | 6.29.5 / 0.10.2 | Näherung für den lokalen Kernel und die Ausführung von Prüfkopien |

Weitere belegte Paketstände aus dem Notebook sind in `pyproject.toml` festgelegt. Für den Export verwendet das Kursnotebook die Google-Colab-Laufzeit mit Drive und Google Sheets. Die SQL-Abfragen benötigen Zugang zur Kursdatenbank. Für lokale Prüfungen eine separate Notebook-Kopie verwenden.
