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

Install django and mysqlclient:
`$ pip install django mysqlclient`

## Create Django Project 
I created the Django project in my virtual env directiory lookee_env... Not sure if that is the best place for it but we can figure that out later.
`$ cd lookee_env` <br>
`$ django-admin.py startproject lookee .` Don't forget the period!

## Configure Database Settings 
Open your settings.py file in a text editor 

Find an area of text that looks like the following: 
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```

You will need to add the following to with your database info
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'myproject',
        'USER': 'myprojectuser',
        'PASSWORD': 'password',
        'HOST': 'localhost',
        'PORT': '',
    }
}
```

