# Introduction:
Git is a version control system that keeps track of the changes you have made to your project and streamlines the development process for both individuals and teams working on software projects and more. Github is a centralized storing and distribution service that uses git. We will be using github for this project due to its popularity and ease of use when starting out. 

## Setup

### New Account
To begin we you will need to create a github account. This account should represent you as a coder and can be your name, or a handle you wish to go by. You can create your account by going [here](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home). 

Next we're going to create a ssh key for your computer so that you can quickly and securely update your project. 

1. Click on the upper right hand drop down menu and select "Settings."
2. Find the option that says "SSH and GPG Keys" and click it.
3. Next open a terminal and type `ssh-keygen` take the defaults except for when it asks for a passphrase. This passphrase will need to be something you remember so choose wisely. Once complete you can continue to the next step.
4. In the same terminal window type `cat .ssh/id_rsa.pub ` this will output a block of text. Highlight the text (but not the command),right click and select copy.
5. Back in github click "New SSH Key" enter a good descriptive name for the key like "Main computer" and paste the key you just copied into the provided "Key" area. 
6. Click Add SSH key and if no errors are encountered you can continue with the lesson.

### Forking 
Forking a project in Github allows you to create a linked copy of another project in such a way that allows you to edit it without affecting the upstream project. It also allows you to pull in changes to the upstream project if improvements have been made that will benefit your fork. 

#### How to Fork 2021-game-development-course

1. Log into github (if you haven't already)
2. In the upper right hand corner of this page you should see a "Fork" button with a number beside it. Click this button.
3. A window will appear to confirm the fork. This will create a duplicate of this project in your own repositories. 

> It is possible that this action will send you to your new forked repository, if it does open a new tab and come back to this lesson to continue. 


#### Rename Your Project

Now that you have the repository forked you need to give it a new name. Do this by going to Settings and changing the "Repository Name". Then click the rename button to make the change.

> Note: Before you leave the settings page, make sure that "issues" is turned on for your project. This will be needed for future steps.

### Update the Readme.md

When you are looking at your repository the readme.md file is displayed for all visitors to your project. Since you have forked the repository you can safely change this to reflect your project. You can edit this file as often as you like, but it will be best to keep it simple at first so that you don't have to edit again until there is a good number of changes from what is given to you by default.


### Projects, and Issues

Projects on github help you to manage your workflow by helping you organize your tasks into issues and can help you stay organized when things become more complex. This may seem silly at first, but as your project grows you will find the tool very helpful. 

1. Start a project by clicking the "Projects" button and then New Project.
2. Name your project Phase1 and give it a description
3. Select "Automated Koban" template.
4  Click "Create Project"

Once the project is created you will be greeted with a page that has several columns. To do,In Progress,Done.
You will create all the actions you feel are necessary to get you to Phase2 of your project in "To do" by adding notes (using the plus sign). These should be very brief summaries of what you are going to accomplish, and if possible broken into easily completed chunks. 

> _examples:Add tree asset,Create level1 map,etc._

Once you have created all your notes you can continue on to the next step.

### Changing Notes to Issues

Before we change the notes into issues lets make a note titled "Game Setup" as every project should start with setting up Godot. 

Once you have created the note click the three dots to the right of the text and select "convert to issue." A dialog box will appear that will allow you to add more information about the task. In general you will want to fill out the body section with as much information as you need to finish the task. For Game Setup add "Change Godot's project settings to match the project" . Then click "Convert to Issue" in the dialog box. You will see your Issues tab change to represent the number of issues you have pending and the item in the "To do" column will change to reflect the change from a note to an Issue. Now drag and drop the issue to "In Progress". 

> Note the number that is given to the issue, this number will be needed when you are dealing with commits later on in the lesson.

Now you are ready to start working.  

Go to the "Code" tab within your project and click the "Code" button. Select "SSH" (if it wasn't already selected) and click the clipboard icon next to the text. This will copy the url. Now open a terminal window on your computer and type `git clone ` then right click and then left click paste. If done correctly it should say something like: 

`git clone git@github.com:bflanagin/Project_Rebirth.git` but with your username and repository. Hit enter to clone the repository to your computer.

> Hint: Most commands from this point forward will assume you are in the directory that was just created on your local machine. After the git command is done use `cd <name of your repository>` to be sure the next steps complete successfully. 

#### Branches

Branches are used to create "safezones" for developers to work on their project without fear of breaking the main repository. We will use branches to break down the issues we create into actionable items, and then use pull requests to merge them into the project once we are done with the changes. 

**Creating a new branch and working in it**

```
git branch game_setup
git checkout game_setup

```
That's it. Once git has done the changes need to the project you can open up Godot and direct it to the repository you have cloned. Once loaded go to Project--> Project Settings and change the name and description of the project to match your needs. Feel free to poke around in the project to get a feel for the folder layout, but try not to make any changes to anything other than the game settings. This will keep the branch clean. 

Once all the changes are made save the project and go back to the terminal that you ran the git commands in.

## Your first commit

Now that you've made some changes lets get them "pushed" to your github project.

In the terminal type the following:

```
git status
git add * 
git commit -m "Closes #1 by adding game settings"
git push

```
At this point git may request you change a few global settings on your machine and then run through the process again. Read the dialog carefully and do as it says. This will ensure your changes make it to your repo.

When successful you can go back to github. If all went well you should see a dialog that informs you of the changes you made in the game_setup branch and that you can create a pull request to merge it. Follow along with the dialogs and merge the changes into main. If there is an option to "delete branch" go ahead and confirm its deletion. Once merged and deleted go back to the terminal one last time and type 

```
git checkout main
git pull

```

I will check in on your fork to make sure things are going as expected. If there is an issue let me know by submitting an issue here on the main repository or contacting me through whatever means are available to you.  


## BUT WAIT!

Sometimes the project you are forking from has an update that will help you in your tasks. (I plan to do this through out the year) When you have completed your tasks go to your github project page and click the button titled "Fetch Upstream" and confirm the fetch and merge. Once it is complete go to your project via the terminal and issue the command `git pull` it will update all the files that have changed without touching the files you have changed. Pretty cool huh?


