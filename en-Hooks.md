Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow to the user to extend the functional extent of a WordPress-Plugins. The following Hooks are deposited in _Statify_ and can be addressed or controlled via code:

### statify__skip_tracking
Customized control of page counting, e.g. for page type, user rights, browser type. In this way, all or certain blog pages can be excluded from counting.

With the return value `true` _Statify_ *does not* consider the currently called blog page.

*Type: Boolean*  
*Implementation: Statify 1.2.6*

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

### statify__user_can_see_stats
Display control of the Dashboard statistics for non-administrators. The access to the Dashboard-Widget with WordPress statistics can be granted per user or user group.

The return value `true` _allows_ access to the statistics. The editing of the plugin settings in the widget remains exclusively reserved for users with the user role [edit_dashboard](https://codex.wordpress.org/Roles_and_Capabilities#edit_dashboard).

*Type: Boolean*  
*Implementation: Statify 1.3.1* 

Code example:
```php
add_filter(
    'statify__user_can_see_stats',
    '__return_true'
);
```

Specific for Editors:
```php
add_filter( 'statify__user_can_see_stats', current_user_can('edit_others_pages' ) );
```

More about Roles and there Capabilities can be found in the [Codex](https://codex.wordpress.org/Roles_and_Capabilities).

***

# Jumping marks
 * [[Settings|en Settings]]
 * [[Notes|en Notes]]
 * [[Hooks|en Hooks]]
 * [[Installation|en Installation]]
 * [[FAQ|en FAQ]]
 * [[Donate|en Donate]]
 * [[Changelog|en Changelog]]