## Setting Up the app
First clone the repository using ```git clone```. Run either using:
### Anaconda :
```
$ conda create -n rvs python=3
$ source activate rvs
$ pip install -r requirements.txt
```
### Virtualenv (python 3): 
In the ReviewSystem-master folder:
```
$ virtualenv ReviewSystem
$ . ReviewSystem/bin/activate
$ pip install -r requirements.txt
$ touch review_project/ratings/migrations/__init__.py
```

## Running the app locally
In review_system folder:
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
