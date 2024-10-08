* Download and install [MongoDB Command Line Database Tools](https://www.mongodb.com/try/download/database-tools).
* On Windows, add MongoDB Command Line Database Tools folder to `Path` environment variable.
* Download [wexcommerce-db.zip](https://github.com/aelassas/wexcommerce/releases/latest) down to your machine.
* Restore wexCommerce demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="wexcommerce.*" --archive=wexcommerce.gz
```

Don't forget to set `$PASSWORD`.

If you are using MongoDB Atlas, put your MongoDB Atlas URI in `--uri=` command line argument:
```
mongorestore --verbose --drop --gzip --uri="mongodb://admin:$PASSWORD@127.0.0.1:27017/bookcars?authSource=admin&appName=wexcommerce" --nsInclude="wexcommerce.*" --nsFrom="wexcommerce.*" --nsTo="wexcommerce.*" --archive=wexcommerce.gz
```

Unzip cdn.zip on your web server so that the files will be accessible through http://localhost/cdn/wexcommerce/

cdn/wexcommerce/ contains the following folders:

* cdn/wexcommerce/users: This folder contains users images.
* cdn/wexcommerce/categories: This folder contains categories images.
* cdn/wexcommerce/products: This folder contains products images.
* cdn/wexcommerce/temp: This folder contains temporay files.


**Admin user**: admin@wexcommerce.com<br>
**Password**: sh0ppingC4rt<br>

**Frontend user**: jdoe@wexcommerce.com<br>
**Password**: sh0ppingC4rt<br>