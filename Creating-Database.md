Creating database inside google VM

Please use this guide after the "Creating the google cloud server" guide

* when references to files are made, check for them in the GoogleDrive CSIS 3300 Project/SQL folder
* Use the gear in the top right of your VM console > "upload file" to bring files into your VM
* Make sure you have the most updated versions of the files
* You can run files in Vm or mysql console by typing `source FILENAME`

1. While inside the google cloud server...
1. start the mysql command console with `sudo mysql -u root -p`
    1. it will ask for password, leave blank and press enter
    1. You will now be in the console
    1. create the database by running file "createDB_server.sql" or running  
        1. `CREATE DATABASE IF NOT EXISTS HouseRental;`
        1. `USE HouseRental;`
1. The database will be created but have no users,
    1. Make sure you are selected on the database and run file "createUser.sql" or running
        1. `CREATE USER IF NOT EXISTS dev@localhost IDENTIFIED BY 'dev123';`
        1. `GRANT ALL PRIVILEGES ON HouseRental.* TO 'dev'@'localhost';`
    1. This should make a user our Nodejs server can use to access the database
1. Now create the tables of the database by running file "rental_mariadb.sql"
    1. Insert the data by running "insertDDLRental.sql"

if you want you can check the database by running "select * from TABLENAME" or running 