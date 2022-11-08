### Clone project and setup local branches
* Open a terminal that is able to use git commands.
* Navigate to the folder you want to project in with `cd {folder/folder}`
* To clone the project use `git clone https://github.com/RenoMuijsenberg/S3-Festival-Planner-Angular.git`
* Create local development branch and track the origin/dev branch `git checkout --track origin/dev`

### Using Git flow

#### Init Git flow
* Open a terminal in the project folder
* Type `git flow init`
* `Branch name for production releases: [main]` (enter)
* `Branch name for "next release" development: [] dev` (type dev and press enter)
* The reset of the prompts press enter to use default value

#### Start working on feature
* Open a terminal in the project folder
* Type `git flow feature start {feature name}`

#### Push to feature branch
* Open a terminal in the project folder
* `git add .`
* `git commit -m"{commit message}"`
* `git push origin {feature branch}`

#### Finish feature
* Open a terminal in the project folder
* `git flow feature publish {feature name}` this will push it to the origin/feature branch on the github.
* Go to this project on github
* Create pull request to merge in DEV

### Read how to start a local development server
[Start developing](https://github.com/RenoMuijsenberg/S3-Festival-Planner-Angular/wiki/Start-developing)