See [Local Development Set Up](https://github.com/reed-college/vrfy/wiki/Local-Development-Set-Up)` to learn how to install everything. 
Each time you want to run the server, you need to open 4 terminal tabs/windows and run these 4 programs:
### Start Django
  * activate virtualenv and go in to project direcotry (i.e the folder with `manage.py`)
  * `python manage.py gruntserver`

### Start Redis (Used as a message broker with Celery)
  * You don't need to activate the virtualenv or go in to the project directory
  * `redis-server`
  * Test to see if it's up & accepting connections with `redis-cli ping`

### Celery
  * activate virtualenv and go in to project direcotry
  * in a new tab, start celery to monitor tasks with: `celery --app=vrfy.celery:app worker --loglevel=DEBUG`
  * (optional) in another tab, run `celery -A vrfy flower`, which starts a simple webserver so you can monitor the workers and tasks
  
### Tango
  * activate virtualenv
  * run `mockTango`
  * (optional) see [Getting Tango To Work](https://github.com/reed-college/vrfy/wiki/Getting-Tango-To-Work) For how to get a real version of Tango running.