# UCT Maths Competition

The UCT Maths Competition portal powers the registration and administration of the annual University of Cape Town Mathematics Competition.
The live version of the website is available at:

[https://portal.uctmathscompetition.org.za/](https://portal.uctmathscompetition.org.za/) 
 
The system allows teachers to sign-up their school and students for the upcoming UCT Mathematics Competition. Once that is done, the admins are able to allocate all students to venues for the competition and then record their scores and allocate prizes afterwards. It provides the admins with extra features to make distribution of answer sheets and results easier.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. 

## Prerequisites

Install the following software before setting up the project:

- Python 3.10
- PostgreSQL
- Redis
- uv (you don't need uv but it is recommended and the steps following use it)

### Redis on Windows

Redis is not officially supported on Windows. If you are developing on Windows, it is recommended to run Redis through WSL (Windows Subsystem for Linux).

Microsoft's installation guide:

https://learn.microsoft.com/en-us/windows/wsl/install

After installing WSL, you can install Redis inside your Linux distribution:

```bash
sudo apt update
sudo apt install redis-server
```

Start Redis:

```bash
redis-server
```

## Installation and set-up

A step by step series of instructions on how to get a development env running. 

### 1. Fork and Clone UCT Maths repository

It is generally safest to create your own fork of the repository and work from feature branches on your fork.

Clone your fork (in your work folder):

```bash
git clone <your-fork-url>
```

Alternatively, clone the main repository directly:

```bash
git clone https://github.com/j5int/uct-maths-competition.git
```


### 2. Create your virtual environment


##### Linux / macOS 

```bash
cd uct-maths-competition
uv venv -p 3.10
source .venv/bin/activate
```

#### Windows (PowerShell)

```powershell
cd uct-maths-competition
uv venv -p 3.10
.venv\Scripts\Activate.ps1
```

### 3. Install Requirements

```bash
cd uctMaths
uv pip install -r requirements.txt
```

> **Note**
>
> This project has been upgraded multiple times over its lifetime. When upgrading dependencies, review compatibility carefully and test all critical functionality before deploying changes.

### 4. Create a PostgresSQL Database

This can be done by going into pgAdmin4 then create a "uctmaths" database and user and grant appropriate permissions. 

### 5. Configure Application Settings



* Create a file `uctMaths/uctMaths/settings.ini` based off of the example [uctMaths/uctMaths/EXAMPLE_settings.ini](uctMaths/EXAMPLE_settings.ini).

* Update the following settings: 
    * **Database settings:** Configure the PostgreSQL connection details for your local environment.
    * **Secret Key:** The secret key can be set manually but should be something difficult to crack as it is used for encryption
    * **TEMPLATE_DIR:** should be the absolute path to `uctMaths/competition/interface` in your filesystem.
    * **Mail settings:** For local development you can use:
        * Mailhog
        * Django's console email backend
        * A test SMTP server

> **Important**
>
> If using a copy of the production database, ensure emails are not sent to real users.

* Sync database (create tables based on your Django models) and create superuser

```
(uctmaths_venv)~/work/uct-maths-competition/uctMaths$ python manage.py makemigrations #doesn't work
(uctmaths_venv)~/work/uct-maths-competition/uctMaths$ python manage.py migrate
(uctmaths_venv)~/work/uct-maths-competition/uctMaths$ python manage.py createsuperuser
```

* Start Django server
```
(uctmaths_venv)~/work/uct-maths-competition/uctMaths$ python manage.py runserver
```

* Open another terminal tab at the same time and run
```
(uctmaths_venv)~/work/uct-maths-competition/uctMaths$ python manage.py qcluster
```
This handles background tasks that would be too slow for the server to handle. For example, generating all answer sheets and sending emails to all schools. (need redis)

If you open [localhost:8000](http://localhost:8000) in your browser you should be able to access the website as users would see it. Open [localhost:8000/admin](http://localhost:8000/admin) to perform admin duties. You need to add yourself as a superuser in order to log in here. 

Following the steps outlined here, you will have a clean DB. You should ask one of the admins of the official website to provide a copy of the live database. When using a copy of the live database, make sure that you are not sending out emails to the teachers with registered email addresses. 

If you are given the database as a `.sql.gz` file, you should open it with an archiver utility such as WinRAR/7zip and extract the contained `.sql` file somewhere convenient. Using the terminal, navigate to the directory where the SQL file was saved. You can now import the database by running
```
psql -U postgres uctmaths < (filename).sql
```
where you can replace "postgres" with the name of the user owning the database (chances are it will also be "postgres").


## Modifying database models
The Django workflow is that changes to database models should only be done in a `model.py` file. For example: [uctMaths/competition/model.py](uctMaths/apps/competition/model.py). After you have changed a model, rerun `python manage.py makemigrations` and `python manage.py migrate`, and then check that the changes have been reflected in the database (use pgadmin). When you make your changes live, you will have to perform the migrations again. 
If you add columns manually, Django will become confused and you will have to write and run SQL scripts manually to reflect the changes. See [uctMaths/scripts/add_new_columns_022021.sql](uctMaths/scripts/add_new_columns_022021.sql) as an example of this.

Before making changes to models, check that you have an initial migration which is up-to-date with the database. If there is not an initial migration, Django will think that the next migration is the initial one, and if a table already exists, it will not make changes since the initial changes are typically for creating tables.

Check if there are migrations that need to be made every time you pull.

## Where to look
There are some good docs in [docs/userdoc](docs/userdoc) and [docs/readme](docs/readme). These were written in 2014, so are quite out of date.

[uctMaths/manage.py](uctMaths/manage.py) is the main file which you will typically run with `python manage.py runserver`.

[uctMaths/uctMaths](uctMaths/uctMaths) mainly contains configuration and settings for the server. Most of the useful files are in [uctMaths/competition](uctMaths/apps/competition).

Some of the important files:
* [uctMaths/competition/models.py](uctMaths/apps/competition/models.py): all of the classes which are used for turning database entities into objects in Python. The class attributes will match the columns in the database tables.
* [uctMaths/competition/admin.py](uctMaths/apps/competition/admin.py): this is where the admin operations get defined. Each class represents the admin import-export model where you can select entries and apply actions. To add new actions (items in the drop-down menu), add a new string to the `actions` attribute, then add a method with this same name and assign it a short description to show in the drop-down.
Action buttons can be created for actions that are independent of the selected items. Add a URL for the button's method, and then add a button to the HTML file referenced in the `change_list_template` field.
* [uctMaths/competition/compadmin.py](uctMaths/apps/competition/compadmin.py): the methods in [admin.py](uctMaths/apps/competition/admin.py) call functions in this file. This is where the actions get performed.
* [uctMaths/competition/urls.py](uctMaths/apps/competition/urls.py): mapping URLs to functions. If you want to add new buttons and pages, this is likely where you will do it.
* [uctMaths/competition/views.py](uctMaths/apps/competition/views.py): the URLs map to functions here. These functions return HTML pages that have been formatted. You can replace fields in the HTML pages here to allow pages to be dynamic.
