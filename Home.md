## Contributing? How to get started
### Using Pycharm - VSCode - Terminal?
* Clone repository:
```	
	$ git clone https://github.com/pmutale/inventory_management.git
	$ cd inventory_management
```
* Create a virtual environment 
 `$ virtualenv venv`

* Install requirements 
`$ pip install -r requirements.txt`

* Create a new branch according to issue you are working on 
	`$ git checkout -b { MILESTONE }-{ BRANCH-NAME } e.g. git checkout -b 1-Adding-Bootstrap`

* Set upstream to remote with 
	`$ git push -u origin { NAME OF NEW BRANCH } e.g. git push -u origin 1-Adding-Bootstrap`

* In github - add a milestone, a project and create or add existing tags
* Start CODING

### Database Setup
_Postgres_

* Create a .pgpass file in the format at the root of your PC. ->  `~/.pgpass`

	`hostname:port:database:username:password:commit`

* PSQL into postgres `sudo -u posgres psql`

* Create database _inventory_ with password => inventory

 ```
	CREATE DATABASE _inventory_;
 	CREATE USER _youruser_ WITH ENCRYPTED PASSWORD '_inventory_';
 	GRANT ALL PRIVILEGES ON DATABASE _inventory_ TO _youruser_;
```
* Run migrations with `python manage.py migrate`

* Create a superuser python manage.py createsuperuser --username xxx --email example@example.domain

### Styles setup [ Look and feel ]
_Semantic UI_

* Install **Semantic SCSS** with npm

* At the root of your project run the following commands. If you dont have npm checkout the following guidelines.

* Install _npm_ 
	* on Windows https://blog.teamtreehouse.com/install-node-js-npm-windows
	* on Linux

		```
		  $ sudo apt-get update **|** $brew update
		  $ sudo apt-get install npm nodejs **|** $ brew install npm nodejs
		  $ npm --version # _Should output a version number_
		```

* Getting started:

	* In your etc/hosts file you should create an endpoint for the application. Edit your hosts file and add the 		following.

	`127.0.0.1 mwebaza.localhost`
	* In terminal:
	 `$ npm run watch`
* Start your application on port 7000 { `./manage.py runserver 7000` }  and if watch runs you should be able to access the project on http://inventory.developers.localhost:7070 


***

Live/Development WebPortal: https://i-development.herokuapp.com/

Live/Staging WebPortal: https://i-production.herokuapp.com/
