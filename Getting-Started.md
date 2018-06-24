## Installation
First clone the repository using ```git clone```. Then run by any of the methods.

### Using Anaconda :
```
$ conda create -n rvs python=3
$ source activate rvs
$ pip install -r requirements.txt
```
### Using Virtualenv (python 3): 
Open the ReviewSystem-master folder then type:
```
$ virtualenv ReviewSystem
$ . ReviewSystem/bin/activate
$ pip install -r requirements.txt
$ touch review_project/ratings/migrations/__init__.py
```

## Running the app locally

After successfully installing the app, running the app locally requires the user to migrate changes and create databases. Open the review_system folder and type in the following:

```
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py runserver
```

For subsequent executions, just write:
```
$python manage.py runserver
```
<!--Enter image of running server here-->
