1. Bower, the web package manager
  * Note:
    1. The difference between [Bower and npm](http://stackoverflow.com/questions/18641899/what-is-the-difference-between-bower-and-npm)
    1. [Why](http://maxogden.com/nested-dependencies.html) node_modules works the way it does
  * To [install Bower](http://bower.io/#install-bower), run the command:
  ```bash
  npm install -g bower
  ```
  * In your project, [initialize](http://bower.io/docs/creating-packages/#bowerjson) bower.json:
  ```bash
  bower init
  ```
  * Interactively generate bower.json
    1. Enter values as prompted.
    1. Select [node](http://stackoverflow.com/a/22683614/4812717) for module type.
  * Add Bower to [.gitignore](https://www.gitignore.io/)
  * Add to git
  ```bash
  git add .
  git commit -m "Add bower to manage front-end dependencies."
  ```
  * Add a hapi route to the bower_components:
  ```javascript
  server.route({
    method : "GET",
    path : '/assets/{param*}',
    handler : {
      directory : {
        path : this.basePath + '/bower_components',
    listing : true
      }
    }
  });
  ```
1. Update Kudu [deployment](http://www.cptloadtest.com/2013/12/03/Git-And-Grunt-Deploy-To-Windows-Azure.aspx) to deploy bower packages
  * Add the deployment script to your project (Note: This will generate bash on Unix and batch on Windows by default. You can use the ``` -t, --scriptType [batch|bash] ``` argument to generate either.)
  ```bash
  azure site deploymentscript –-node  
  ```
  * Add the following snippet to deploy.sh after the npm packages are installed.
  ```bash
  # 4. Install bower packages  
  if [ -e "$DEPLOYMENT_SOURCE/bower.json" ]; then  
    eval $NPM_CMD install bower  
    exitWithMessageOnError "installing bower failed"  
    ./node_modules/.bin/bower install  
    exitWithMessageOnError "bower failed"  
  fi  
  ```
  * TODO: Add batch equivalent here:
  ```batch
  ```
1. Bootstrap
1. JQuery
  * User Bower to install JQuery. In your project directory, run:
  ```bash
  bower install jquery --save
  ```
  * Use Bower to install bootstrap. In your project directory, run:
  ```bash
  bower install bootstap --save
  ```
1. Update main page to use Bootstrap template