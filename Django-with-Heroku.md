# Create file requirements.txt
* Add libs
```
# heroku
django-heroku==0.3.1
gunicorn==19.9.0
```

# Edit setting.py
```
import django_heroku
...
...
# config heroku
django_heroku.settings(locals())
```
# Create file Procfile
```
web: gunicorn facebookhooksbe.wsgi --log-file -
```
# Refs
* https://medium.com/@qazi/how-to-deploy-a-django-app-to-heroku-in-2018-the-easy-way-48a528d97f9c
* https://simpleisbetterthancomplex.com/tutorial/2016/08/09/how-to-deploy-django-applications-on-heroku.html