To use DbPop, you will need an empty copy of your production database.

This article shows how to create a Docker image of your SQL Server database in a few steps:

1. Export the definition of your production database, without data, into one big SQL file.
2. Create an empty copy of your production database in Docker using the SQL file.
3. Create a Docker image of that development database, and store it in the cloud.
4. Run your development database.

# 1. Export the database definition

In this step, we will extract all the SQL statements necessary to recreate your production database, but without any data.<br/>
The end result will be one large .sql file.

* Open SQL Server Management Studio and connect to your production database or to a copy of the database.
* Right-click your database and select Tasks > Generate Scripts
  <img width="989" alt="image" src="https://github.com/cdandoy/DbPop/assets/2804807/4d996369-0a37-43cf-bada-6ded32043d5d">


* Skip the Introduction panel
* On the next panel select "Script entire database and all data objects", then press Next
  <img width="989" alt="image" src="https://github.com/cdandoy/DbPop/assets/2804807/8d96a605-508e-4af6-b35f-425dc5808df7">


* On the next panel select "Save as script file", check "Single script file", and take note of the file name (1).
* On the same panel, click the "Advanced" button (2).
  <img width="989" alt="image" src="https://github.com/cdandoy/DbPop/assets/2804807/e95d7fa0-07e3-41de-9cea-025e4bbe8093">


* Make sure the "Types of data to script" is "Schema only".
* Check the "Table/View Options", all options should be set to "True" except "Script Change Tracking".
  <img width="989" alt="image" src="https://github.com/cdandoy/DbPop/assets/2804807/39458e6b-ca36-4b03-a45d-5a7ed7cd32ce">


* Press OK on the "Advanced Scripting Options", then Next to advance to the "Summary" panel.
* Press Next to generate the SQL file.

# 2. Create your development database

This step will create a copy of your production database, but without any data, in a Docker container.<br/>
**Important: Before you proceed, make sure you are no longer connected to your production environment.**

* Run the following command to create an empty SQL Server database in Docker.<br/>Pick your own password, but make sure it matches the requirements, otherwise your database will not start: "_The password must be at least 8 characters long and contain characters from three of the following four sets: Uppercase letters, Lowercase letters, Base 10 digits, and Symbols._"

```
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=abcdfG0!" -p 1433:1433  --name dbpop-database --hostname dbpop-database -d mcr.microsoft.com/mssql/server:2022-latest
```

* Open SQL Server Management Studio and connect to your newly created development database.
* Open the script that has been generated from your production database and click the "Execute" button.
  <img width="989" alt="image" src="https://github.com/cdandoy/DbPop/assets/2804807/377b3bea-4354-41a1-baa3-bb7e276d08b5">

# 3. Create a Docker image

In this step, you will store the image of your development database in the cloud.<br/>
The instructions are specific to the Docker Hub, because it is the easiest way to store a private image for free, but you should research which provider works best for you and your team.

| Provider       | Link                                                          |
|----------------|---------------------------------------------------------------|
| AWS            | https://aws.amazon.com/ecr                                    |
| Azure          | https://azure.microsoft.com/en-us/products/container-registry |
| DockerHub      | https://hub.docker.com                                        |
| Google         | https://cloud.google.com/artifact-registry                    |
| Quay (Red Hat) | https://quay.io                                               |

<br/>

Instructions:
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

# 4. Verify that your image is working

* We want to start with a clean slate: delete the development container:

```
docker rm dbpop-database
```

* and also delete the image:

```
docker rmi <your-account>/my-dev-database
```

* Now we can test downloading and running the image.<br/>
  This is the only command you and your team will need to start a fresh development database.

```
docker run -p 1433:1433 --name dbpop-database --hostname dbpop-database -d <your-account>/my-dev-database
```


