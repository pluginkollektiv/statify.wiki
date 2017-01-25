Language: [[en|en FAQ]], [[de|de Häufige Fragen]]

Hat das Online-Handbuch nicht alle Fragen beantwortet? Vielleicht helfen die nachfolgenden Antworten auf die häufig gestellten Fragen.

***

### Welche Bereiche sind von der Zählung ausgenommen?
Im Vergleich zu alternativen Statistik-Tools wie z.B. *Google Analytics* und *Piwik*, zählt *Statify* nicht unbedingt jeden Seitenaufruf mit. Folgende Bereiche bzw. Zustände werden seitens Plugin nicht berücksichtigt:

* Feeds
* Trackbacks
* Suche
* Vorschau
* Aufrufe durch eingeloggte Nutzer
* Fehlerseiten

Mithilfe des Plugin-Hooks [`statify_skip_tracking`](Hooks) kann das Tracking der Seitenaufrufe manuell beeinflusst werden.

***

### Was ist der empfohlene Zeitraum für die Statistik?
Im Auslieferungszustand ist _Statify_ mit 2 Wochen als Zeitfenster versehen. In meinen persönlichen WordPress-Blogs lasse ich Statistiken für 30 Tage aufbewahren – in meinen Augen der Zeitraum mit perfektem "Preis-Leistungs-Verhältnis". Bedenke: Je mehr Tage in der Statistik abzubilden sind, desto enger wird es im Widget und in der Datenbank.

***

### Können weitere Besucherdaten erfasst werden?
Einige Plugin-Nutzer wünschen sich Erfassung weiterer Besucherdaten wie z.B. Gerätename und Auflösung. Da _Statify_ ausschließlich Seitenaufrufe und keine Besucher zählt, kommt die gewünschte Datenerfassung nicht in Frage.

***

# Sprungmarken
 * [[Einstellungen|de Einstellungen]]
 * [[Hinweise|de Hinweise]]
 * [[Hooks|de Hooks]]
 * [[Installation|de Installation]]
 * [[Häufige-Fragen|de Häufige Fragen]]
 * [[Unterstützung|de Unterstützung]]
 * [[Versionsverlauf|de Versionsverlauf]]