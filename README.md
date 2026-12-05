# Unicorn Store – Profitanalyse der Gruppe

Öffne `presentation/tableau/Unicorn.twbx` in Tableau. Diese Arbeitsmappe enthält die Präsentation der Gruppe und den Datenextrakt. Das zugehörige Handout liegt in `presentation/handout/`.

Im Dezember 2018 machte der Unicorn Store trotz Weihnachtsgeschäft Verlust. In unserem Gruppenprojekt haben wir die Verkäufe mit SQL, Tabellenkalkulation und Tableau untersucht. Die Tableau-Story war zugleich unsere gemeinsame Präsentation.

## Wo entstand der Verlust?

| Ausschnitt im Dezember 2018 | Gewinn in Geldeinheiten |
|---|---:|
| Gesamter Store | −7.339 |
| Segment Corporate | −8.021 |
| Positionen mit mehr als 40 % Rabatt | −16.151 |

Allein das Corporate-Segment verlor mehr als der Store insgesamt. Die übrigen Segmente glichen zusammen einen Teil dieses Verlusts aus. Der Blick auf die Rabatte grenzt die Untersuchung weiter ein: Wenige hochpreisige, stark rabattierte Positionen fielen besonders ins Gewicht. Segment und Rabattgruppe überschneiden sich, deshalb lassen sich die beiden Beträge nicht addieren.

## Welche Entscheidung folgt daraus?

In der Story sind wir vom Monatsverlust über Umsatz und Rabatte zu Segmenten und einzelnen Verkäufen gegangen. Unsere Empfehlung war, bei hohen Rabatten den erwarteten Gewinn pro Position sichtbar zu machen und verlustbringende Angebote vor der Freigabe zu prüfen. Damit erhält der Vertrieb einen konkreten Anlass, bei einem einzelnen Angebot einzugreifen.

Die Beträge beziehen sich auf die in Tableau und der Tabellenkalkulation verwendete Fassung mit 9.994 Positionen. Der SQL-Export enthält 9.997 Zeilen. Die drei zusätzlichen Zeilen sind im vorhandenen Abgleich keinem konkreten Verkauf zugeordnet.

Im privaten GitHub-Repository liegen die Fallstudie, die Tableau-Vorschau, das Projektlogo und das Handout als PDF. Die vollständigen Arbeitsmappen, Daten, Notebooks, Prüfdokumente und früheren Arbeitsstände werden lokal aufbewahrt.

## Lokale Projektstruktur

| Ordner | Inhalt |
|---|---|
| `presentation/tableau/` | `Unicorn.twbx`, die gemeinsam präsentierte Tableau-Story mit eingebettetem Datenextrakt. |
| `presentation/handout/` und `presentation/assets/` | Handout der Gruppe als PDF und DOCX sowie das Projektlogo. |
| `data/processed/` | Für Tableau vorbereitete Datendatei `Unicorn_for_Tableau.csv`. |
| `data/extracts/` | `unicorn.hyper`, eine separate Kopie des in der finalen Arbeitsmappe gespeicherten Tableau-Datenextrakts. |
| `notebooks/` | Finales SQL-Notebook `Unicorn_Export.ipynb`. |
| `results/sql/` und `results/spreadsheets/` | SQL-Ergebnisse in `Project_Unicorn.xlsx` und die finale Tabellenkalkulation `Unicorn_Dataset_Version_2.xlsx`. |
| `results/figures/` | Unveränderte Vorschau der Gruppenpräsentation. |
| `docs/review/` | Vorhandener Bericht zur Upload-Prüfung. |
| `archive/` | Erster Notebook-Versuch, Spreadsheet-Version 1 und alternative Tableau-Story, getrennt nach Dateityp. |
