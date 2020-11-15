This guide is to help you set up the Postgres database. This will be useful in accessing and testing the data set up in the models.

### Installing Postgres Mac Users

In order to set up the database and easily start a new server, we will be using PostgreSQL along with the Postgresapp and psycopg2.
1. Visit the [Postgres download site](https://www.postgresql.org/download/) and select Mac as your operating system. 
2. There are several ways to download Postgres but we will be using the [postgresapp](https://postgresapp.com/) option
3. Visit the downloads on the postgresapp and download the latest version of PostgreSQL, version 13
4. Open the application and click **Initialize** to create a new server
5. Configure your $PATH to use the included command-line tools (optional):
    * `sudo mkdir -p /etc/paths.d &&`
    * `echo /Applications/Postgres.app/Contents/Versions/latest/bin | sudo tee /etc/paths.d/postgresapp`
6. Now you should have your server up and running locally

### Installing Postgres Linux Users

Luckily, Ubuntu already has Postgres downloaded. However, this might not be the latest version of it installed. If you'd like to get the most up to date version, they can be downloaded from the PostgreSQL apt repository. 

    Create the file repository configuration:
    sudo sh -c \'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list\'

    Import the repository signing key:
    wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -

    Update the package lists:
    sudo apt-get update

    Install the latest version of PostgreSQL.
    If you want a specific version, use 'postgresql-12' or similar instead of 'postgresql':
    sudo apt-get -y install postgresql

### Setting up our OCCUR database (All Users)
1. We will use the command line to interact with Postgres. Open a terminal shell and run the command `psql` to open a command-line server. 
2. Create a new database using the command `CREATE DATABASE occurdb;` (Remember the semicolon! It is essential to Postgres syntax.)
3. Now to connect to that database on the command line run the command `\connect occurdb`. You should receive a confirmation that you are 
connected and the database name on the shell should display as `occurdb=#`
3. In addition we will also create a user and user password to grant privileges to access this database. Run the command `CREATE USER <insert username> WITH PASSWORD '<insert password inside quotations>';` Remember these credentials as they will be necessary to connect to the database in your settings.py file.
4. Lastly, we want our user to have privileges to access this database: `GRANT ALL PRIVILEGES ON DATABASE "occurdb" to <the username you just created>;`.

### Setting up our OCCUR database with Django
Before changing any of our Django files, we must ensure that our settings.py file is listen in our .gitignore file. This is to avoid exposing our database credentials. By storing this file in the .gitgnore, we do not end up pushing it to the main GitHub repo which is accessible to anyone.

Ensure that you are in the backend virtual environment:
    
    cd backend
    source backendEnv/bin/activate
    pip install -r requirements.txt
    python3 manage.py runserver

Next, open your settings.py file and add the `rest_framework` and `api.apps.ApiConfig` apps to your list of installed apps. Your list should look as follows:

    INSTALLED_APPS = [
    'rest_framework',
    'api.apps.ApiConfig',
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    ]

Closer to the bottom of the file there will be a dictionary called `DATABASES`. Change the following keys in the DATABASES 'default' item to match your database connection settings:

    DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': 'occurdb',
        'USER': '<username>',
        'PASSWORD': '<password>',
        'HOST': 'localhost', # '127.0.0.1' for localhost through TCP.
        'PORT': '5432', 
        }
    }

### Running into Errors
There are a lot of possible installations errors that can come up. Here are a few tips just incase you run into one of them
* Ensure that the Postgres server is actually running on the Postgres.app. This can be done by clicking start and ensuring that the server has a green tick and says "Running"
* The post 5432 might say it is already in use. If this is the case, we must kill the process using it (brutal). To do so run: `sudo pkill -u postgres` and try again
* I guess I don't have as many tips s I thought... Remember, stackoverflow is your friend :D 

