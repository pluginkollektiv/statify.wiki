Language: [[en|en Hooks]], [[de|de Hooks]]

Hooks allow to the user to extend the functional extent of a WordPress-Plugins. The following Hooks are deposited in _Statify_ and can be addressed or controlled via code:

## statify__skip_tracking

**Type:** *Filter (Boolean)*  
**Implementation:** _Statify 1.2.6_

Customized control of page counting, e.g. for page type, user rights, browser type. In this way, all or certain blog pages can be excluded from counting.

The hook takes one (optional) parameter containing the result of previous filters (if any).
The first custom filter always receives `null`.

There are three possible return values:
* `true` -  _Statify_ *does not* consider the currently called blog page
* `false` -  _Statify_ *does* consider the current request without evaluating any built-in filters
* `null` - can be interpreted as _"no decision"_, _Statify_ will continue evaluating the built-in filter chain


**Code example:**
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

**Type:** _Filter (Boolean)_  
**Implementation:** _Statify 1.3.1_ 

Display control of the Dashboard statistics for non-administrators. The access to the Dashboard-Widget with WordPress statistics can be granted per user or user group.

The return value `true` _allows_ access to the statistics. The editing of the plugin settings in the widget remains exclusively reserved for users with the user role [edit_dashboard](https://wordpress.org/support/article/roles-and-capabilities/#edit_dashboard).


**Code example:**
```php
add_filter( 'statify__user_can_see_stats', '__return_true' );
```

**Specific for Editors:**
```php
add_filter( 'statify__user_can_see_stats', current_user_can('edit_others_pages' ) );
```

More about Roles and there Capabilities can be found in the [Codex](https://wordpress.org/support/article/roles-and-capabilities/).


## statify__visit_saved

**Type:** _Action_  
**Implementation:** _Statify 1.6.0_ 

This action hook is fired after _Statify_ stored a visit in the database.
It is designed for further processing or extension of the result.

The hook takes up to two parameters:
* `array $data` - associative array with the three fields that have been inserted into the database:
  * `created` - string containing the visit date in _YYYY-MM-DD_ format
  * `referrer` - the referrer URL
  * `target` - the target page (relative URL)
* `int $id` - ID of the entry in the `wp_statify` table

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

# Jumping marks
 * [[Settings|en Settings]]
 * [[Notes|en Notes]]
 * [[Hooks|en Hooks]]
 * [[Installation|en Installation]]
 * [[FAQ|en FAQ]]
 * [[Donate|en Donate]]
 * [[Changelog|en Changelog]]