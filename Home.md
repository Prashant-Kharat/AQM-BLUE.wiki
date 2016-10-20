# This is a wiki for Assignment #FP1 
## Weekly Progress
### Week 1 (September 15-21, 2016)
- Start learning how to use VCS: GitHub. 

- Along with Course Instructor we created local repository and push ns-3.25 into repository.

- Successfully installed ns-3.25 on Ubuntu 12.04.

- Synchronized the local repository with remote GitHub repository.  

- I have added Course Instructor as a collaborator.

### Week 2 (September 22-28, 2016)

- With the help of Course Instructor get to know how to rename and delete existing repository. 

- Once again I did everything to create local repository because of some booting issue with my machine.

**Procedure to create git local repository for my project "AQM-BLUE using ns-3.25":**

- Open terminal and type command _**sudo apt-get install git**_ press enter, 
- Type command _**sudo apt-get install mercurial**_ press enter _**cd Desktop**_ press enter _**hg clone http://code.nsnam.org/ns-3.25**_ 
- Open GitHub page enter into project AQM-BLUE copy url type command _**git clone**_ paste copied url (ctrl+shift+v) on desktop new folder is get created with the name AQM-BLUE (local repository) [This local repository is only to store your work do not enter into this and compile ns-3].
- Go to ns-3.25 remove/delete README file to avoid unnecessary confusion between README of GitHub and local repository, goto view and remove .hg folder and .hg files this action removes all unnecessary data as best practice otherwise no problem.
- Then copy all file from ns-3.25 and paste into local repository (AQM-BLUE) then view check .git folder then hide files then close everything (only machine on state). 
- Open terminal type command _**cd Desktop**_ enter _**cd AQM-BLUE**_ press enter type command _**ls**_ press enter type command _**git status**_ lots of red colour files gets appears this means your local repository not tracking changes type command _**git add .**_ press enter type command _**git status**_ press enter now green colour files gets appears means local repository now tracking changes (for tracking specific line change tupe command _**git add**_ paste path instead of .)
- Then for initial commit type command _**git commit -m"initial Commit"**_ press enter then do git status (before and after any update do _**git status**_ do this frequently). 
- Now we are one step ahead then do push by using command _**git push origin master**_ this pushes everything from local repository to your remote repository. and for visa versa from remote to local repository use command _**git pull origin master**_ 

**[Note: Before to start your work make _git full_ and then start working]** 

- I have successfully installed ns-3.25 minimum required package.

**Following is the ns-3.25 installation procedure:**

- Download ns-3.25 and put it on Desktop. 
- Open terminal go to ns-3.25 folder (**_cd Desktop/ns-3.25_**) use **_ls_** command and check waf file (waf is a bulit system almost similar to make file, make is written in shell script and waf written in python i.e. python based built system. 
- Built system used to tied all components together). Type command **_./waf configure--enable-examples --enable-tests_** press enter this enables examples and tests files. 
- Type command **_./waf_** to install minimum required packages to run examples and test cases those are in .cc extension (go to Ubuntu system settings goto systm manager check all core are running. To compile ns-3 programs using suppose two cores type command **_./waf --j=2_** instead of **_./waf_** command). 
- Now to work with examples let's take you want to run red--vs--ared --queueDiscType=RED type command **_./waf --run "red--vs--ared --queueDiscType=RED"_** press enter we will get goodput (queueDisc: queue discipline means AQM) like this to run similar examples use command **_./waf --run ......_** 
- Because of initially only we configured examples their is no need to give full path after run command only name of .cc file is required to type. To run python generated files first up-all we need to install python otherwise install ns-allinone-3.25 package and then run command **_./waf --pyrun examples/tutorial/----.py_** here we need to give full path because only .cc files are configured initially.  

- Today I have applied for private repository on GitHub Education as a Ph.D. student in NITK. 
