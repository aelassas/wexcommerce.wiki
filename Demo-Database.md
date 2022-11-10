* Download [weecommerce-db.zip](https://github.com/aelassas/weecommerce/releases/tag/v1.0) down to your machine.
* Restore weeCommerce demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="weecommerce.*" --archive=weecommerce.gz
```

Don't forget to set $PASSWORD.

Unzip cdn.zip on your web server so that the files will be accessible through http://localhost/cdn/weecommerce/

cdn/weecommerce/ contains the following folders:

* cdn/weecommerce/products: This folder contains products images.
* cdn/weecommerce/temp: This folder contains temporay files.

**Admin user**: admin@weecommerce.com<br>
**Password**: sh0ppingC4rt<br>