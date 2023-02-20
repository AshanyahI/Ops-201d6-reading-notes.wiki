Ashanyah Israel 2/7/23

WHAT IS GIT?

git is a Version Control System:

A way to control different version of the same code branches : developers can use a different version of the code from the origin code by using a FORK.

Everytime you make a change in your document get tracks all those changes.
you can also create branching timelines in GIT also

Main branch (version that is in production) <-- don't want to change this so:
We make a brach and then we can make some edits
Then the edits can merge the changes into the Revision branch (GIT will manage and highlight and check the changes for you)
after checking the code:
then MERGE the changes into the Production branch (and that revised version replaces the original version)

Every single set of changes/version gets tracked/ recorded


5 GIT commands:

git clone
git status
git add
git commit
git push


2 Parts : 

Remote Repo (GITHUB.COM)
Local Repo (local machine)

clone takes what's already on Github and clones/ copies) it to my local repo

UNSAVED Changes> saved changes> UNTACKED changes= Git is not tracking those changes> Git ADD command = unstaged files (Git recognizes this is change that is important and it prepares it to commit> then COMMIT command (creates what it calls a commit and Git uses it to track commits - with this it allows us to find a moment in time when the code worked. Each commit has a code that is unique to that moment in time and between each commit you can compare how it changed )....All this is still happening on the local machine> how do we get it to GIT HUB?? > then we PUSH it up to the REMOTE which is Github

----------------------

TERMINAL/ Emulator (computers did not have a screen originally text only interface/ an emulation of what we used to use)
box you type code into

SHELL/ especially in Linux 
kernel is the point where there is an interface between the code and hardware that runs the system > the SHELL wraps around the kernel 
the SHELL exposes outward facing communicator that facilitates communication between the KERNAL inside the SHELL

the SHELL IS like the KERNELS personal assistant.
they need to be paired up when your in a graphical environment (GUI=graphical user interface)

~ = short hand for the home directory
$ = short hand for preboot environment

DEMO.......

using the UBUNTU machine
then place the settings:

Create a virtual machine

change to bridged 
after it opens the server:
ubuntu server
no configure / say yes
over write the entire hard drive that was just created
pic a user name
reuse the same easy password that ill use for all my VMs (write my password in the discription section)
X install open server / no SSH keys

move past all - it will start installing the system

> next step !! important !!
once gets to install complete messaqe
let the screen hang out for a bit until its done and it will automatically
start shutting itself down and when it says "remove the media" to reboot then I can "power off the Machine" 

Next>
 REBOOT

it will and present ubuntu login text version
you will be in the shell of a VM (this is not a terminal emulator because you have to have a GUI to have that)

NEXT: open WINDOWS 10 but do it on MC (install VS code on my home computer)
"download VS code"/ choose operating system

open the download in downloads file/ open the .EXE file and accept all the agreements to complete and hit finish

WELCOME TO VS (I think I already have VS CODE INSTALLED)

VS CODE is an IDE (integrate level g?)


to CONNECTZ VS CODE TO OUR VM
 search "remote - ssh"
double click and install / close the market place and the window

go to> VS code command pallet
the PROMT = interface point in an interface command system
we want to use the new extension we address with was "REMOTE" and it will populate all the option
choose: "connect ssh host"
and type in the same command "ssh ashanyah@10.0.025"

choose where we want to save it
C: "drive:"

check to see if the new location is there in the drop down box
it will start to install

-->

open BUILT in TERMINAL in new VS window

apt update (checks for updates in the references in the repos in the code that's already there)
SUDO command (make them do it)

Run::>
SUDO apt update

it will do its thing...

if it needs to install got then run->
RUN::>
sudo apt install git
(if git is already there/installed then it won't do anything)

RUN::> git clone https://github.com/ashanyahi/ops.....

this will "clone down" the repo made titles "CODE CHALLENGE" that was created in Github already

REMOTE: its called origin/main
LOCAL: its called main (might see master also mean main too)

--
command : git add README.md
if we have multiple changes then you : git add .
. (refers to the directory that we are currently in)
.. (refers the directory above the directory we are currently in

git status (shows what's in there)

////

2 ways to do a commit

