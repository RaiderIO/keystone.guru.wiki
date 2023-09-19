# Localization overview
All documentation for localization can be found at https://laravel.com/docs/8.x/localization.

One thing you should know of is the command `php artisan localization:sync en-US ru-RU`. This command will take the translation strings of the first language and add the missing ones to the second locale. This is useful when adding translation strings. You will add them to (most likely) `en-US` and use this command to copy them over to the remaining localizations.