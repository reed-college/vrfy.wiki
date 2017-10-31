### Start the Database / Create a Table
* `pg_ctl start -D /usr/local/var/postgres`
* `psql -l`  //lists databases
* `createuser vrfy_dev_usr`
* `createdb -O vrfy_dev_usr vrfy_dev`

### Setting up the Django Server and everything:
  * (if you don't have python3 installed, `brew install python3`. if you don't have homwebrew installed, do that.)
  * start postgres database should be something like `pg_ctl start -D /usr/local/var/postgres`, where `/usr/local/var/postgres` is the location of the database. 
  * In another tab/window `cd <vrfy-dir>` and create/start a virtualenv
    - `mkdir ~/Envs/sds_vrfy`
    - `pyvenv ~/Envs/sds_vrfy`
    - and once you're in the directory where this project is, activate the virtual environment with: `source ~/Envs/sds_vrfy/bin/activate`
  * `pip install -r requirements.txt` this command installs the python libs for this project 
   * if you get errors installing pscopg2 and you're on ubuntu, try `sudo apt-get install libpq-dev python-dev`
  * `npm install` this command installs the node modules required for this project (if you don't have node installed `brew install node`)
  * `bower install` this command installs the bower components required for this project (if you don't have bower installed `npm install -g bower`)
  * `python3 manage.py collectstatic` this collects static files from the static folders and the bower_components directories (as per vrfy/settings.py).
  * if you're running this for the first time or have changed the models at all, make migrations (see below)
  * `grunt` this command creates the files & folder necessary (e.g course/static/course)
  * `python3 manage.py gruntserver`  this is a *custom* command that integrates the task runner grunt with the traditional runserver command provided by django (see [https://lincolnloop.com/blog/simplifying-your-django-frontend-tasks-grunt/] if you're curious). Grunt compiles all .scss files into .css, concatenates all .js files and puts them into the /static/ subdirectory of the course app. Whenever a change is made to a .js file in course/js (and respectively, a .scss file in course/sass) grunt recompiles everything and the changes are reflected in the browser (at localhost:8000).  Of course, you can always use `python3 manage.py runserver`, which runs the server using localhost at port 8000. 

  * (Add `/admin` to see the admin interface (which is all there really is to see right now, since the authentication is hardcoded in for this development environment) if you add some problems & problem sets and go back to the home page you'll be able to see the problem sets and problems on the main page)

### If there are migrations to make (Which there will be first time you install):
  * `python3 manage.py makemigrations <app_name>`
  * `python3 manage.py migrate`


### Testing via the admin interface
  * log in (create a superuser if you didn'd do that already)
  * any problems (and associated solution files) that are created will be added to the problem_assets folder (for more on the directory structure surrounding that, see solution_file_upload_path() and student_file_upload_path() in course/models.py)


### Create a user for the admin interface:
  * `python3 manage.py createsuperuser`

Now that you have everything set up, you can [Run the Server](https://github.com/reed-college/vrfy/wiki/Running-The-server)