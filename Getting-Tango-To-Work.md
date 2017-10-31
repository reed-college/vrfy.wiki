### Getting Tango to work
This part is optional. Instead of installing Tango, you can run the `mockTango` command in your virtualenv. You won't get full functionality, but it should be enough for most development. 
  * clone Tango to your machine
  * Follow [their instructions](https://github.com/autolab/Tango/wiki/Set-up-Local-Docker-VMMS) for getting Tango running with docker
  * In `vrfy/settings.py` change `TANGO_ADDRESS` to the Tango server's address, `TANGO_KEY` to one of the keys for the server and `TANGO_COURSELAB_DIR` to the directory where Tango will store its courselabs
  * When you start the server you may want to use sudo, ie: `sudo python restful-tango/server.py` to make sure it has permission to edit the courselabs

### To get tango to work (if you don't have a linux machine):
  * (get help with docker)[https://docs.docker.com/installation/mac/#from-your-command-line]
  * `brew install boot2docker`
  * `boot2docker init`
  * `boot2docker start`
  * `eval "$(boot2docker shellinit)"`

Docker examples
Starts an niginx webserver, keeps the process running, publishes the ports, uses the files at the given path, and calls it mysite
`docker run -d -P -v $HOME/site:/usr/share/nginx/html --name mysite nginx`
`docker ps` //lists processes
`boot2docker ip` //boot2docker's ip
`docker pull ubuntu` //grab a linux distro