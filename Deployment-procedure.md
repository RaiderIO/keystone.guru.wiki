# Deployment procedure
What exactly happens with a deployment can be found in the `.github/workflows` folder. But in short, this is the set of commands that are executed. Most of which speak for themselves:

```
php artisan readonly:enable &&
php artisan db:backup &&
php artisan up;
php artisan down --render="errors::503" --retry 60;
php artisan environment:updateprepare live && # Removes all hotfixes applied and pulls the git repository. Also installs new npm + composer packages
php artisan environment:update live && # Runs database migrations, seeders, creates a new Github release, optimizes the site, refreshes cache
php artisan report:release discord &&
php artisan report:release reddit;
php artisan readonly:disable &&
php artisan up
```