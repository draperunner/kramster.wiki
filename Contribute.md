> [Wiki](Home) ▸ **Contribute**

#### Install
1. Make sure you have [Node.js](https://nodejs.org/) and [MongoDB](https://www.mongodb.com/) installed.
2. Clone the repo:  
```git clone git@github.com:draperunner/Kramster.git```
3. Enter project:  
```cd Kramster```
4. Install dependencies:  
```npm install && bower install```
5. Download exams and reports from API:  
```wget http://kramster.it/api/exams -O exams.json && wget http://kramster.it/api/reports -O reports.json```
6. Insert exams and reports into MongoDB database. This will create a database called kramster with the needed collections.  
```mongoimport --jsonArray --db kramster --collection exams --file exams.json && mongoimport --jsonArray --db kramster --collection reports --file reports.json```  
7. Remove the downloaded json files. You don't need them anymore.  
```rm exams.json reports.json```

#### Get started
Kramster uses Grunt for doing a bunch of tasks. The default task concatenates scripts and css-files, and runs a local server that restarts when it detects that some code has changed. Simply run the command `grunt` to start. Open a browser and go to `localhost:8000` to see what's up.

The two other Grunt tasks of importance is `grunt build` and `grunt stage`. The first one concatenates and minifies the files and move them to the `build/` directory. The stage command does the same, but also starts a web server that serves the `build/` directory, so you can check if the minification process broke something.

#### Documentation
You can find code documentation on [http://kramster.it/doc](http://kramster.it/doc). It's a work in progress...

#### Code Style
Kramster follows the [AirBnb style guide](https://github.com/airbnb/javascript) and uses [JSCS](http://jscs.info/) to enforce those rules. Make sure your changes don't break these rules. It's smart to set up your IDE with JSCS for inspection.