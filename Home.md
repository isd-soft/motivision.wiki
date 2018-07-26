## Annual Leave Assistant - Angular Web Application That Consumes a Spring REST API, on a PostgreSQL Database

### Technologies:

1. Angular;
2. Bootstrap;
3. Spring;
4. Hibernate/JPA;
5. PostgreSQL Database;
7. Java >=1.8.

### First of all, there is needed to install these softwares, on your PC:

1. JDK(Java Development Kit) >=1.8;
2. IDE => preferably Intellij(as we have developed our app in this IDE, and comes with all the features needed for this app to work);
3. PostgreSQL Database >=10;
4. Node.js=>latest version(it comes with Angular, and perfectly fits with above IDE).

### Further, I will use the shortened name of our app "ALA" - from Annual Leave Assistant

* Leaves Request Templates Considerations

_When a user tries to create a new template for Annual Leaves, the Title of the new Annual Leave, has to be the same as when is inserted into the Database. Which is in our case Postgre SQL._

> * "properties.txt" File Configuration

> **Important!!**
> * Inside "properties.txt", please add path till "leaves reports", (template_path={path}\concediu). {path} - here you gonna insert your path!!
> * Otherwise when you will try to download the leave request template, the function won't give you the right report! In fact the reports gonna be empty:(

**There is needed to create manually database in PostGRE SQL**

Please follow these steps:
* 1) After entering credentials, you will get this picture: http://joxi.net/E2pXz34c94ed92.png ;
* 2) Select Databases 1 => Right Click => Create Database ( screen shot: http://joxi.net/v29oLR6f3RkdWr.png )=> Database: leaveassistant => Save;
* 3) Now the database is created.

**Please continue further the instructions...**

Steps for starting using ALA:

1. ALA is made up of 2 big pieces:
	* Frontend (graphic interface);
	* Backend (functionalities, with integrated Database);
	* and other usefull stuff.

2. Let's assume that the app was already downloaded, and we need to run on our PC:
	* http://joxi.net/Vm6l6KPCDRKoDA.png - Open the project, from where is downloaded;
	* http://joxi.net/DrlRvK4ivGdPJ2.png - Select ALA, and then Hit ok;
	* In new opened window, will be ran the "Frontend Folder", therefore, we need to open the "Backend Folder", so we could manage the project more easily;
	* Go to => Left Corner of the Intellij (File) => Open => Select backend => Hit Ok (like in this screen shot: http://joxi.net/VrwNVy4cOjgNzA.png ) => Select to be opened in a New Window.

### Now you have opened, both parts of ALA app.

3. Before we could run ALA, we need to set up some things in the Backend folder.
 So, go to Backend folder in the new opened window => Open src folder, pass through main, and then click on resources folder to get to "application.properties" file, like in this screen shot: http://joxi.net/V2VED6ZSx8GpPm.png ;

4. Open the "application.properties" => And make sure to set up correctly PostgreSQL access rows (see the screen shot: http://joxi.net/RmzN9B4c0jVp8m.png )
PS: "server.port", "localhost:", and password may be different, and are setted when PostgreSQL is installed;

5. Before we should proceed to the next step, there is one important thing to do...
> You have to add NPM to ~PATH

**To do this, please follow these steps:**
* Use the global Search Charm to search "Environment Variables"
* Click "Edit system environment variables"
* Click "Environment Variables" in the dialog.
* In the "System Variables" box, search for Path and edit it to include C:\Program Files\nodejs 

6. Now, go to "Frontend Folder" on the other window.
What we need to do, is to open the "Terminal" situated in the footer of Intellij Window (see the screen shot: http://joxi.net/KAxNnp4cMvqwlm.png ).
 * In the opened Terminal Window, type the command "cd frontend/", ( see the screen shot: http://joxi.net/vAWvXWai1BKlM2.png ).
This will get you to: http://joxi.net/12MlWgqCMwX7dm.png ;
 * Once we are here, type the command "npm install": http://joxi.net/EA4jQdPTwvZaWm.png .
This command will install all the necessary files for your application to run in Angular (you'll have to wait around 1 min).
After this command, your app will "weight" a lot more.

7. At this step, ALA should be ready to run.
But, don't forget to open PostgreSQL Database (pgAdmin).

8. To run the app, follow these short steps:
	* In terminal, type "ng serve", see here: http://joxi.net/ZrJGQBlh9beZjm.png . This will cause your app to open.
	When ALA is running from here, it should look like this: http://joxi.net/n2YveL3io7VdBA.png , and app can be accessed from: http://localhost:4200/ .
	* Now, go to the other window (Backend Folder), and simply click here: http://joxi.net/BA0N9QPcJvwzvm.png .
	When ALA is running from here, it should look like this: http://joxi.net/82QEZj6SjV3g72.png .
	
* So, now when both (Frontend and Backend) are running, you can open the browser, and access: http://localhost:4200/login , like here: http://joxi.net/L21495PC8zVJ7m.png , where you can either login or register, at your wish.

** In case of any errors, ask Google :).
===================================================================================================