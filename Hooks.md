Hooks (oder auch _Filter_ genannt) erlauben es dem Nutzer, den Funktionsumfang eines WordPress-Plugins zu erweitern. Nachfolgende Hooks sind in _Statify_ hinterlegt und lassen sich via Code ansprechen:


### statify_skip_tracking

Benutzerdefinierte Steuerung der Zählung von Seitenaufrufen abhängig z.B. vom Seitentyp und Nutzerrechten. Auf diese Weise lassen sich bestimmte Blogseiten von der Zählung ausschliessen.

Exemplarischer Code:
```php
add_filter(
    'statify_skip_tracking',
    function() {
        if ( 1 == 1 ) {
            return true;
        }
	
        return false;
    }
);
```

_Seit Statify 1.2.6_


### statify__user_can_see_stats

Anzeigesteuerung der Dashboard-Statistiken für Nicht-Administratoren. Der Zugriff auf Statistiken kann punktuell pro Nutzer oder Nutzergruppe gewährt werden.

Exemplarischer Code:
```php
add_filter(
    'statify__user_can_see_stats',
    '__return_true'
);
```

_Seit Statify 1.3.1_