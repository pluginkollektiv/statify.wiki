Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in _Statify_ hinterlegt und lassen sich via Code ansprechen bzw. steuern:

## statify__skip_tracking

**Typ:** _Filter (Boolean)_  
**Implementierung:** _Statify 1.2.6_

Benutzerdefinierte Steuerung der Zählung von Seitenaufrufen abhängig z.B. vom Seitentyp, Nutzerrechten, Browsertyp. Auf diese Weise lassen sich alle oder bestimmte Blogseiten von der Zählung ausschließen.

Der Hook erhält einen (optionalen) Parameter, welcher das Ergebnis vorhergehender Filter (falls vorhanden) enthält.
Der erste benutzerdefinierte Filter erhält immer `null`.

Es gibt drei mögliche Rückgabewerte:
* `true` -  _Statify_ berücksichtigt die aktuell aufgerufene Blogseite _nicht_
* `false` - _Statify_ berücksichtigt die aktuelle Anfrage ohne eingebaute Filter auszuwerten
* `null` - kann als _"keine Entscheidung"_ interpretiert werden, _Statify_ wird mit der Auswertung eingebauter Filter fortfahren 

**Exemplarischer Code:**
```php
add_filter(
    'statify__skip_tracking',
    function( $previous_result ) {
        if ( 1 === 1 ) {
            return true;
        }
	
        return false;
    }
);
```

## statify__user_can_see_stats

**Typ:** _Filter (Boolean)_  
**Implementierung:** _Statify 1.3.1_

Anzeigesteuerung der Dashboard-Statistiken für Nicht-Administratoren. Der Zugriff auf das Dashboard-Widget mit WordPress-Statistiken kann punktuell pro Nutzer oder Nutzergruppe gewährt werden.

Der Rückgabewert `true` _erlaubt_ den Zugang zur Statistik. Das Bearbeiten der Plugin-Einstellungen im Widget bleibt weiterhin ausschließlich Anwendern mit der Benutzerrolle [edit_dashboard](https://wordpress.org/support/article/roles-and-capabilities/#edit_dashboard) vorbehalten.


**Exemplarischer Code:**
```php
add_filter( 'statify__user_can_see_stats', '__return_true' );
```

**Spezifisch für Redakteure:**
```php
add_filter( 'statify__user_can_see_stats', current_user_can('edit_others_pages' ) );
```

Mehr Rollen und deren Rechte findest du im [Codex](https://wordpress.org/support/article/roles-and-capabilities/).


## statify__visit_saved

**Typ:** _Action_  
**Implementierung:** _Statify 1.6.0_ 

Dieser Action Hook wird ausgelöst, nachdem _Statify_ einen Besuch in der Datenbank gespeichert hat.
Er ist für weiterführende Verarbeitung oder Erweiterung des Ergebnisses konzipiert.

Der Hook erhält bis zu zwei Parameter:
* `array $data` - assoziatives Array mit den drei Felden, die in die Datenbank eingefügt wurden:
  * `created` - Datum des Besuchs als String im _YYYY-MM-DD_ Format
  * `referrer` - die Referrer URL
  * `target` - die Zielseite (relative URL)
* `int $id` - ID des Eintrages in der Tabelle `wp_statify`

**Code example:**
```php
add_action(
    'statify__visit_saved',
    function( $data, $id ) {
        /*
         * Do custom stuff...
         *
         * $data = array(
         *   'created'  => '2020-05-20',
         *   'referrer' => 'https://pluginkollektiv.org/',
         *   'target`   => '/'
         * )
         *
         * $id = 42
         */
    },
    10,
    2
);
```
***

# Sprungmarken
 * [[Einstellungen|de Einstellungen]]
 * [[Hinweise|de Hinweise]]
 * [[Hooks|de Hooks]]
 * [[Installation|de Installation]]
 * [[Häufige-Fragen|de Häufige Fragen]]
 * [[Unterstützung|de Unterstützung]]
 * [[Versionsverlauf|de Versionsverlauf]]