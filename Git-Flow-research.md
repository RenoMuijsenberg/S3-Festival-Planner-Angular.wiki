# Git Flow research

## Motivation
This document contains a research that I needed to do for my school project, I chose for my research to be about Git flow because in school and in the work world git gets used by almost everyone. It is almost a requirement to know about different Git strategy's because it could be a required skill for applying to a job.

## Main question
* How do you use Git flow in a project

## Sub questions
* What is Git flow
* What are other git strategy's
* What are the disadvantages of those strategy's
* How does Git flow work in a groups project

## What is Git flow
Git flow is the oldest strategy for managing code with git. It makes it so that the code is easier to manage. It gets used a lot by open source project to monitor the code other people add to the repository.

### Branches
In this strategy you have two main branches the main and the development branch. Then you have some smaller branches that also get used like: feature, release and hotfix.

#### Main
The main branch is used for a stable release on this branch it is not allowed to have bugs or errors. In most cases when you push to the main branch the code gets deployed to a live server automatically.

#### Development
The development branch is for adding feature to one another. When dev branch is at a stable point a release branch gets made with a release number and then it gets merged for release in main.

#### Feature
A feature branch is a branch where you add new features. It gets made from the development branch and merged back into it.

#### Release
The release branch is used for when your code is on the point of going to the live server. On this branch everything gets made ready for deployment. After everything is done it gets merged into main.

#### Hotfix
The hotfix is a branch that gets used to fix urgent problems. This branch gets made from main and it is directly merged back into is.

Source(s): https://rewind.com/blog/git-branching-strategies-explained/, https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow, https://nvie.com/posts/a-successful-git-branching-model/

## What are other git strategy's

### GitHub flow
GitHub flow is an easier version of Git flow and it is made with deployment as main thought. This strategy gets used by GitHub itself to develop their site. This strategy is easy to understand and often gets used in smaller project teams.

#### Branches
With GitHub flow you only have two branches a main and a feature branch.

##### Main
The main branch is used as stable release this branch should be able to deploy directly to a live server.

##### Feature
When this branch is made it gets a descriptive name to show what is made on this branch. This branch gets made from main and is merged directly back into main with a pull request.

### Gitlab Flow
GitLab flow is the latest in the branching strategy's. It is made with the main tough being correcting the flaws from the other branching strategy's. This does not per definition make it any better. Gitlab flow tries to tone down the complexity from git flow and increase the functionality of Gitlab flow.

#### Branches
With this strategy you have three branches. The production , the main and the feature branches.

##### Production
The production branch gets used as live branch. This cant contain any bugs or errors because it gets deployed to the live server directly.

##### Main
The main branch or in other methods the development branch gets used to add all feature together and everything gets made ready for production on this branch.

##### Feature
On this branch get made and are merged back into main.

Source(s): https://rewind.com/blog/git-branching-strategies-explained/, https://www.flagship.io/git-branching-strategies/

## What are the disadvantages of those strategy's

### Disadvantages of Git flow
A disadvantage from this is that when a feature is long on its own branch it could cause a lot of merge conflicts because things are already pushed to the dev from when you last pulled. It also is not the best for continuous integration.

### Disadvantages of GitHub flow
When there are a lot of feature being made at the same time, it could happen that the pull request are quickly unmanageable this could cause merged conflict in the main branch. When all the pull request are accepted each pull request fire a deployment to the live server which could be slow and lead to missing deadlines.

### Disadvantages of Gitlab flow
This is a very flexible method where it could be a bit different for every project. That is why it is a must to always have a documentation of how to use this method exactly within your team. There are some optional branches that get used in this strategy but this is up to a team to decide and it could increase complexity.

## How does Git flow work in a groups project

## How do you use Git flow in a project

## Conclusion