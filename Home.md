# Development Environment Setup
## Team: Cream Crusaders


## Mac

### Android Studio
### Express.js and MongoDB Setup
	
* First make sure you have node installed.
* You can download and install it from this page: https://nodejs.org/en/download/
* Next, clone the project from the github repository at: https://github.com/mtriau/CreamCrusadersServices.git
* Navigate to the project root directory and run npm install
* Download and install mongodb from https://www.mongodb.com/download-center/community
* Install mongo compass GUI to manage the mongodb instance at: https://docs.mongodb.com/compass/master/install/
* Using mongo compass create a new mongodb instance and take note of the endpoint that you configure
* In index.js add this line mongoose.connect('mongodb://localhost/{endpoint});
* The endpoint should be whatever you configured it to be. For this project we are using “localhost/handmade”

* Start the server by running “npm run server”
* Backend should be working.

## Windows

### Android
### Download Android Studio

* Download and install Android Studio.
* Clone the project from the github repository.
* Make sure to install Android 28 under Settings.
* Sync gradle scripts.
* Choose an emulator for testing.
* If you have an AMD processor, use an external emulator (Bluestacks or Genymotion).
* Android Studio environment is set up.


### Express.js and MongoDB Setup

* First make sure you have node installed. You can download and install it from this page: https://nodejs.org/en/download/
* Next, clone the project from the github repository.
* Navigate to the project root directory and run npm install
* Download and install mongodb from https://www.mongodb.com/download-center/community
* Install mongo compass GUI to manage the mongodb instance at: https://docs.mongodb.com/compass/master/install/
* Using mongo compass create a new mongodb instance and take note of the endpoint that you configure
* In index.js add this line mongoose.connect('mongodb://localhost/{endpoint});
* The endpoint should be whatever you configured it to be. For this project we are using “localhost/handmade”

* Start the server by running “npm run server”
* Backend should be working.

## Components
### Server Side:

Node.js
Express.js - (install node.js first)
MongoDB	

### Build Environment
* Continuous Integration:
* Travis CI - setting up Travis CI

### Build Scripts:
* npm