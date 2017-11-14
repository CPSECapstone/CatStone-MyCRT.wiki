# Required Installations
* Python3(Version 3.2)
    * Follow installation instructions for your specific machine
    * Linux: `apt-get install python3.2`
    * Windows: https://www.python.org/downloads/
    * Mac OS X: https://www.python.org/downloads/mac-osx/
        * Alternatively, if you have Homebrew installed, `brew install python3`
* NodeJS
    * Linux:
        * Install npm: `apt-get install npm`
        * To ensure you have the latest version: `npm install -g npm@latest`
    * Windows & Mac: https://nodejs.org/en/download/
* Flask
    * Run the following command:
`pip install flask flask_restful flask_cors flask_jsonpify flask_script flask_migrate`
* Boto3
    * Run the following command: 'pip install boto3'
* On Windows, for both of these installations you will have to set up your path variable to contain the directory for each.
    * Python: C:\Program Files\<python directory>
    * NPM: C:\Program Files\nodejs

# Checking out the Project
1. Checkout the Project from this url `https://github.com/CPSECapstone/CatStone-MyCRT`

# Running the Project - Backend
1. Checkout the Project https://github.com/CPSECapstone/CatStone-MyCRT
1. Go to the mycrt-backend directory
1. Run the command: `python main.py`
1. Open a web browser and navigate to: `localhost:5000/test/api`

# Running the Project - GUI
1. Go to mycrt-gui directory
1. Run the commmand: `npm start`
1. A tab in a web browser will open and the GUI will be displayed.

# Continuous Integration - Travis-CI
* Access through travis-ci.org
* Because the project is in python there are no build scripts necessary for the project.
