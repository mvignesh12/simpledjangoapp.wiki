# Welcome to the simpledjangoapp wiki!

## PART1:

* django-admin startproject simpledjangoapp  
* cd simpledjangoapp/  
* python manage.py runserver 192.168.1.5:8080  
* goto 192.168.1.5:8080  
* stop server(ctrl+c)  
* python manage.py startapp app1  
* cd app1/  
* Add app1 to INSTALLED_APPS in settings.py in Django proj.  
* Cd app1 & Add views.py with,

`from django.shortcuts import render`  
`# Create your views here.`  
`def index(request):`  
    `context_dict = {'msg':"im there"}`  
    `return render(request, 'app1/index.html', context_dict)`  

* create urls.py with,

`from django.conf.urls import patterns, url`  
`from app1 import views`  
`urlpatterns = patterns('',`  
    `url(r'^$', views.index, name='index')`  
`)`

* cd simpledjangoapp/simpledjangoapp & edit urls.py with

`from django.conf.urls import patterns, include, url`  
`from django.contrib import admin`  

`urlpatterns = patterns('',`  
    `# Examples:`
    `# url(r'^$', 'simpledjangoapp.views.home', name='home'),`  
    `# url(r'^blog/', include('blog.urls')),`  

    `url(r'^admin/', include(admin.site.urls)),`  
    `url(r'^$', include('app1.urls')),`  
    `url(r'^app1/', include('app1.urls')),`  
`)`  

* mkdir -p templates/app1  
* vi index.html

`<!DOCTYPE html>`  
`<html>`  

  `<head>`  
    `<title>APP1</title>`  
  `</head>`  

  `<body>`  
    `<h1>Header1</h1>`  
    `<p>This is the message from context_dict var in views.py {{msg}}</p>`  
  `</body>`  
`</html>`  

`Add following lines to end of settings.py,`

`TEMPLATE_PATH = os.path.join(BASE_DIR, 'templates')`  
`TEMPLATE_DIRS = (`  
    `TEMPLATE_PATH,`  
`)`

* python manage.py runserver 192.168.1.5:8080  
* Launch 192.168.1.5:8080  

