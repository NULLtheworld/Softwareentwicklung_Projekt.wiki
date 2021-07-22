## 1 Einleitung
### 1.1 Motivation und Mitarbeiter
Dies ist die alternative Prüfungsleistung von Georg Nicholas Bachmann (65671) und Adrian Papst (66142). 

### 1.2 Grundlegende Idee
Wir möchten eine Textanalyse für Wikipedia implementieren. Ziel ist es ein Tool zu realisieren, welches Wikipedia nach Schlüsselworten durchsuchen und die Ergebnisse auswerten kann.

### 1.3 der erste Plan
Dafür haben wir geplant mit C# ein Tool zu schreiben welches eine Eingabe (beliebiges Schlüsselwort für Wikipedia) als string ermöglicht und danach die große Enzyklopädie durchsucht. Die Ergebnisse sollen mit Hilfe eines neuen Fensters ausgegeben werden. Hierbei werden in Tabellenform der Seitenname, die URL, der letzte Bearbeitungsdatum, die Wortanzahl, die Größe in Byte und der Satz in dem der Suchbegriff vorkommt ausgegeben. Eine zusätzliche Funktion könnte sein das man die Ergebnisse sortieren kann.

### 1.6 Bestehender Code
Um uns die Arbeit etwas zu erleichtern werden Wir ein Bespielcode von Professor Doktor Sebastian Zug verwenden welches [hier](https://github.com/NULLtheworld/Softwareentwicklung_Projekt/wiki/Bestehender-Code-von-Professor-Doktor-Sebastian-Zug) gefunden werden kann. Ebenfalls nutzt dieser Code die Wiki.Net-Bibliothek, die man [hier](https://github.com/Voltstro-Studios/Wiki.Net) finden kann.

### 1.7 UML Diagramm
![](https://github.com/NULLtheworld/Softwareentwicklung_Projekt/blob/main/Gruppenarbeit%20Softwarentwicklung.png?raw=true)

### 1.8 UML Source Code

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