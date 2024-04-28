# Dynaminczny Formularz Przedsiębiorcy (DFP)

## Install 
### Requirements:
- [Python 3.9+](https://www.python.org/downloads/)

## Prepare Project
#### Path Tree
```
.
└── DFP-PROJECT/
    ├── core/
    │   ├── core
    │   ├── dfp
    │   ├── requirements.txt
    │   └── ...
    └── env
```
#### Create virtual enviroment
```bash
python -m venv env
```
#### Go to virtual enviroment

```bash
cd env
```
#### Activate virtual enviroment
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
pip install -r requirements.txt
```
or
```bash
python -m pip install -r requirements.txt
```

### Run project in development enviroment
```bash
cd core

# Without port (default 8000)
py manage.py runserver --insecure

# With port 
py manage.py runserver 127.0.0.1:8000 --insecure
```

### Django can't run ourself in production, it needs NGINX to stream static files!

### Production deploy in progress...
 


 