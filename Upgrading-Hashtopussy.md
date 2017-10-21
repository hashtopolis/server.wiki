## Upgrading Hashtopussy

Back up `/inc/load.php` and `/inc/Encryption.class.php` and possibly the `/files` folder before attempting to update!
******(you have been warned)******

We do not support upgrading from "Legacy Hashtopussy". If you are running the Bitbucket version of this program, you **must** completely re-install.

******Grab an updated copy of Hashtopussy:******

We don't care how you do it - just make sure that it's the newest version.

Options include:

1. ```git clone https://github.com/s3inlc/hashtopussy.git```

2. ```git pull``` in an existing repository

3. Download as a zip.


******Once you have an updated git repo, you can replace your current working install with the new version.******

```cp -prv /home/<user>/hashtopussy/src/* /var/www/hashtopussy/```

Restore your load.php, Encryption.class.php, and files dir (if applicable).

```
cp ./load.php /var/www/hashtopussy/inc/
cp ./Encryption.class.php /var/www/hashtopussy/inc/
```


******Load upgrade script(s)******

```php -f /var/www/hashtopussy/install/updates/update_vX.X.X_vX.X.X.php```




******If you are multiple versions behind:******

Be certain to run all of the upgrade scripts that fall between your previous version and the target version.

**DO NOT** just jump to the newest version - they must be followed in order!
