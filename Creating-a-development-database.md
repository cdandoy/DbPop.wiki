To use DbPop, you will need an empty copy of your production database.

This article shows how to create a Docker image of your SQL Server database in a few steps:
1. Export the definition of your production database, without data, into one big SQL file.
2. Create an empty copy of your production database in Docker using the SQL file.
3. Create a Docker image of that development database, and store it in the cloud.
4. Run your development database.

# Export the database definition
* Open SQL Server Management Studio and connect to your production database or to a copy of the database.
* Right-click your database and select Tasks > Generate Scripts
* Skip the Introduction panel
* On the next panel named Choose Objects, make sure you select "Script entire database and all data objects", then press Next
* The next panel is named "Set Scripting Options", select "Save as script file", check "Single script file", and take note of the file name.
* On the same panel, click the "Advanced" button.
* Make sure the "Types of data to script" is "Schema only".
* Check the "Table/View Options", all options should be set to "True" with the exception of "Script Change Tracking".
* Press OK on the "Advanced Scripting Options".
* Press Next to advance to the "Summary" panel.
* Press Next to generate the file.

# Create your development database.
* Run the following command to create an empty SQL Server database in Docker.<br/>Pick your own password, but make sure it matches the requirements: "_The password must be at least 8 characters long and contain characters from three of the following four sets: Uppercase letters, Lowercase letters, Base 10 digits, and Symbols._"
```
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=abcdfG0!" -p 1433:1433  --name dbpop-database --hostname dbpop-database -d mcr.microsoft.com/mssql/server:2022-latest
```
* Open SQL Server Management Studio and connect to your newly created development database.
* Open the script that has been generated from your production database and click the "Execute" button.

# Create a Docker image of your development database.
* Go to https://hub.docker.com/ and create an account if you do not already have one.
* If you have created a new account, go to Docker Desktop and log into your new account.
* Click "Create repository"
* Give it a name, "my-dev-database" for example, make it private, click "Create"
* Take note of the full repository name, at the top-right, it says `docker push <your-account>/my-dev-database:tagname`
* Open a command prompt and stop the container by typing:
```
docker stop dbpop-database
```
* Now create an image from that container by typing:
```
docker commit dbpop-database <your-account>/my-dev-database
```
* Finally, lets push that image to our repository:
```
docker push <your-account>/my-dev-database
```
# Verify that your image is working
* We want to start with a clean slate: delete the development container:
```
docker rm dbpop-database
```
* and also delete the image:
```
docker rmi <your-account>/my-dev-database
```
* Now we can test downloading and running the image:
```
docker run -p 1433:1433 --name dbpop-database --hostname dbpop-database -d <your-account>/my-dev-database
```


