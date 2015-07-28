* To install upload the zip file
* Uncompress it to buscocasa
* Set owner
```
sudo chown -R user buscocasa
```
* Set www-data folders owner
```
sudo chown -R www-data:www-data storage
sudo chown -R www-data:www-data public/images/temp
sudo chown -R www-data:www-data public/images/listings/full
sudo chown -R www-data:www-data public/images/users
```
* Set permissions for assets
```
find . -type d -exec chmod 755 {} \; && find . -type f -exec chmod 644 {} \;
```
* Change database password in config
* Change queues engine in config