# Unicorn Store – Profitanalyse der Gruppe

[Gemeinsame Präsentation auf Tableau Public öffnen](https://public.tableau.com/views/Unicorn_17537098370850/Unicorn) · [Handout der Gruppe (PDF)](presentation/handout/Unicorn_Handout.pdf)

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

## Datenquelle

Die Gruppe verwendete die im Kurs *Basic and Intermediate SQL* bereitgestellten Unicorn-Store-Verkaufsdaten. Sie sind eine für den Kurs bearbeitete Fassung des [Tableau-Beispieldatensatzes Sample – Superstore](https://help.tableau.com/current/pro/desktop/en-gb/find_good_datasets.htm).

Die Beträge beziehen sich auf die in Tableau und der Tabellenkalkulation verwendete Fassung mit 9.994 Positionen. Der SQL-Export enthält 9.997 Zeilen. Die drei zusätzlichen Zeilen sind im vorhandenen Abgleich keinem konkreten Verkauf zugeordnet.

## Analyse nachvollziehen

Öffne die [Unicorn-Story](https://public.tableau.com/views/Unicorn_17537098370850/Unicorn) und folge der Präsentation vom Gesamtverlust im Dezember 2018 über das Kundensegment bis zu den Positionen mit mehr als 40 % Rabatt. Das [Handout der Gruppe](presentation/handout/Unicorn_Handout.pdf) fasst die Befunde zusammen. Beides lässt sich im Browser ansehen.

Wer über die Projektdateien aus dem Kurs verfügt, kann die lokale Tableau-Datenbasis unter `data/processed/Unicorn_for_Tableau.csv` ablegen und in Tableau über **Verbinden → Textdatei** öffnen. Für die exakte Wiederholung wird die bearbeitete Kursfassung benötigt. Der verlinkte Superstore-Beispieldatensatz veranschaulicht die zugrunde liegende Datenstruktur.

[![Vorschau der Gruppenpräsentation zur Profitanalyse](results/figures/tableau-story.png)](https://public.tableau.com/views/Unicorn_17537098370850/Unicorn)
