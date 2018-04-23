# Required Installations
NOTE: If you have a Mac, ensure that you have Homebrew installed:    
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

* **Python3 (Version 3.2)**
    * Follow installation instructions for your specific machine
    * Linux: `apt-get install python3.2`
    * Windows: https://www.python.org/downloads/
    * Mac OS X: `brew install python3`
* **NodeJS**
    * Linux:
        * Install npm: `apt-get install npm`
        * To ensure you have the latest version: `npm install -g npm@latest`
    * Windows: https://nodejs.org/en/download/
    * Mac OS X:
        * Install npm and Node: `brew install node`
* **Flask**
    * Run the following command:
`pip install -r requirements.txt` or `pip3 install -r requirements.txt` if you have two different Python major versions.\
* **Material-UI**
    * Run the following command: `npm install material-ui`
* **UI Testing Frameworks**
    * Run the following commands
    * `npm install mocha --save-dev`
    * `npm install chai --save-dev`
    * `npm install sinon --save-dev`
* **PyTest**
    * Run the following command:
`pip install -U pytest`
* On Windows, for both of these installations you will have to set up your path variable to contain the directory for each.
    * Python: C:\Program Files\\\<python directory>
    * NPM: C:\Program Files\nodejs

# Checking out the Project
1. Checkout the Project from this url `https://github.com/CPSECapstone/CatStone-MyCRT`

# Setting up the Database
1. Download and Install MySQL Community Server
1. Login to MySQL using the command line or terminal
1. Create a new database, with a name of your choosing
1. Open the config.py within the mycrt-backend folder and replace the "SQLALCHEMY_DATABASE_URI" variable with your credentials
* Example: 
    * username: root
    * password: pass
    * dbName: catdb
* Equivalent database uri = "mysql+pymysql://root:pass@localhost/catdb"

# Running the Project - Backend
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

# To run tests
1. Navigate to the `mycrt-backend` directory
1. Run the command `pytest`
