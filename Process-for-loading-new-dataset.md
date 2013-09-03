If you want to upload a new dataset:

```
# copy data via scp to remote server
ssh <remote server>
source <venv>/bin/activate
cd <src>/priorities
touch ../MAINTENANCE_MODE
# edit local_import.sh or import.sh
sh local_import.sh
python manage.py clear_cache
export APP=usfw2 
sudo rm -rf /tmp/$APP-stache 
python manage.py precache
sudo chmod -R 775 /tmp/$APP-stache
sudo chown -R mperry:www-data /tmp/$APP-stache
touch ../deploy/wsgi.py
sudo service celeryd_name_of_app restart
# TEST
rm ../MAINTENANCE_MODE
```