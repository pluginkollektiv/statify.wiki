Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow to the user to extend the functional extent of a WordPress-Plugins. The following Hooks are deposited in _Statify_ and can be addressed or controlled via code:

### statify__skip_tracking
Customized control of page counting, e.g. for page type, user rights, browser type. In this way, all or certain blog pages can be excluded from counting.

With the return value `true` _Statify_ *does not* consider the currently called blog page.

Code example:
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

_Implementation: Statify 1.2.6_

### statify__user_can_see_stats
Anzeigesteuerung der Dashboard-Statistiken für Nicht-Administratoren. Der Zugriff auf das Dashboard-Widget mit WordPress-Statistiken kann punktuell pro Nutzer oder Nutzergruppe gewährt werden.

Der Rückgabewert `true` _erlaubt_ den Zugang zur Statistik. Das Bearbeiten der Plugin-Einstellungen im Widget bleibt weiterhin ausschließlich Anwendern mit der Benutzerrolle [edit_dashboard](https://codex.wordpress.org/Roles_and_Capabilities#edit_dashboard) vorbehalten.

Code example:
```php
add_filter(
    'statify__user_can_see_stats',
    '__return_true'
);
```

_Implementation: Statify 1.3.1_

***

# Jumping marks
 * [[Settings|en Settings]]
 * [[Notes|en Notes]]
 * [[Hooks|en Hooks]]
 * [[Installation|en Installation]]
 * [[FAQ|en FAQ]]
 * [[Donate|en Donate]]
 * [[Changelog|en Changelog]]