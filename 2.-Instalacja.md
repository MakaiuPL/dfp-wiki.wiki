# Dynamiczny Formularz Przedsiębiorcy (DFP)

## Install 
### Requirements:
- [Python 3.9+](https://www.python.org/downloads/)

## Prepare Project
#### Path Tree
```
.
└── django-dfp/
    ├── core/
    │   ├── core
    │   ├── dfp
    │   └── manage.py
    └── requirements.txt
```
#### Create virtual environment
(inside django-dfp)
```bash
python -m venv env
```
#### Go to virtual environment

```bash
cd env
```
#### Activate virtual environment
##### Windows
```bash
./Scripts/Activate.bat
````
##### Linux
```bash
-
```

### Install Dependencies
```bash
cd core
pip install -r requirements.txt
```
or
```bash
cd core
python -m pip install -r requirements.txt
```
# Configure database
In settings.py edit [DATABASE variable](https://github.com/MakaiuPL/dfp-wiki/wiki/Dokumentacja-Techniczna#baza-danych-oraz-po%C5%82%C4%85czenie)


### Run project in development environment
```bash
cd core

# Without port (default 8000)
py manage.py runserver --insecure

# With port 
py manage.py runserver 127.0.0.1:8000 --insecure
```

### Django can't run ourself in production, it needs NGINX to stream static files!

### Production deploy in progress...
 


 