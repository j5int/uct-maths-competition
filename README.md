# UCT Maths Competition

The UCT Maths Competition portal powers the registration and administration of the annual University of Cape Town Mathematics Competition.
The live version of the website is available at:

[https://portal.uctmathscompetition.org.za/](https://portal.uctmathscompetition.org.za/) 
 
The system allows teachers to sign-up their school and students for the upcoming UCT Mathematics Competition. Once that is done, the admins are able to allocate all students to venues for the competition and then record their scores and allocate prizes afterwards. It provides the admins with extra features to make distribution of answer sheets and results easier.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. 

## Prerequisites

Install the following software before setting up the project:

- Python 3.11
- PostgreSQL
- Redis
- uv (you don't need uv but it is recommended and the following  steps use it)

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
For more information on redis:

https://redis.io/

## Installation and set-up

A step-by-step guide for setting up a local development environment.

### 1. Fork and Clone UCT Maths repository

It is generally safest to create your own fork of the repository and work from feature branches on your fork.

Clone your fork (in your work folder):

```
~/work$ git clone <your-fork-url>
```

Alternatively, clone the main repository directly:

```
~/work$ git clone https://github.com/j5int/uct-maths-competition.git
```
### 2. Create your virtual environment

#### Linux / macOS 

```
~/work$ cd uct-maths-competition
~/work/uct-maths-competition$ uv venv -p 3.11
~/work/uct-maths-competition$ source .venv/bin/activate
```
#### Windows (PowerShell)

```powershell
PS C:\work> cd uct-maths-competition
PS C:\work\uct-maths-competition> uv venv -p 3.11
PS C:\work\uct-maths-competition> .venv\Scripts\Activate.ps1
```

### 3. Install Requirements

```bash
(uct-maths-competition)~/work/uct-maths-competition$ cd uctMaths
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv pip install -r requirements.txt
```

> **Note**
>
> This project has been upgraded multiple times over its lifetime. When upgrading dependencies, review compatibility carefully and test all critical functionality before deploying changes.

### 4. Create a PostgreSQL Database

Using pgAdmin 4, create a database named 'uctmaths', create a database user, and grant the user appropriate permissions on the database.

### 5. Configure Application Settings

* Create a file `uctMaths/settings.ini` based off of the example [uctMaths/EXAMPLE_settings.ini](uctMaths/EXAMPLE_settings.ini).

* Update the following settings: 
    * **DEBUG:** Needs to be set to True for development.IF set to false, then `settings.ALLOWED_HOSTS` must be set in `
    `\uct-maths-competition\uctMaths\settings.py` 
    * **Database settings:** Configure the PostgreSQL connection details for your local environment.
    * **Secret Key:** The secret key can be set manually but should be something difficult to crack as it is used for encryption
    * **TEMPLATE_DIR:** should be the absolute path to `uctMaths/competition/interface` in your filesystem.
    * **Mail settings:** For local development you can use:
        * Mailhog
        * Django's console email backend
        * A test SMTP server



### 6. Apply Migrations and Create a Superuser

From the `uctMaths` directory create and apply migrations:

```bash
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py makemigrations
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py migrate
```
Create a superuser:

```bash
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py createsuperuser
```

### 7. Start the Django Server

From the `uctMaths` directory

```bash
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py runserver
```

### 8. Start background task processing

Ensure redis is running. Open a second terminal and run:

From the `uctMaths` directory

```bash
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py qcluster
```
This handles background tasks that would be too slow for the server to handle. For example, generating all answer sheets and sending emails to all schools.

## Accessing the Site

User-facing website:

http://localhost:8000

Admin interface

http://localhost:8000/admin

You will need a superuser account to access the Django administration interface.

## Loading a Production Database Backup

Following the steps outlined above, you will have a clean database. 

You should ask one of the admins of the official website to provide a copy of the live database. 

> **Important**
>
> When using a copy of the live database, make sure that you are not sending out emails to the teachers with registered email addresses. 

If you are provided with a `.sql.gz` file, extract the contained `.sql` file using:

- 7-Zip
- WinRAR
- `gunzip`

Using the terminal, navigate to the directory where the SQL file was saved. You can now import the database by running
```
psql -U postgres uctmaths < (filename).sql
```
where you can replace "postgres" with the name of the user owning the database (chances are it will also be "postgres").

## Modifying database models 
The Django workflow is that changes to database models should only be done in a `model.py` file. 

For example: [uctMaths/apps/competition/models.py](uctMaths/apps/competition/models.py). 

After you have changed a model, rerun:
```bash
(uct-maths-competition)~/work/uct-maths-competition/uctMaths$ uv run python manage.py makemigrations
uv run python manage.py migrate
```

Then check that the changes have been reflected in the database (use pgadmin). When you make your changes live, you will have to perform the migrations again. 

If you add columns manually, Django will become confused and you will have to write and run SQL scripts manually to reflect the changes. See [uctMaths/scripts/add_new_columns_022021.sql](uctMaths/scripts/add_new_columns_022021.sql) as an example of this.

Before making changes to models, check that you have an initial migration which is up-to-date with the database. If there is not an initial migration, Django will think that the next migration is the initial one, and if a table already exists, it will not make changes since the initial changes are typically for creating tables.

Check if there are migrations that need to be made every time you pull.

## Where to look
There are some good docs in [docs/userdoc](docs/userdoc) and [docs/readme](docs/readme). These were written in 2014, so are quite out of date.

### [uctMaths/manage.py](uctMaths/manage.py) 

This is the main file which you will typically run with:

```bash
uv run python manage.py runserver
```
### [uctMaths/uctMaths](uctMaths/uctMaths) 

This directory mainly contains configuration and settings for the server. 

Most of the useful files are in [uctMaths/apps/competition](uctMaths/apps/competition).

### [uctMaths/apps/competition/models.py](uctMaths/apps/competition/models.py)

All of the classes which are used for turning database entities into objects in Python. The class attributes will match the columns in the database tables.

### [uctMaths/apps/competition/admin.py](uctMaths/apps/competition/admin.py) 

This is where the admin operations get defined. 

Each class represents the admin import-export model where you can select entries and apply actions. 

To add new actions (items in the drop-down menu):

- Add a new string to the `actions` attribute.
- Add a method with this same name.
- Assign it a short description to show in the drop-down.

Action buttons can be created for actions that are independent of the selected items. Add a URL for the button's method, and then add a button to the HTML file referenced in the `change_list_template` field.

###  [uctMaths/apps/competition/compadmin.py](uctMaths/apps/competition/compadmin.py)
 
The methods in [admin.py](uctMaths/apps/competition/admin.py) call functions in this file. This is where the actions get performed.

### [uctMaths/apps/competition/urls.py](uctMaths/apps/competition/urls.py)

Maps URLs to functions. 

If you want to add new buttons and pages, this is likely where you will do it.

### [uctMaths/apps/competition/views.py](uctMaths/apps/competition/views.py): 

The URLs map to functions here. 

These functions return HTML pages that have been formatted. You can replace fields in the HTML pages here to allow pages to be dynamic.
