* Download [wexcommerce-db.zip](https://github.com/aelassas/wexcommerce/releases/tag/v1.0) down to your machine.
* Restore wexCommerce demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="wexcommerce.*" --archive=wexcommerce.gz
```

Don't forget to set $PASSWORD.

Unzip cdn.zip on your web server so that the files will be accessible through http://localhost/cdn/wexcommerce/

cdn/wexcommerce/ contains the following folders:

* cdn/wexcommerce/products: This folder contains products images.
* cdn/wexcommerce/temp: This folder contains temporay files.

**Admin user**: admin@wexcommerce.com<br>
**Password**: sh0ppingC4rt<br>

**Frontend user**: jdoe@wexcommerce.com<br>
**Password**: sh0ppingC4rt<br>