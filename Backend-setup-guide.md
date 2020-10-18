This guide should get you up and running with everything you need to work on the backend of the web app. These instructions should be used followed after cloning the repo and make sure that you are in the `backend` directory.

## Installing Python3
To check if you have python3 installed, use `python3 --version` in the command line. If it is installed the command will print the version on your system. Ensure that your python version is Python 3.7.4 or higher. If a version is not printed onto the command line, you need to download python3. IYou can do this by visiting the python [website](https://www.python.org/downloads/windows/) and download python for your appropriate operating system. If you have homebrew installed you can also use `brew install python`. Afterward, ensure that python3 was installed properly by running `python3 --version`.

## Set Up A Virtual Environment
A virtual environment helps keep dependencies that are required by different projects separate. Follow these instructions to setup your virtual env.

**Create a virtual environment:**  
* `python3 -m venv backendEnv` 

**Activate your Virtual Environment:**  
* `source backendEnv/bin/activate`  
* Now whenever you are working on backend code, just activate your backendEnv with this command.

**Deactivate your virtual environment:**  
* `deactivate` 

## Install Dependencies
* Ensure that you've activated your virtual environment
* run `pip3 install -r requirements.txt` after activating your virtual environment

## Run Backend
* `python3 manage.py runserver`
* you'll probably be asked to migrate changes. If so, run `python3 manage.py migrate.py` and afterward try running the backend again with the above command


