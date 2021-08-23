# Introduction:
Git is a version control system that keeps track of the changes you have made to your project and streamlines the development process for both individuals and teams working on software projects and more. Github is a centralized storing and distribution service that uses git. We will be using github for this project due to its popularity and ease of use when starting out. 

## Setup

### New Account
To begin we you will need to create a github account. This account should represent you as a coder and can be your name, or a handle you wish to go by. You can create your account by going [here](https://github.com/signup?ref_cta=Sign+up&ref_loc=header+logged+out&ref_page=%2F&source=header-home). 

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

Before we change the all your notes into issues lets make a note titled "Game Setup" as every project should start with setting up Godot. 

Once you have created the note click the three dots to the right of the text and select "convert to issue." A dialog box will appear that will allow you to add more information about the task. In general you will want to fill out the body section with as much information as you need to finish the task for Game Setup add "Change Godot's project settings to match the project" . Then click "Convert to Issue" in the dialog box. You will see your Issues tab change to represent the number of issues you have pending and the item in the "To do" column will change to reflect the change from a note to an Issue. Now drag and drop the issue to "In Progress".

Now you are ready to start working.  

Go to the "Code" tab within your project and click the "Code" button. Select "SSH" (if it wasn't already selected) and click the clipboard icon next to the text. This will copy the url. Now open a terminal window on your computer and type `git clone ` then right click and then left click paste. If done correctly it should say something like: 

`git clone git@github.com:bflanagin/Project_Rebirth.git` but with your username and repository. Hit enter to clone the repository to your computer.



