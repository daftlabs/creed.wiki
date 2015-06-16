# Overview

All team members should develop, test and stage in identical circumstances. Each computer will have a unique sandbox identical to sandboxes on all the other developers' machines that will allow each of us to work locally on a branch of code. 

We start with VirtualBox. Virtual box is a virtualization software or application that allows a virtual operating system to run on our computers. VirtualBox will let us run a virtual OS without actually creating a real partition and installing a real OS. Daftlabs uses a type of LAMP stack for its virtual OS. This is some combination of Ubuntu Server (L), Apache web server (A), and/or mySQL (M) and/or PHP (P).  

Download VirtualBox here and then install it:

https://www.virtualbox.org/wiki/Downloads

You do not have to configure it. Configuration will be done automagically via Vagrant. 

Vagrant is a provisioning software that creates a virtual server to run on the virtual OS.  We will run Vagrantfile from the command line to install and run a pre-configured server using Vagrant. The file is found under the "vendor" folder for each project on Github. This will create a server that serves the code for the websites we build while we're building or making changes to them. 

Download Vagrant here:

http://www.vagrantup.com/downloads.html

**Don't use apt or any other package managers. They're usually a few versions behind, and cause hard-to-debug errors.**

Install Vagrant. You do not need to configure it. It will be automagically configured when you "vagrant up."

Chef is used to provision (load and configure) virtual software on the virtual machines we provisioned with Vagrant. Install the Chef development kit here:

https://downloads.chef.io/chef-dk/

Install the Chef development kit. 

NOTE: you may need to restart your computer after installing chef.

Then install the Berkshelf plugin for Vagrant:

`vagrant plugin install vagrant-berkshelf`

Detailed instructions are here:

https://github.com/berkshelf/vagrant-berkshelf

Next, install the omnibus plugin for vagrant:

`vagrant plugin install vagrant-omnibus`

More detailed instructions are here:

https://github.com/chef/vagrant-omnibus

Almost ready to vagrant up!


## Step by Step
The following instructions will get you started working on your unique branch of a shared repository on github. You will need to have a github account and an SSH key and password to complete the process. A good tutorial on how to create your ssh key is here:

https://help.github.com/articles/generating-ssh-keys/)


1. Create a code folder in the directory:
	`mkdir code`

2. Go to that directory:
	`cd code`

3. Clone the git repository to that directory:
	`git clone --recursive git@github.com:daftlabs/<project_name>.git `
        This loads the entire branch, including master and development source to your computer. If that doesn't work, try: `git clone git@github.com:daftlabs/<project_name>.git --recursive` 


4. CRITICAL STEP: create your own branch of code off of the development branch to work on.

        4a. `git checkout development`
 
        4b. `git checkout -b name_of_your_new_branch_here `

Name hint: Name your branch something related to the issue you are working on. 

5. Next launch the virtual server:
	`vagrant up`

This will "spin up" a virtual server on your development computer to host the files as you work on them.
Pay attention to any errors you may receive while you vagrant up.

6. Login to the server via ssh:
	`vagrant ssh`

You can tell your terminal session is connected to the virtual machine because you will see a prompt like this:

vagrant@vagrant:~$

7a. Change into the directory on the virtual server that is automatically synced with the branch you created:
	  `cd /var/www/<project_name>`

(Vagrantfile told Vagrant to create the /var/www file on the virtual server.) 

7b. If you are working with a Laravel project, you will need to run:

 `composer dump-autoload` 

to load any of the Laravel packages listed in your project's composer.json file.

Expected response:

 `Generating autoload files`

7c. If you are working with a Laravel project and a mySQL database, you will want to run:

`php artisan migrate` 

to set up your local database.

7d. If there is a grunt file on your project, launch grunt:
	`grunt watch`

The command line will look like this:

`vagrant@vagrant:/var/www/<project_name>$ grunt`

The response will let you know grunt is up and running and you are ready to work:

`Running "exec:lavender" (exec) task`

`Done, without errors.`
`vagrant@vagrant:/var/www/<project_name>$ grunt watch`
`Running "watch" task`
`Waiting...`

Grunt is the application that watches any changes you make in your Lavender code and ultimately compiles those to .html files that are read by the browser. It does all the grunt-work in the background as you edit your files, and automatically recompiles the Lavender code into .html each time you make a change. It will confirm the change in a terminal session connected to the virtual machine with a message like so:

`>> File "views/index.lavender" changed.`

...and then compile the changes into .html like so:

`Running "exec:lavender" (exec) task`

You are then able to refresh your web page served on the virtual server and see the changes in situ. 


### Here are some tips for Vagrant:

You establish communications with the server by using the "vagrant ssh" command. When finished using a server, or if there are problems with its functioning or configuration, you can "vagrant destroy" it. Since its a virtual machine, it is often more efficient to simply destroy and relaunch a new instance if you have a problem.

### In case of Git-astrophe:

Follow step 4 above, and git checkout your own branch to work on. If, however, you screw up and do push to master: 

`git reset HEAD~1`

HEAD is just a pointer to the latest commit. When you do a git reset HEAD~1, you tell Git to move the HEAD pointer back one commit. 

`git push -f`

Usually, git push refuses to update a remote ref that is not an ancestor of the local ref used to overwrite it. This -f or "force" flag disables this check, and can cause the remote repository to lose commits; use it with care.

Finally, if you must code on master, you must wear the blue cowboy hat. 

Until you've survived many rodeos, you have not yet earned the right to wear the blue cowboy hat. 

Make good choices: mamas don't let their babies grow up to be cowboys.

Git checkout your own branch. 