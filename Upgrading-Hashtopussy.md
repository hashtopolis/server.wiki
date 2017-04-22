## Upgrading Hashtopussy

Backup /inc/load.php and /inc/Encryption.class.php and possibly the /files folder before attempting to update!
******( you have been warned )******

We do not support upgrading from "Legacy Hashtopussy" If you are running the Bitbucket version of this program you **must** completely re-install.

******Grab an updated copy of Hashtopussy:******

We don't care how you do it but, be sure its the newest version.

````git clone https://github.com/s3inlc/hashtopussy.git````

````git pull https://github.com/s3inlc/hashtopussy.git````

```Download as a zip.```


******Once you have an updated git repo you can replace your current working install with the new version.******

```cp /home/<user>/hashtopussy/src/* /var/www/hashtopussy/```

Restore your load.php, Encryption.class.php, and files dir (if applicable).

````cp ./load.php /var/www/hashtopussy/inc/````
````cp ./Encryption.class.php /var/www/hashtopussy/inc/````


******Load upgrade script******

```php -f /var/www/hashtopussy/inc/install/updates/update_vX.X.X_vX.X.X.php```




******If you are multiple versions behind:******

Be certain to follow the version numbering on the PHP upgrade scripts.

**DO NOT** just jump to the newest version they must be followed in order!
