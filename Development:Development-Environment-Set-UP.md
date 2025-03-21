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

Make sure that you have the `nix` package manager and the `sops` program installed

Generate an AGE key for the sops  program by running the following command
``` bash 
nix shell nixpkgs#age -c age-keygen -o ~/.config/sops/age/keys.txt
```

in Ubuntu, make `~/.config/sops/age/`, in age directory run following:

``` bash
nix shell nixpkgs#age -c age-keygen -o ~/.config/sops/age/keys.txt
```

Generate a public version of your key with the following command
``` bash 
nix shell nixpkgs#age -c age-keygen -y ~/.config/sops/age/keys.txt 
```

Create a .sops.yaml file in the ekiree-Dashboard home directory with the following code
``` yaml
keys:
  - &primary age<your public key>
creation_rules:
  - path_regex: secrets/secrets.json$
  key_groups:
  - age:
    - *primary
```

update the key in .sops.yaml

At this point, your dashbaord directory should look like this
```
dashboard
|- WSP-Dashboard
|- media
|- static
|- configuration.nix
|- .sops.yaml
|- secrets/
```

Navigate to the secrets directory of the dashboard project
``` bash
 cd ~/dashboard/ekiree-Dashboard/secrets
```

Take a look at the example-secrets.json file
``` json
{
        "poetfolio_secret_key": "example key",
        "poetfolio_production": "",
        "poetfolio_db_name": "example db name",
        "poetfolio_db_user": "example db user",
        "poetfolio_db_password": "example db password",
        "poetfolio_static": "example static directory location",
        "poetfolio_media": "example media directory location",
        "poetfolio_email_host": "example email server host",
        "poetfolio_email_user": "example emal server user",
        "poetfolio_email_password": "example email server password"
}
```

Run the following command to activate the sops program
``` bash
sops secrets.json
```

Create a secrets.json file with the same keys as the example-secrets.json file. Replace all of the values with the configurations needed for your development environment.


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
