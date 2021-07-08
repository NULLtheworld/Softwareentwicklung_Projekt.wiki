## 1 Einleitung
### 1.1 Motivation und Mitarbeiter
Dies ist die alternative Prüfungsleistung von Georg Nicholas Bachmann (65671) und Adrian Papst (66142). 

### 1.2 Grundlegende Idee
Wir möchten eine Textanalyse für Wikipedia implementieren. Ziel ist es ein Tool zu realisieren, welches Wikipedia nach Schlüsselworten durchsuchen und die Ergebnisse auswerten kann.

### 1.3 der erste Plan
Dafür haben wir geplant mit C# ein Tool zu schreiben welches eine Eingabe (beliebiges Schlüsselwort für Wikipedia) als string ermöglicht und danach die große Enzyklopädie durchsucht. Die Ergebnisse sollen mit Hilfe einer neuen Browserseite ausgegeben werden. Hierbei werden in Tabellenform der Seitenname, der Hyperlink und der Satz in dem der Suchbegriff vorkommt ausgegeben. Eine zusätzliche Funktion könnte sein das man die Ergebnisse sortieren kann.

### 1.6 Bestehender Code
Um uns die Arbeit etwas zu erleichtern werden Wir ein Bespielcode von Professor Doktor Sebastian Zug verwenden welches [hier](https://github.com/NULLtheworld/Softwareentwicklung_Projekt/wiki/Bestehender-Code-von-Professor-Doktor-Sebastian-Zug) gefunden werden kann.

### 1.7 UML Diagramm
![](https://www.planttext.com/api/plantuml/img/XLJBJiCm4BpxAtniUVn0LLKKmG498TGM8N7Rj1lNQc9Nkuugg7hZp_WndDYkJ5eWXqIUdVNihDUvOGVacheIOba1itmcgmXgiHS78U92Nb_BURDS8ubxKbWOpIqqDL2zCuhuxQ265HGe0bjUPAmM0bCIAEpmj9E8EHsOaL91ERGNqZ-NBLIW8bsM8ycEj55oF9OAtPLaT9D9e2K5nf6S4i6x72TealDbJ0YlGn9EXKTHw9OQ2StWLM_q786MQqBUWh6j1BGIm_ZDf58nlcA_h7IjtI05Z-oy-c78y43Gc24tbUCsATa9Me5N0sqUwgqbXsOrYDrCVOaSlsyCd1AyuQFbU7pHSeyQgvIdJRjahnvQSvhJyzIluqUTTelc2NUtP7UCj83YF6r7sg7d_UKfE3fEMR2qy7bLtqzqyZ9x_2KoRPpz9NHFx2TTcyOeNe6_I2Dv1muNkiOUy-lJh93-vxqr3Ev3cz9I3KvRW-QCzY6_7lvUxaKww7PY5ckoZLgtOph8xi-nFzq0-QdBOjsMDtw2_B_W6m00)

Dazugehöriger Source Code:

```UML
@startuml

class Program
{
}

Program -- Sucher
Ergebnis -- Analyse
Analyse -- Ausgabe
Sucher *-- Analyse
Suchanfrage *-- Ergebnis
Ausgabe *-- Suchanfrage

class Suchanfrage
{
    +Suchbegriff: string << get, set>>
    +Ergebnisse: Array <Ergebnis> << get, set >>
    
    
}

class Analyse
{
    +analysieren(WikiSearchrespanose: array): array <Ergebnis>
    +Erbegnislimit(Ergebnis: array << get, set>>)
    +getSearchResults(Ergbnisse: array)
    +markImportend(Ausgabe: string)
    +setAusgabe(Ausgabe: string)
}



class Ausgabe
{
    +Ausgabe: string << get , set >>
    
    +sortieren(Ausgabe: string <<set>>)
    +getAusgabe(Ausgabe:string)
    +openNewBrowserTab(Ausgabe:string)
    +writeNewAusgabe(Ausgabe: string)
}

class Ergebnis
{
    Titel: string << get >>
    URL: string << get >>
    Auto: string << get >>
    Erscheinungsdatum: DateTime << get >>
    Änderungsdatum: DateTime << get >>
    Zusatzinformationen: string << get >>
}

class Sucher
{

    +searchThroughWiki(Suchanfrage: string): arry <Suchanfrage>
}

@enduml

```