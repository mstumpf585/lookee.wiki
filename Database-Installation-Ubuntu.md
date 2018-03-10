## Install MySQL 
```
$ apt-get update
$ apt-get install mysql-server libmysqlclient-dev
```

You should be prompted to provide a password... Don't forget it!

Run through the security script... Just hit no for everything for right now... <br>
`$ mysql_secure_installation`

## Create the Database 
```
$ mysql -u root -p
mysql> CREATE DATABASE myproject CHARACTER SET UTF8;
mysql> CREATE USER myprojectuser@localhost IDENTIFIED BY 'password';
mysql> GRANT ALL PRIVILEGES ON myproject.* TO mypoujrectuser@localhost;
mysql> FLUSH PRIVILEGES; 
mysql> exit
```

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

Sources: <br>
https://www.digitalocean.com/community/tutorials/how-to-use-mysql-or-mariadb-with-your-django-application-on-ubuntu-14-04