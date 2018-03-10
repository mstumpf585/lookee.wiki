# Installing lookee:

## Setup Python: 
For this project will be using python 3 so to make life easier lets change the default python

Check the current version <br>
`$ python`

If the version is 2.x follow the steps below, else skip this part. 

### Transition from python 2 to 3 

`$ update-alternatives --remove python /usr/bin/python2` <br>
`$ update-alternatives --install /usr/bin/python python /usr/bin/python3`

Verify the default python is 3 

`python`

## Install pip 
`$ apt-get install python3-pip` <br>

You can simlink pip3 to pip for ease of use but not necessary

`$ which pip3`<br>
`$ ln -s /usr/bin/pip3 /usr/bin/pip`

Verify the pip version 
`$ pip -V`


## Setup Virtual Environment
 
Install virtualenv with pip: <br>
`$ sudo pip install virtualenv` <br>

Make a virtual environment for lookee: <br> 
`$ virtualenv lookee_env` <br>
 
Activate the virtual environment: <br>
`$ source lookee_env/bin/activate` <br>

The prompt should now be: <br>
`(lookee_env)user@host:~/lookee_env$`<br>

## Setup lookee and Run the APP
Clone lookee:
`$ git clone https://github.com/mstumpf585/lookee.git`

If you have not set up a MySQL db yet please follow one of the wikis below based on your operating system: <br> 
[MySQL Ubuntu](https://github.com/mstumpf585/lookee/wiki/Database-Installation-Configuration-Linux)

Once your database is up and running and you edited the fields in settings.py install the dependencies for lookee <br>
`$ pip install -r requirements.txt` <br>

If you havn't already, create a super user
`$ python manage.py createsuperuser`

Now run the server!
`$ python manage.py runserver 127.0.0.1:8000`

Source: <br>
https://www.howtoforge.com/tutorial/how-to-install-django-on-ubuntu/ <br>
https://realpython.com/learn/start-django/#database-settings_3 <br>
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04
