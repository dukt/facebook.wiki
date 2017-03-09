Facebook comes with a bunch of config settings that give you control over various aspects of its behavior.

## apiVersion

Graph API version used to request the Facebook API.

    'apiVersion' => 'v2.8',

## cacheDuration

The amount of time cache should last.

See [http://www.php.net/manual/en/dateinterval.construct.php](http://www.php.net/manual/en/dateinterval.construct.php)

    'cacheDuration' => 'PT1H',

## enableCache

Whether request to APIs should be cached or not.

    'enableCache' => true,

## oauthClientId

OAuth client ID.

    'oauthClientId' => '12345',

## oauthClientSecret

OAuth client secret.

    'oauthClientSecret' => 'abcdefghijkl,

## oauthAuthorizationOptions

OAuth authorization options.

    'oauthAuthorizationOptions' => [],

## oauthScope

OAuth scope.

    'oauthScope' => ['public_profile', 'manage_pages', 'read_insights'],