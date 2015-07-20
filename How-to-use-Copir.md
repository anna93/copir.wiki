# Introduction
Welcome to the copir wiki! On this page a use case has been described where copir can be useful. Step by Step instructions have also been provided to guide the users for using the application. This application is essentially a file copier, it takes a list of files to be copied as input. Profiles can be created which persists, and allows users to store sources and destinations.

# Use Case
At Trendin, svn is used without branching feature and hence we have multiple code repositories viz. development, testing and production. Once a module has been worked upon, (depending on the size of the module) multiple files need to be changed and to move this updated module to, say from dev to testing or testing to prod, developer has to manually navigate to individual folder, copy the file and then again navigate to the same folder but in the target repository and paste there. This process takes too long, is irritating and error prone! Copir is a semi automation tool which takes care of your file copy, all you need to do is provide the list of changed files, which is readily available from SVN log or SVN Update!

#Using Copir
## Creating profiles
