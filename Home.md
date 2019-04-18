# Development Environment Setup
## Team: Cream Crusaders

## Windows

### Android
### Download Android Studio

* Download and install Android Studio.
* Clone the project from the Github repository: https://github.com/zacharynoel/Capstone
* Make sure to install Android 28 under Settings.
* Sync gradle scripts.
* Choose an emulator for testing.
* If you have an AMD processor, use an external emulator (Bluestacks or Genymotion).
* Android Studio environment is set up.

### MySQL Database Setup

* Download MySQL Community: https://dev.mysql.com/downloads/mysql/
* During installation, select to start MySQL on startup.
* Ensure that your root username is "root" and root password is "root".
* Within the root user, create a database called "handmade".
* Download our services repository: https://github.com/mtriau/CreamCrusaders-Services
* Within the services repository is a dumpfile, use this for the required database tables.
* Run HandmadeApiApplication.java from the services repository. Keep this running while testing the application on Android Studio.
* Check under services.msc that MySQL #.# is currently running (#.# for the installed version number)
* If MySQL server is running under services, HandmadeApiApplication.java is running, and the tables are setup, the MySQL backend setup is complete. Run the app in android studio to begin testing.

### Build Environment
* Continuous Integration:
* Travis CI - setting up Travis CI

### Build Scripts:
* gradle