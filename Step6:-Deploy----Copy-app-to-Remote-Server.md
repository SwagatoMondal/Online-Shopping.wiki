There are multiple ways to copy your Django Web application to the remote server :
1. GitHub clone
2. File copy
3. Via CLI

This document will cover on how we can achieve this using CLI commands. So let's get back to your local machine and do the following.

## Activate virtual env -
Re-activate the virtual environment (which you should have done while creating the project).
```
source /path-to-app/bin/activate
```

## Check all dependencies
To display all your dependencies, run the following command (PIP must be installed) -
```
pip freeze
```

## Copy all dependencies to requirements.txt
To copy all the dependencies -
```
pip freeze > requirements.txt
```
NOTE : Make sure to copy the file into your project if not done.

## Copy project to Web Server
```
scp -r <django-project root> username@<IP Address>:~/
```
NOTE : This copies the Django project from your local to the specified path of remote, which is Home for the given user.

## Verify in Web Server
Run `ls` command on the folder you copied to verify the previous command.

## Install dependencies
```
sudo apt-get install python3-pip
sudo apt-get install python3-venv
```

## Activate virtual environment
```
python3 -m venv <project-location>/venv
source <project-location>/venv/bin/activate
```

## Install dependencies for project in remote machine
```
pip install -r requirements.txt
```

## Test your app

### Static changes
To test your app on local, some changes are required in your `settings.py` file.
```
// Other details

ALLOWED_HOSTS = ['<Enter your IP_ADDRESS>']

// Add the next line
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
STATIC_URL = '/static/'
```
Save and exit the file.
```
python manage.py collectstatic
```
You can run `ls` command to check for `static` dir.

### Run server
To run server, run the following command (remember we allowed only PORT 8000) -
```
python manage.py runserver 0.0.0.0:8000
```
To verify go to your browser and open `<remote IP-address>:8000`.

### Install Apache and WSGI
```
sudo apt-get install apache2
sudo apt-get install libapache2-mod-wsgi-py3
```

#### Configure Apache Web Server