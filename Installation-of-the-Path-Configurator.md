This tutorial shows how you can install and use the Path Configurator with a Heroku deployment.
To start you need some prerequisites.

### Prerequisites:
* NPM, NodeJS, Github installed
* Verified Heroku Account (Verification needed for mLab MongoDB)
* Local installation of MongoDB (not mandatory, used for imports)


### Setting up the Github Repository
Clone the [Github Repository](https://github.com/zhaw-gautsste/path-configurator) and save it locally.
Execute the following commands in the command line: `git init`, `git add .`
The `git:remote` will be set in the following section.


### Setting up Heroku
Now execute the batch file `cmd_create_heroku.cmd`. This batch file executes a few commands automatically and sets up a new Heroku App, setting the environement variables and pushes and installs it on Heroku.

You can run the commands by yourself if the batch file is not working or you don't feel confident running it. Please make sure you have created a Heroku account first and verified it. Without a verified account you can not use the `MongoLab`.

**Following commands are needed. You have to replace the variables between the `< >`.**
* `heroku login`
* `heroku create --region eu -a <appname>`
* `heroku git:remote -a <appname>`
* `heroku config:set NPM_CONFIG_PRODUCTION=false`
* `heroku config:set NPM_MODULES_CACHE=true`
* `heroku config:set NODE_ENV=production`
* `heroku addons:create mongolab:sandbox`
* `heroku config:get MONGODB_URI`
* Set the mongoDB application name in the environment file
![Instruction for creating env-files](https://user-images.githubusercontent.com/25324188/57986970-dc791680-7a7b-11e9-91d0-ac9b40b3b872.png)
* `git add src/environments/environment.ts`
* `git commit -m "deploy to heroku <appname>"`
* `git push heroku master`
* Wait for the installation to finish.
* `heroku open`


### Import static data into the mLab MongoDB
If you want to use the static data for colors and icons, you have to import them first. For this you need to have a local MongoDB installation. Please follow the [MongoDB Installation Tutorial](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows).
You can still use the App on Heroku only without the color and icon data.

Execute the batch file `cmd_import_all_collections.cmd`.

**Alternatively you can run the following commands:**
* `mongoimport -h <URI_MLAB> -d <URI_DB> -c colors -u <URI_USER> -p <URI_PW> --file data_import_files\colors.json`
* `mongoimport -h <URI_MLAB> -d <URI_DB>  -c icons -u <URI_USER> -p <URI_PW> --file data_import_files\icons.json`

You should now be ready to use the Path-Configurator directly over Heroku.


### Local installation
You already have the cloned git repository. You should run the following commands to install and build the application:
* `npm install`
* If not all dependencies could have been installed, run `npm audit` and check what the problem is. With `npm audit fix` you can force an update of the vulnerable dependencies.
* `npm build` (this command compiles and builds the JavaScript files into the `/dist` Folder.
* `npm run dev` (this commands starts the local version with a development server)

The local frontend is running on `http://localhost:4200/`. The backend is running on `http://localhost:8080/`.

Happy configurating!