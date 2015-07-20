# Introduction
Welcome to the copir wiki! On this page a use case has been described where copir can be useful. Step by Step instructions have also been provided to guide the users for using the application. This application is essentially a file copier, it takes a list of files to be copied as input. Profiles can be created which persists, and allows users to store sources and destinations.

# Use Case
At Trendin, svn is used without branching feature and hence we have multiple code repositories viz. development, testing and production. Once a module has been worked upon, (depending on the size of the module) multiple files need to be changed and to move this updated module to, say from dev to testing or testing to prod, developer has to manually navigate to individual folder, copy the file and then again navigate to the same folder but in the target repository and paste there. This process takes too long, is irritating and error prone! Copir is a semi automation tool which takes care of your file copy, all you need to do is provide the list of changed files, which is readily available from SVN log or SVN Update!

#Using Copir
## Creating profiles
The first thing that needs to be done is to create atleast one profile. A profile is a named storage for a source and a destination path of repositories. For example, you are working on ProjectA and there are three branches i.e dev, test and prod. You need to create a profile say, with name ProjectA - dev to test and give path to development folder as source and path to test as destination. Here is the screen shot showing how to create new profile:
![Profile creation](http://i.imgur.com/sS9xPy5.png)

##Getting file list
The user must provide a list of files to be copied from source repo to destination repo. This file list can be obtained using Tortoise svn. There are two ways of getting this file list. 

1. Obtain file list while taking svn update
Navigate to your source repo, take update using the context menu as shown:

![svn update context](http://i.imgur.com/knvwaYW.png)  

And copy all the rows from the svn update window:

![svn Update](http://i.imgur.com/DEkw7Ce.png)

2.Use SVN log to get the file list:

you might want to get the file list using the svn log as well, here is the context menu:

![SVN log context](http://i.imgur.com/L5WBwOG.png)