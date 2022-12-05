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


Now our local project is setup up it is time to add a feature to the project. 

## Creating the feature

First of all it is important to check the GitHub board for available work. So we will open the [GitHub board](https://github.com/users/RenoMuijsenberg/projects/1/views/1) and check the backlog of issues that yet have to be done.

![image](https://user-images.githubusercontent.com/43666923/205601327-a57d2ab4-d72d-4114-8da6-00f78500cf05.png)

I will be working on the delete all festival issue.

![image](https://user-images.githubusercontent.com/43666923/205601422-dde3b77d-8c78-4e52-bdba-263eed17eaac.png)

I will assign my account to this issue and drag it to the in progress column.

![image](https://user-images.githubusercontent.com/43666923/205601580-e873c59c-7d04-4e2d-9ae3-110c03d11744.png)
->
![image](https://user-images.githubusercontent.com/43666923/205601636-957e7847-b8a3-4cfb-acc8-0646873438d9.png)

I will firstly make a feature branch to work in that matches the name of the feature. In the terminal type: `git flow feature start {name of the feature}`. This will switch you to a branch you can work on.

![image](https://user-images.githubusercontent.com/43666923/205617277-27869b40-37db-41cd-97f2-239aff13a30b.png)

Now in the code I firstly will make an endpoint in the festival controller to allow the method being accessed. 

![image](https://user-images.githubusercontent.com/43666923/205603443-c9cb7f45-d380-4812-8a6a-e83bbb95c003.png)

To test if this method is created run the application and check if the swagger UI shows the function.

![image](https://user-images.githubusercontent.com/43666923/205603599-5b3a1a29-c7f8-43bb-a075-f51311dddbf1.png)

Now that it is accessible we have to call the service from this function so I add the following code. This will give an error because it is not yet exposed by the interface.

![image](https://user-images.githubusercontent.com/43666923/205604556-62567510-4f44-4972-b68e-2b78dbd28fc6.png)

Now we have to create the function in the service and expose it via the interface so that the error in the controller will go away.

![image](https://user-images.githubusercontent.com/43666923/205605366-e6243d0c-cab4-442d-94cb-e863517bc70d.png)

To expose it go to the IFestivalService and add this part of the function.

![image](https://user-images.githubusercontent.com/43666923/205605577-c24ec883-c54e-4abd-8b0e-889ca2161ee0.png)

After this you will se that the error in the controller is gone and the function can be found. Now the next step is that we have an error in the service.  We will almost do the same thing as before but now in the repository and repository interface. This will be a bit more complicated as to we will need to delete everything from the database. So create the functions in the festival repository.

![image](https://user-images.githubusercontent.com/43666923/205606238-7be3491b-a628-4b3a-897e-6997ed192a6b.png)

And now add it to the interface.

![image](https://user-images.githubusercontent.com/43666923/205606421-0f83e6d5-968a-40f1-8637-28f6ab169fcf.png)

This will get rid of the error in the service. No the last thing we need to do is add the logic for deleting the data.

![image](https://user-images.githubusercontent.com/43666923/205612000-af053912-4897-489b-8b55-84893a3dedd9.png)

This will delete all the data from the festivals table in the database. In removed the async and Task<> from all the functions and the interfaces as the delete is not a async function. The function will return true when there is data deleted and false when there is no data deleted.

The functions is not implemented in the backend and we can test is again by starting the application -> executing the functions via the Swagger UI and checking if the database is empty. 

![image](https://user-images.githubusercontent.com/43666923/205612695-2d4a9421-7eb8-4020-90f8-27b80d081687.png) -> 
![image](https://user-images.githubusercontent.com/43666923/205612742-6ac1d165-9582-4a10-8bb9-33fb5a89832b.png)

The database is empty so it worked.

## Testing the feature
We are going to write a test for the service to check if the logic is good. The service does not contain logic so we will test of it return true or false. In the test project we will create a function annotated with the [fact] attribute to tell the code it is a test and add a descriptive function name.

![image](https://user-images.githubusercontent.com/43666923/205613285-f9edc381-bd92-4bd6-8c4d-21ec7a831c36.png)

In the arrange we will setup a mock of the repo that return true and inject it into the service so that when we call the function in the service it wont directly contact our backend. 

![image](https://user-images.githubusercontent.com/43666923/205613813-637b9713-8b1b-49aa-8021-de7ca4ee937c.png)

So next in the act we will fire this function and store the result in a variable.

![image](https://user-images.githubusercontent.com/43666923/205614245-f9d9b2f2-9bfb-4b25-af4d-9ad2f0d51084.png)

Next we will check if the stored variable is as expected. So we will test if it is true as this is what we gave to the mock.

![image](https://user-images.githubusercontent.com/43666923/205616061-7bd22685-a217-4722-a05d-47e6a67028e5.png)

Now we can run the test and check if it has passed.

![image](https://user-images.githubusercontent.com/43666923/205616155-5f6cb77b-ec86-485b-ae1c-795e6fca9257.png)

And it did so we successfully wrote a test. I will also write a test for when it gets false and check if this also passes. 

![image](https://user-images.githubusercontent.com/43666923/205616360-4f83ee3b-cfb5-44b4-89cb-bdaab7792394.png)

And as expected it will return false but the test will pass.

![image](https://user-images.githubusercontent.com/43666923/205616441-7eab7e47-dff7-4301-b10d-320a54b96ea7.png)

## Pushing feature to GitHub
The code part of the feature is done. We will need to push these changes to the GitHub. First add all the changes for being commited.

![image](https://user-images.githubusercontent.com/43666923/205617723-27963e03-21b0-4eb0-b437-c44a803f75b1.png)

Then commit the changes with a descriptive message.

![image](https://user-images.githubusercontent.com/43666923/205617864-c22c52c5-2334-4fd6-9cba-4a749c229a0f.png)

Push these changes with the following command.

![image](https://user-images.githubusercontent.com/43666923/205618790-cbe39be2-d769-4bb8-85cb-c60aa42c8cf5.png)

After this is done the feature will be on its own branch on the repository. We will need to create a pull request on Git hub so go to the repository. And click compare and pull request.

![image](https://user-images.githubusercontent.com/43666923/205619290-56e74371-dc9e-428d-a87b-6ee5e105ed7e.png)

Make sure it will be merged into dev with these buttons.

![image](https://user-images.githubusercontent.com/43666923/205619479-421ed6d7-a2fa-441a-be3b-e11ed3486d43.png)

And click create pull request. 

![image](https://user-images.githubusercontent.com/43666923/205619755-6c38ec23-5885-4984-9598-12eeb6437eb4.png)

Now wait until this pull request is checked by one other person to get it merged into the dev branch. Move the issue on the github board to the in review column.

![image](https://user-images.githubusercontent.com/43666923/205623709-29500078-2efd-40b1-81c4-dc40774deac5.png)

If the feature is merged into main you can close the issue and drag it to the 'done' column.

![image](https://user-images.githubusercontent.com/43666923/205624044-223b2e35-8bc8-4b2e-accb-5a979ce28a38.png)

## GitHub automated workflows
Once the changes are reviewed and merged GitHub will fire some workflows.

![image](https://user-images.githubusercontent.com/43666923/205622253-48e01d45-ea43-4e7f-89f3-0567684f6428.png)

### Build and Test
And one will build and run the test for the project.

![image](https://user-images.githubusercontent.com/43666923/205622352-faf9f813-b2b4-41ef-96f3-7f52690871cb.png)

### SonarCloud Quality Check

One will run a code quality check over the code with the sonar cloud scanner. 

![image](https://user-images.githubusercontent.com/43666923/205622913-5da3042d-593e-440e-a045-bfa06f05f886.png)
->
![image](https://user-images.githubusercontent.com/43666923/205623248-cf86564b-cb0b-42e4-8cac-4f2bdd0095e8.png)

### Push to Docker hub

One will push the latest docker image to the docker hub. 

![image](https://user-images.githubusercontent.com/43666923/205622553-a863a7ac-633f-4d30-9266-55a83d8b6368.png)
->
![image](https://user-images.githubusercontent.com/43666923/205622665-1f05e7ee-93a8-4d65-a6fe-876c1da07b65.png)

### Deploy to Azure
When the dev branch has enough features it is time to merge the development branch into the main branch. The main branch holds the live environment so this branch should not contain any bugs. Once merged it will again fire the same GitHub workflows but this time it will fire a workflow that pushes the docker container to an Azure container registry. 

![image](https://user-images.githubusercontent.com/43666923/205626336-bf204877-ba8b-434f-a5fa-ff2c07afc44d.png)
->
![image](https://user-images.githubusercontent.com/43666923/205625584-93978a21-e07c-44d4-90bf-70779b411760.png)

Then the Azure server will detect those changes and redeploy the new changes to the server. So the code will be live.







