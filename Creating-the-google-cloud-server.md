This is instructions for creating/setting up the google cloud platform server and running the program
NOTE that this file does not include instructions for setting up the database tables and data. It just has info on creating the server and empty database.

Instructions for starting

1. Inside google cloud platform console
    1. Create a new VM
    1. Enable HTTP
    1. n1-standard-1 (1 vCPU, 3.75 GB memory)
    1. US West1 A
    1. Start VM
1. Inside VM console
    1. `sudo apt-get install apache2`
    1. `sudo apt-get install mysql-server`
    1. `sudo apt-get install nodejs`
    1. `sudo apt-get install npm`
    1. (nodejs and npm May not work, use this instead if it has broken dependencies)
        1. `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
        1. `sudo apt install nodejs`
        1. `sudo apt install npm`
    1. Test if things are installed
        1. `node --version`
        1. `npm --version`
        1. `apache2 -version`
        1. `mysql --version` 
1. Access mysql (will show up as MariaDB, if it shows up as “mysql” then that is fine too)
    1. `sudo mysql -u root -p`
    1. “Password: ” leave blank
    1. You will now be in the MariaDB shell/console
1. To create user for our application type in:
    1. `CREATE USER IF NOT EXISTS dev@localhost IDENTIFIED BY 'dev123';`
1. Create/use database with 
    1. `CREATE DATABASE HouseRental;`
    1. `USE DATABASE HouseRental;`
1. Grant Privileges to our new user
    1. `GRANT ALL PRIVILEGES ON HouseRental.* TO 'dev'@'localhost';`
    1. Exit mariadb console with CTRL + C or typing “quit”
1. Upload the project folder to /var/www/html 
    1. Can do this via zipping and uploading folder, then moving it then unzipping it
        1. `Sudo apt-get install unzip`
        1. Click gear at top right of screen>”upload file”
        1. Pick the project zip file
        1. To copy the file to the correct location
            1. `sudo cp filename.zip /var/www/html`
    1. OR can use git
        1. `Sudo apt-get install git`
        1. Travel to the /var/www/html folder
            1. `cd /var/www/html`
        1. Create a folder for git
        1. `sudo mkdir someprojectfoldername`
        1. Go in folder
        1. Use git as you would normally on PC
        1. `Git init`
        1. `Git remote add origin github-project-link`
1. ****MAKE SURE TO RENAME default index.html file inside html folder
    1. This is to ensure that directory browsing initiates rather than just rendering index.html
    1. Can do this with 
    1. `sudo mv index.html indexrename.html`
1. Start up NODE from inside projectfolder/server folder
    1. `npm install`
    1. `sudo npm start`
1. It should be working!


EDIT: IT MAY NOT BE WORKING

I am not sure why but my Node/mysql gives an error when trying to connect with the new user/password located in the app.js file.

    code: 'ER_NOT_SUPPORTED_AUTH_MODE',
    errno: 1251,
    sqlMessage:'Client does not support authentication protocol requested by server; consider upgrading MariaDB client',
    sqlState: '08004',
    fatal: true }
    failed connection to mysql

This error persists even after: 
1. changing the root user to have the correct password
1. sudo apt-get upgrade mysql-server
To solve this problem on my machine i switched it back to using 'dev'@'localhost' instead of 'root'@'localhost'

I did it with this
1. cd /var/www/html/server
1. sudo vi app.js

you will see the app.js page brought up

    // Connection with MySql
    var db = mysql.createConnection({
      host: "localhost", //'eunocontrole.com',
      port: 3306,
      user: "root", //"dev", // "eunoc863_dev", //
      password: "TT7HKK3hF2WmQL", //,"dev123", //
      database: "HouseRental" // "eunoc863_HouseRental" //
    });

"root" and "TT7HKK3hF2WmQL" must be changed to "dev" and "dev123".

    // Connection with MySql
    //Here I commented out root and TT7HKK3hF2WmQL and replaced with dev and dev123
    var db = mysql.createConnection({
      host: "localhost", //'eunocontrole.com',
      port: 3306,
      user: "dev", //"root", // "eunoc863_dev", //
      password: "dev123", //"TT7HKK3hF2WmQL", //,
      database: "HouseRental" // "eunoc863_HouseRental" //
    });

after this it should operate correctly, however it is a temporary fix as I need to find out how to use root user