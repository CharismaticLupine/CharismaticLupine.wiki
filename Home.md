Welcome to the CharismaticLupine wiki!

**We Are:** a group of charismatics lupins.


## Database Setup
To build the database:

* install and run [PostgreSQL](http://postgresapp.com/).  *we recommend the postgres App over the homebrew instillation*
  * to initialize the database, navigate to the repo and run `./init.sh`.
  * to drop and rebuild the database, run `./reInit.sh`.
* run `node app/server` to start the server.

## Populate the Database with Sample Data
* run server with `nodemon server/server.js
* in a new tab, run `./loadSampleData.sh`
