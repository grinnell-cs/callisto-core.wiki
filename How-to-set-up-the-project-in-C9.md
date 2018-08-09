# Survivor Support: Cloud9 IDE Setup

## 1. Create Your Workspace
Name: callisto-core
Template: 'Django'
Github clone: git@github.com:grinnell-cs/callisto-core.git


## 2. Installation

Run the commands in all these sections, in order.

### a. System Dependencies (OSX)

- git (preinstalled on c9)
- postgres (comes preinstalled on c9)
- pyenv

Install the following
- pyenv

via

    curl -L https://github.com/pyenv/pyenv-installer/raw/master/bin/pyenv-installer | bash
    
### b. Local Environment Setup
    # If you haven't cloned the repo yet, uncomment the next line
    # git clone git@github.com:grinnell-cs/callisto-core.git 
    cd callisto-core
    export PYTHON_VERSION=`cat runtime.txt | sed -e 's/python-//'`
    pyenv install $PYTHON_VERSION -s -v # this takes a little longer than the other steps
    pyenv local $PYTHON_VERSION
    python -m venv .venv
    source .venv/bin/activate 
    sudo service postgresql start
    make dev-setup
    exec bash -l



## 3. Running

The tests

    make test

The demo app

Before you can launch your demo site through c9, you have to add yourself as an allowed host:

In ~/workspace/survivor-support/callisto_core/utils/settings.py, add
    ALLOWED_HOSTS = ['<workspace-name>-<user-name>.c9users.io']"

To start the website, run the script in ~/workspace/callisto_core/start-website.sh. This runs the following commands:
    sudo service postgresql start
    source ~/workspace/.venv/bin/activate
    python ~/workspace/manage.py runserver 0.0.0.0:8080

Your app will run at `<workspace-name>-<user-name>.c9users.io` where `<workspace-name>` is the name of your workspace and `<user-name>` is your username on c9.



Your local demo application should match the live version present at https://callisto-core.herokuapp.com/

## Note: This has been adapted from the callisto-core/docs/DEVELOPMENT.md file with slight modifications to accommodate working on c9. 
If you encounter errors, referring to the [old repo installation instructions](https://github.com/grinnell-cs/survivor-support/wiki/Set-up-the-project-%28Cloud9%29) might help.
