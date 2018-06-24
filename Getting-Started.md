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
Setting up Database models:
```
$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py runserver
```

Running the app:
```
$ python manage.py runserver
```
<!--Enter image of running server here-->
