Welcome to the UMaine_Hack wiki!

This page is designed to help walk you through the introductory steps to get Python set up on your computer and make sure you have the proper environments running. These instructions are a rough guide and might not work for your computer, we can work through it all together, just be patient, this can be confusing.
If/when you get stuck, google it! There are tons and tons of resources out there to help. If you are still confused, ask around and we can try to help as a team.

1. Download Python here - https://www.anaconda.com/download/
If you don't know the difference between 3.6 and 2.7, download 3.6 for whatever operating system you use

2. Set up an environment (this may take a while to download).
Go to folder where the workenv.yml is located (GitHub folder or other). To do this use the commands `ls` to see the contents of folders, use `pwd` to see your current folder/directory, and use `cd` to change directories i.e. `cd home/library/` or `cd ../` to go up a directory.
Enter the following command and wait for a while:
`conda env create -f=/path/to/workenv.yml`
This will create a common environment that we can all work from. This means we will all have the same libraries in this environment so we can call common commands that will work across all of our computers.
When you finish make sure you have the environment on your computer: `conda env list`

3. Lets play around with GitHub so that we can collaborate.
If you want a more in depth/different form of tutorial, looks here: https://geohackweek.github.io/Introductory/03-git-tutorial/
* 3a. Make a GitHub account if you don't already have one
* 3b. Make repository on your GitHub page, make sure it is public and you initiate it with a ReadMe.
* 3c. Now we want to get the repository onto your computer. To do this, first open up a new terminal window and make a new folder called 'bin' or 'software' or something of that sort in your user profile. Then make a folder called 'GitHub' within that directory. 
* 3d. Go back to your GitHub account and click on the repository you made. Clock on the "Clone or Download" link on the right side of the page and copy the URL that drops down.
* 3e. Go back to that terminal window and make sure you are in the GitHub folder you made earlier and type in 'git clone URL' where URL is the URL you just copied. This now puts that folder onto your local computer.
* 3f. Go to your favorite text editor and make a new text file. Write something in it like "testing add commit push to GitHub" or whatever you want. Save the file and name it something like "test1.txt", save it in your GitHub repository directory on your local machine.
* 3g. Type in the following commands:
* `git add --all` or `git add .` these do the same thing
* `git commit -m "this is my first commit"` the characters between the quotes will be the comment on your changed code, in this case just your text file additions
* `git push` this pushes the changes you just made up to the cloud
* 3h. Do this two more time on your own
* 3i. Try doing this with a friend! See if you can make change in one of their repositories and push them to the cloud, then see if your friend can get those changes using the command, `git pull` look online for help when you get stuck here

4. Consider downloading QGIS if you are a Mac user, if you use PC, download ArcGIS or QGIS (ArcGIS is free at UMaine to all students, email Jonathan Bubier to get a license file)
QGIS download (it looks a little sketchy but it is fine) - http://www.kyngchaos.com/software/qgis

Here is a link to the GeoHackWeek 2017 page with lots of great resources:
https://geohackweek.github.io/ghw2017/