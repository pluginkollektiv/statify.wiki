Language: [[en|en Settings]], [[de|de Einstellungen]]

Anders als sonst: _Statify_ kommt ohne einer gewöhnlichen Seite mit Optionen aus. Plugin-Einstellungen lassen sich direkt im _Statify_-Widget über den Link "Konfigurieren" justieren. In der Übersicht mit installierten Plugins verfügt _Statify_ über den Link "Einstellungen", der als Sprungmarke zu Plugin-Optionen dient.


### Zeitraum der Aufbewahrung

Statistikdaten bewahrt _Statify_ lediglich für eine begrenzte Anzahl an Tagen auf: 2 Wochen sind als Standard festgelegt, Zeitintervalle bis zu einem Jahr sind als Option verfügbar.

Per Default protokolliert das Statistik-Plugin also 2 Wochen zurück, Einträge älteres Datums werden zugunsten der Datenbankschonung gelöscht. Dazu kontrolliert ein täglicher Cronjob das Alter des Datenbestandes und handelt bei Bedarf.


### Anzahl der Einträge in der Bestenliste

Menge an Links, die in der Bestenliste (_Beste Quellen_, _Beste Inhalte_) dargestellt werden sollen.
_3_ als Standardwert.


### Einträge in der Bestenliste nur von heute

Die in _Statify 0.8_ hinzugekommene Auswahlmöglichkeit reduziert die Anzeige der Einträge in _Bestenlisten_ auf den aktuellen Tag. Wichtig: Die gespeicherten Datensätze der Vortage gehen nicht verloren.

Im aktiven Zustand verschafft die Funktion einen schnellen Überblick über Top-Platzierungen des heutigen Tages. Abgeschaltet (Standard) listet das Plugin Bestwerte des Gesamtzeitraumes auf.


### Seitenzählung via JavaScript

Ist im WordPress-Blog ein Caching-Plugin wie [Cachify](http://cachify.de) installiert, so kann _Statify_ die Seitenaufrufe (unter Umständen) nicht richtig protokollieren, da Blogseiten direkt aus dem Plugin-Cache und vorbei an _Statify_ ausgegeben werden.

_Statify 1.1_ wurde mit dem optional zuschaltbaren JavaScript-Tracking ausgestattet: Ein präparierter JavaScript-Snippet injiziert sich in jede Blogseite und zeichnet Seitenaufrufe in erwarteter Form auf.

Für die korrekte Arbeitsweise der Funktion muss das Template _footer.php_ den Funktionsaufruf [`wp_footer()`](https://codex.wordpress.org/Function_Reference/wp_footer) aufweisen (abhängig vom eingesetzten WordPress-Theme).

***

# Sprungmarken
 * [[Einstellungen|de Einstellungen]]
 * [[Hinweise|de Hinweise]]
 * [[Hooks|de Hooks]]
 * [[Installation|de Installation]]
 * [[Häufige-Fragen|de Häufige Fragen]]
 * [[Unterstützung|de Unterstützung]]
 * [[Versionsverlauf|de Versionsverlauf]]