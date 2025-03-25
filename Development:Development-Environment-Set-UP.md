# 1: Download the Dashboard git repo

Create a new directory for your project called dashboard 
You can do it with the command:
`mkdir ~/dashboard`

Install the git version control program with your preferred package manager

Navigate into that directory and clone the WSP-Dashboard git hub repository into it
``` bash
cd dashboard 
git clone https://github.com/Ekiree/ekiree-dashboard
```
  
Create two more directories, static and media
``` bash
mkdir static 
mkdir media 
```

To set up the development environment run the following in the directory `~/dashboard/ekiree-dashboard`

``` bash 
nix develop 
```


# 2: Set up Secrets

Make sure that you have the `nix` package manager installed

Create ".env" file and populate it with the follwoing secrets

Take a look at the example-secrets.json file
``` dotenv
``` dotenv
POETFOLIO_SECRET_KEY=your_secret_key_here
POETFOLIO_PRODUCTION=false
POETFOLIO_DB_NAME=your_db_name
POETFOLIO_DB_USER=your_db_user
POETFOLIO_DB_PASSWORD=your_db_password
POETFOLIO_DB_HOST=localhost
POETFOLIO_STATIC=/path/to/static
POETFOLIO_MEDIA=/path/to/media
POETFOLIO_EMAIL_HOST=smtp.example.com
POETFOLIO_EMAIL_USER=your_email_user
POETFOLIO_EMAIL_PASSWORD=your_email_password
```

When you load your development environment with the command `nix develop` you secrets should be automatically loaded in.

# 3: Database Configuration

Next, you will need to create a new database for Dashboard, with MySql.

Run the follwoing command;
``` bash 
sudo mysql
```

Then, in the mysql shell, run the follwoing command
``` sql
CREATE DATABASE poetfolio_dev;
```

Verify that you database has been created by using the command
``` sql
SHOW DATABASES;
```

Now we need to create a user that Django can use to access the database.
``` sql
CREATE USER 'poetfolio'@'localhost' IDENTIFIED BY '[the same password created in step 1]';
GRANT ALL ON poetfolio_dev.* TO 'poetfolio'@'localhost';
FLUSH PRIVILEGES;
```


Once you are done in MySQL you can exit from it with the following command
``` sql
EXIT;
```


# 4: Update your Database

Navigate to ekiree-dashboard/ekiree_dashboard
run the following command:
``` bash
python manage.py migrate
```

This will update your MySQL database, based on the migrations that you cloned from the git repository

# 5: Activate your development environment
Navigate to the `ekiree-dashbaord` directory and run the command `nix develop`

This will automatically load the required packages, and configure the rest of your environment
