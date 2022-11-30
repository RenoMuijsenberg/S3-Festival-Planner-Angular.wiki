This guide will show you how I would handle creating a feature for this application. I will include steps like setting up the project locally, Writing code/tests and I will even explain the automated steps that will be fired with GitHub actions. We will first start by reading the readme.md for this project.

## Reading project documentation
### Project documentation
Before starting to code it is always nice if you know what the vision is behind the project you will be working on for this there is the [readme.md](https://github.com/RenoMuijsenberg/S3-Festival-Planner-Angular/blob/dev/README.md). This file will start with a small description of the project to make the reader interested in reading more. After that I choose to do the rest of the text in the wiki and include the wiki in the readme via links because to me it looks cleaner an less threatening then a whole readme with only text.

I have thought about how I would like the order to be when I would look at someone else's readme. So after the little description I choose to put the project's vision as I find this to be one of the most important documents to read when going to work on someone else's project. Because of this file you get a quick inside in the mind of the owner of the project and maybe you have the same struggle or interest this project is for then him. After the inspiration I put the requirements in a story form.

The next file in the list is my choices of JavaScript framework and why I choose for this option. Before starting this project I did some research to all the commonly used frameworks (React, Vue, Angular). And made my choice based on this research. In the end I choose for using Angular because this was the only framework I have never used before and it is made by google that is a part of the application with the login. 

After this file I put the user story's. I made these user story's based on the project description from the first file. With every user story I thought of some acceptance criteria. The user story is done when the acceptance criteria are present and proved with tests.

### Project research
The next section in the readme will include some POC's (proof of concepts) for the project with an explanation how I implemented those things. I made a POC for logging in with Google and a POC for adding a event to a logged in user's calendar. You can read this if you want to see how I did certain things in my project.

For the readme section of the readme I did some research to things I wanted to use in the project or some errors I got while programming. I choose my first research to be about Git flow because I heard of this branching strategy but I never used it in one of my projects. I wanted to use it so my main research question was "How to use Git flow in a project". And the second research was about CORS because I have had some CORS error's for a very long time in I usually just allow all origins but this is not the best strategy so my main research questions was "How to configure CORS correctly in a project". 

### Project design
For this section I included some design files like wireframes and C4 model. You will need this to view these before starting to write code because those files contain the information of how I want the architecture / design of the application to be. For the wireframes I made a quick sketch of the main screens and I though about how it was easy for the user to use the application.

For the C4 model I made only C1, C2 and C3 because the fourth goes into to much detail for me. You can view these to know the architecture of the application.

## Setting up the project locally
In this section we will setup the project locally. We will start by cloning the project after that we will initialize Git flow and after that we will configure everything correctly so we can start adding a feature after this step.

### Cloning the project 
I use Git bash as my terminal on a Windows 11 computer.
* First navigate to a folder you would like the project to be in or create a new folder.
* Right click in this folder -> Show more options -> Git bash here. This will open Git bash in the path of this folder.

![image](https://user-images.githubusercontent.com/43666923/204253168-536bfc9c-53a9-40a2-b1a9-7968b6e34759.png) -> 
![image](https://user-images.githubusercontent.com/43666923/204253243-6c2e2c6a-eb35-4f54-972e-098f4a81bc2c.png) -> 
![image](https://user-images.githubusercontent.com/43666923/204253297-301d3f8a-b0dc-487a-a00e-61dc4403d812.png)

* In the terminal type: `git clone https://github.com/RenoMuijsenberg/S3-Festival-Planner-Angular.git && git clone https://github.com/RenoMuijsenberg/S3-Festival-Service.git` This will clone the front-end and back-end project and put it in this folder.

![image](https://user-images.githubusercontent.com/43666923/204254060-fb7aba12-739a-4631-96bb-a24c5afb1a1a.png)

* Type `cd S3-Festival-Planner-Angular` to navigate to the front-end project.
* Create a dev branch by typing `git branch dev`
* After that init Git flow with `git flow init`
* Press 'enter'
* Type 'dev' and press enter
* Press 'enter' for all the coming questions

![image](https://user-images.githubusercontent.com/43666923/204255532-fca06e36-12e4-4331-bc6a-2cb42836657a.png)

Now Git flow is ready for use in this project. Know we need to setup Git flow our back-end project.
* Type `cd ../S3-Festival-Service` and repeat the steps starting from creating the dev branch.
* After these steps open the projects and type in both of the projects terminal `git checkout dev` to go to the dev branch.

![image](https://user-images.githubusercontent.com/43666923/204748787-5eff4da5-8b5a-4e31-b177-d7267e7c202d.png)

* In the Angular project type `npm i` to install all packages

![image](https://user-images.githubusercontent.com/43666923/204748722-744113da-8af0-4ccc-9be9-51b88bc2d67e.png)

* For the ASP.net we need to setup a local database.
* Download and install a [Microsoft SQL Server and the SQL server manager](https://go.microsoft.com/fwlink/p/?linkid=2215158)
* Open the SQL Server manager and connect to the just setup database

![image](https://user-images.githubusercontent.com/43666923/204749154-ca3c2454-422f-4b3c-8d68-4b9a125cc6dc.png)

* Once connected right click the folder 'databases' and select 'New database'

![image](https://user-images.githubusercontent.com/43666923/204749554-a0246c3b-79bc-4723-b3c3-8d4f7275eb5d.png)

* Make the database name 'FestivalPlanner' and hit OK this will have made a new database

![image](https://user-images.githubusercontent.com/43666923/204749796-325a7baa-edd1-4429-835f-314f4c10e3f7.png)

* After go to the ASP.net project and navigate to the 'appsettings.json' file.
* Add the connection string but change the Server= To your own PC.

![image](https://user-images.githubusercontent.com/43666923/204750317-3f2b89c6-6004-4776-ba4f-56d0174df80d.png)

* After that we need to migrate our database files to the database via the ef-core toolkit.
* In the console type `dotnet tool install --global dotnet-ef` to install the ef-core toolkit.
* In the console type `dotnet ef database update --project FestivalService` to update the database.

![image](https://user-images.githubusercontent.com/43666923/204751093-437ee5c7-47db-467d-9f6c-fc1c2b6ebd74.png)

* After you can check in the SQL Server Manager if the tables are in the database

![image](https://user-images.githubusercontent.com/43666923/204751219-4255b0c0-434c-4903-b833-6922a6f3e818.png)

* Now right click this table and 'edit top 200 rows'

![image](https://user-images.githubusercontent.com/43666923/204751420-5fd97d3b-71b7-4a9d-b679-335e23784c61.png)

* Fill this with some dummy data the id needs to be a GUID so you can use this one: 'f618100f-c0ff-443d-9409-28ec8f0fb180'
* Fill in like this or some formatting wont work in the front-end project

![image](https://user-images.githubusercontent.com/43666923/204753071-15f87708-012c-4426-bffa-d3cfaf308f98.png)

* You can check if everything works by starting the ASP.net project and hitting the get all festival endpoint

![image](https://user-images.githubusercontent.com/43666923/204753488-a44b1270-2d4c-46fd-9a7d-06d401f61192.png)


Now our local project are setup up and it is time to add a feature to the project. First of all it is important to check the GitHub board for available work. So we will open the [GitHub board](https://github.com/users/RenoMuijsenberg/projects/1/views/1).





