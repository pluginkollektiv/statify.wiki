Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in _Statify_ hinterlegt und lassen sich via Code ansprechen bzw. steuern:

### statify__skip_tracking
Benutzerdefinierte Steuerung der Zählung von Seitenaufrufen abhängig z.B. vom Seitentyp, Nutzerrechten, Browsertyp. Auf diese Weise lassen sich alle oder bestimmte Blogseiten von der Zählung ausschließen.

Beim Rückgabewert `true` berücksichtigt _Statify_ die aktuell aufgerufene Blogseite _nicht_.

*Typ: Boolean*  
*Implementierung: Statify 1.2.6*

Exemplarischer Code:
```php
add_filter(
    'statify__skip_tracking',
    function() {
        if ( 1 === 1 ) {
            return true;
        }
	
        return false;
    }
);
```

### statify__user_can_see_stats
Anzeigesteuerung der Dashboard-Statistiken für Nicht-Administratoren. Der Zugriff auf das Dashboard-Widget mit WordPress-Statistiken kann punktuell pro Nutzer oder Nutzergruppe gewährt werden.

Der Rückgabewert `true` _erlaubt_ den Zugang zur Statistik. Das Bearbeiten der Plugin-Einstellungen im Widget bleibt weiterhin ausschließlich Anwendern mit der Benutzerrolle [edit_dashboard](https://codex.wordpress.org/Roles_and_Capabilities#edit_dashboard) vorbehalten.

*Typ: Boolean*  
*Implementierung: Statify 1.3.1*

Exemplarischer Code:
```php
add_filter( 'statify__user_can_see_stats', '__return_true' );
```

Spezifisch für Redakteure:
```php
add_filter( 'statify__user_can_see_stats', current_user_can('edit_others_pages' ) );
```

Mehr Rollen und deren Rechte findest du im [Codex](https://codex.wordpress.org/Roles_and_Capabilities).

***

# Sprungmarken
 * [[Einstellungen|de Einstellungen]]
 * [[Hinweise|de Hinweise]]
 * [[Hooks|de Hooks]]
 * [[Installation|de Installation]]
 * [[Häufige-Fragen|de Häufige Fragen]]
 * [[Unterstützung|de Unterstützung]]
 * [[Versionsverlauf|de Versionsverlauf]]