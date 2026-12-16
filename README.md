GIS-basierte Analyse der Überflutungsempfindlichkeit urbaner Gebiete in Rostock, Deutschland, mithilfe von QGIS und räumlichen Analysen

Projektübersicht

In diesem Projekt werden Geoinformationssysteme (GIS) eingesetzt, um potenziell gegenüber Starkregen und urbanem Oberflächenabfluss empfindliche Bereiche in Rostock, Deutschland, zu identifizieren.

Die Analyse kombiniert digitale Geländedaten und Informationen zur städtischen Landnutzung, um Bereiche zu identifizieren, in denen tiefer gelegene Geländebereiche mit urbanisierten Flächen überlappen.

Das Projekt wurde mit QGIS durchgeführt und demonstriert die Anwendung von Geodatenverarbeitung und räumlichen Analysen im Bereich des urbanen Wassermanagements.

Projektziele

Analyse des Stadtgebiets anhand eines Digitalen Geländemodells (DGM).

Klassifizierung von Höhenlagen und Geländeeigenschaften.

Kategorisierung der Landnutzung in durchlässige, urbanisierte und sonstige Flächentypen.

Identifizierung von Überlagerungen zwischen tiefer gelegenen Geländebereichen und urbanisierten Flächen.

Erstellung thematischer Karten zur Unterstützung einer ersten Bewertung des urbanen Regenwassermanagements.

Datenquellen

Höhendaten: DGM5-Daten des Geodatenservices Mecklenburg-Vorpommern.

Landnutzung: OpenStreetMap-Daten von Geofabrik.

Stadtgrenze: WFS-Dienst mit der Gemeindegrenze der Hanse- und Universitätsstadt Rostock.

Methodik

Beschaffung und Aufbereitung von Höhen- und Vektordaten.

Extraktion relevanter räumlicher Daten innerhalb der Rostocker Stadtgrenze.

Klassifizierung der Höhenlagen in fünf Höhenklassen.

Ableitung von Geländeinformationen, einschließlich Hangneigung und Schummerung (Hillshade).

Kategorisierung der Landnutzungsflächen in durchlässige, urbanisierte und sonstige Flächen.

Identifizierung tiefer gelegener Bereiche und Umwandlung der ausgewählten Rasterflächen in Vektorpolygone.

Durchführung einer räumlichen Verschneidung (Intersection), um Überlagerungen zwischen urbanisierten Flächen und tiefer gelegenen Geländebereichen zu identifizieren.

Erstellung einer thematischen Karte mit dem QGIS-Drucklayout.

Eingesetzte Werkzeuge und Kompetenzen

QGIS

Rasterdatenverarbeitung und -klassifizierung

Analyse Digitaler Geländemodelle (DGM)

Vektorüberlagerung und räumliche Verschneidung

Geodatenmanagement

Thematische Kartografie

Urbanes Wasser- und Regenwassermanagement

Wesentliche Ergebnisse

Die erstellte thematische Karte stellt potenziell tiefer gelegene, urbanisierte Bereiche in Rostock dar. Diese Standorte können als Grundlage für weiterführende Untersuchungen im Bereich des urbanen Regenwassermanagements dienen.

Einschränkungen

Bei diesem Projekt handelt es sich um eine GIS-basierte Voruntersuchung. Es wurde keine validierte Überflutungsrisikoanalyse oder hydraulische Modellierung durchgeführt.

The analysis does not simulate rainfall, drainage-network capacity, surface-water flow or flood depths. OpenStreetMap land-use categories are used as approximate land-cover indicators and do not provide measured surface impermeability.

Further investigation using rainfall data, drainage infrastructure information and hydraulic modelling would be required for a comprehensive assessment.
