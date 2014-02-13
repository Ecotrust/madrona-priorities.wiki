Start with the normal stuff:

1. Be sure to have git, vagrant, and fabric installed

2. Clone the repo with `git clone -b blm-juniper ...`

3. Check vagrant, fabric, and django settings:
   * If you don't map port 8000 to 8000 in the vagrantfile, you will need to update settings_local.py 'MEDIA_URL' and 'STATIC_URL' to aim at the right port. 
   * If running multiple virtual machines and port 2222 isn't available, be sure to update the fabric file to point 'dev' at the correct ssh port.

4. Gather files to be imported (see README)

5. ---Deprecated for now--- Update 'import_data()' in the fabfile to point to files to be imported ---- Instead: update the script ./import.sh to point at your data and run it instead of letting fab do this. TODO: Update fab to either handle this correctly or not run update automatically.

6. run `sudo chown postgres /home/vagrant/marxan_output/template` so that import_data can write where it needs to

7. Run vagrant up (run vagrant provision if anything goes wrong)

8. run vagrant ssh and set your virtualenv with `source /usr/local/venv/madrona-priorities/bin/activate`

9. `sudo apt-get update && sudo apt-get upgrade && pip install --upgrade setuptools` (this will avoid some errors, TODO: add to puppetfile)

10. Exit back to local and run fab dev init, it will break on tilestache.

11. Remove /usr/local/venv/madrona-priorities/src/TileStache and instead clone https://github.com/perrygeo/TileStache.git

12. `vagrant ssh` again, switch to venv, and run `pip install -r requirements.txt` inside of /usr/local/venv/madrona-priorities/src/TileStache and madrona
   * This will likely require you to install djmapnik by hand: 
   * `git clone https://github.com/springmeyer/djmapnik.git`
   * `cd djmapnik`
   * `python setup.py build && python setup.py install`

13. Run `python setup.py install` in both the tilestache and madrona directories

14. comment out tilestache and madrona from the requirements.txt file in priorities

15. Exit back to local, try fab dev init again

16. Some fixtures won't import - update to import layer_manager_juniper.json instead of project_base_layers.json

17. ssh in and in your virtual environment run `python manage.py install_media` to bring in the Madrona media

18. while ssh'd, install screen and run `screen python manage.py celeryd` . Use ctrl+a & ctrl+d to get out.

19. from your local machine, rung `fab dev runserver` and navigate a browser to localhost:8000 voila! Everything except layers (suspected due to failed fixture imports, may also be tilestache... will review docs).

20. Use your superuser to log in to the admin. In Layer Manager Organize your layers to look how you want (put the auto-generated ones somewhere intuitive).