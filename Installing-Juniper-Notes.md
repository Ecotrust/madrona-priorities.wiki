Start with the normal stuff:

1. Be sure to have git, vagrant, and fabric installed

2. Clone the repo with `git clone -b blm-juniper ...`

3. Check vagrant settings
   * Note: This will not work with the django dev server if you don't map port 8000 to 8000

4. Gather files to be imported (see README)

5. Update 'import_data()' in the fabfile to point to files to be imported

6. Run vagrant up (run vagrant provision if anything goes wrong)

7. run vagrant ssh and set your virtualenv with `source /usr/local/venv/madrona-priorities/bin/activate`

8. `sudo apt-get update && sudo apt-get upgrade && pip install --upgrade setuptools` (this will avoid some errors, TODO: add to puppetfile)

9. Exit back to local and run fab dev init, it will break on tilestache.

10. `vagrant ssh` again, switch to venv, and run `pip install -r requirements.txt` inside of /usr/local/venv/madrona-priorities/src/tilestache and madrona

11. Run `python setup.py install` in both the tilestache and madrona directories

12. comment out tilestache and madrona from the requirements.txt file in priorities

13. Exit back to local, try fab dev init again, to be stuffed by installing djmapnik

14. Install djmapnik by hand:
   * `git clone https://github.com/springmeyer/djmapnik.git`
   * `cd djmapnik`
   * `python setup.py build && python setup.py install`

15. ...