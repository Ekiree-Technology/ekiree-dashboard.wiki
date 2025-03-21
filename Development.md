# Development

## Software Requriments
__Operating System__
Mac OS
Ubuntu 22.04.1 or newer
Nixos 24.05 or newer
Windows 10 or newer, with WSL installed (good luck)

__Development Tools__
Core Tools
- [Nix Package Manger](https://github.com/DeterminateSystems/nix-installer)
- [Windows Sub System for Linux (Only for windows users)](https://mnguyen.io/blog/running-nixos-in-production/)
- [Git: for version control](https://github.com/git-guides/install-git)
- [SOPS: for secret managment](https://github.com/getsops/sops)

Python development tools
- Pyright : python lsp
- mypy: python static typing
- ruff: python formatting and linting
- isort: python formatting

Optional Tools
- [Database Reader](https://tableplus.com/)
- A copy of "Build a Website with Django 3"
- [VS Code](https://code.visualstudio.com/)
- [Neovim](https://neovim.io/)

---

## Learning Environment Set up

### For Windows users only

__Install Virtual Box__
Go to  the the virtual box website (https://www.virtualbox.org/) and download virtual box
Then, go to the Ubuntu website and download a copy of the Ubuntu 20.04 Desktop Image (https://releases.ubuntu.com/20.04/)

Next, install Virtual Box, and use the Ubuntu ISO to create an Ubuntu Virtual environment. 
You will need to allocate at least 8 gigs of Ram, and 100 Gigs of disk space for your VM.

Next, install all of your development tools  onto the Ubuntu VM.

### Kronholm Onboarding
In this step, you will install and configure Django 3.2 and MySQL for development.
This document is called the "Kronholm" on boarding, because it was first written by Bill Kronholm, a professor at Whittier College.
The instructions bellow will get you set up with a Django env that is ready for learning. We will create a new env for actual development work.

With Ubuntu running in your Virtual Box, open a terminal
(ctrl-alt-T) and run the following commands:

sudo apt-get update
sudo apt-get upgrade

sudo apt-get install mysql-server mysql-client
sudo apt-get install libmysqlclient-dev

Note: mac users can  install MySQL with the following command
brew install mysql

You'll be prompted for your password. As you type it, there will be no
indication in the terminal window that you are typing anything, but
that's normal. Here, you are updating the apt repository information
(where information about system packages, program upgrades, etc., are
stored), upgrading all installed programs and packages, and then
installing the mysql server, client, and libmysqlclient-dev package
(which we will need, eventually). Answer Yes (Y) to any prompts that appear.

Dashboard was written with pyton3.7. So we need to install this version of python in order to work with our application.

Run the following commands:

sudo apt install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt install python3.7 python3.7-dev

Once python3.7 is installed, we can start to install Dashboard’s other dependencies. Run the following commands:

python3.7 -m pip install pip
cd ~
mkdir django-tutorial
cd django-tutorial
python3.7 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install Django==2.1

OK, a bit about what all this is. pip is a python package installer. It
makes it easy to install additional libraries for python to use (like
Django).

mkdir is a linux command to create a new directory. cd is a linux
command to change directories. Here are some basic linux commands for
your reference (be extremely careful if you use rm or rmdir as there is
no undo for deleting things this way):
http://www.informit.com/blogs/blog.aspx?uk=The-10-Most-Important-Linux-Commands

So, you navigated to your home directory (with cd ~), created a new
directory called django-tutorial, and then navigated into that directory.

The venv stuff makes a python virtual environment. You can think of this
as a separate installation of python on your machine. These are most
useful when you're working on a bunch of different projects each of
which needs different packages installed, and let's you avoid installing
them system-wide. The source venv/bin/activate tells your system to use
that specific python installation instead of the system-wide one. You
should see that the virtual environment is active because the command
line prompt now starts with (venv). You can get out of the virtual
environment with the command: deactivate

Then you upgrade the pip for your virtual environment, and install
Django to the virtual environment.

At this point, when you run the following command...

python -m django --version

...you should see output like "2.1" meaning you have successfully
installed Django 2.1 to your python virtual environment.

If you have made it through all of this, you can start on the Django 2.1
Tutorial in the “Build a Website with Django 2” book.

Work through that tutorial at your own pace. Remember that each time you
come back to the tutorial, you'll want to activate your virtual
environment before running the server again.

If you get stuck somewhere along the way, or have questions, let me know
and I will try to help.

Cheers,
-Prof. Kronholm
