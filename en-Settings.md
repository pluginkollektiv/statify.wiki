Language: [[en|en Settings]], [[de|de Einstellungen]]

Characteristic: _Statify_ comes without an ordinary option page. Plugin settings can be adjusted directly in the _Statify_ widget using the "Configure" link. _Statify_ has the link "Settings" in the overview with installed plugins which serves as a jump to the plugin options.

### Period of data saving
Statistikdaten bewahrt _Statify_ lediglich für eine begrenzte Anzahl an Tagen auf: 2 Wochen sind als Standard festgelegt, Zeitintervalle bis zu einem Jahr sind als Option verfügbar.

Standardmäßig protokolliert das Statistik-Plugin also 2 Wochen. Einträge älteren Datums werden zugunsten der Datenbankschonung gelöscht. Dazu kontrolliert ein täglicher Cronjob das Alter des Datenbestandes und handelt bei Bedarf.

### Number of entries in top lists
Menge an Links, die in der Bestenliste (_Beste Quellen_, _Beste Inhalte_) dargestellt werden sollen.
_3_ als Standardwert.

### Entries in top lists only for today 
Die in _Statify 0.8_ hinzugekommene Auswahlmöglichkeit reduziert die Anzeige der Einträge in _Bestenlisten_ auf den aktuellen Tag. Wichtig: Die gespeicherten Datensätze der Vortage gehen nicht verloren.

Im aktiven Zustand verschafft die Funktion einen schnellen Überblick über Top-Platzierungen des heutigen Tages. Abgeschaltet (Standard) listet das Plugin Bestwerte des Gesamtzeitraumes auf.

### Page tracking via JavaScript
Ist im WordPress-Blog ein Caching-Plugin wie [Cachify](http://cachify.de) installiert, so kann _Statify_ die Seitenaufrufe (unter Umständen) nicht richtig protokollieren, da Blogseiten direkt aus dem Plugin-Cache und vorbei an _Statify_ ausgegeben werden.

_Statify 1.1_ wurde mit dem optional zuschaltbaren JavaScript-Tracking ausgestattet: Ein präparierter JavaScript-Snippet injiziert sich in jede Blogseite und zeichnet Seitenaufrufe in erwarteter Form auf.

Für die korrekte Arbeitsweise der Funktion muss das Template _footer.php_ den Funktionsaufruf [`wp_footer()`](https://codex.wordpress.org/Function_Reference/wp_footer) aufweisen (abhängig vom eingesetzten WordPress-Theme).

***

# Jumping marks
 * [[Settings|en Settings]]
 * [[Notes|en Notes]]
 * [[Hooks|en Hooks]]
 * [[Installation|en Installation]]
 * [[FAQ|en FAQ]]
 * [[Donate|en Donate]]
 * [[Changelog|en Changelog]]