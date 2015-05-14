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
  * Add a hapi route to the bower_components in server.js:
  ```javascript
  server.route({
    method : "GET",
    path : '/assets/{param*}',
    handler : {
      directory : {
        path : 'bower_components',
    listing : true
      }
    }
  });
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add hapi route to bower packages."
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
  * Add to git
  ```bash
  git add .
  git commit -m "Update kudu deployment to use bower."
  ```
1. NOTE: if you are inside the Elekta network the git port (9418) is blocked. You will need to run the following command:
```bash
git config --global url."https://".insteadOf git://
```
1. JQuery
  * User Bower to install JQuery. In your project directory, run:
  ```bash
  bower install jquery --save
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add jquery to bower dependencies."
  ```
1. Bootstrap
  * Use Bower to install bootstrap. In your project directory, run:
  ```bash
  bower install bootstrap --save
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add bootstrap to bower dependencies."
  ```
1. Update main page to use Bootstrap template
  * Create a public directory with index.html
  ```bash
  mkdir public
  cd public
  touch index.html
  ```
  * Edit index.html
  ```html
  <html>
    <head>
      <title>Sample "Hello, World" Application</title>
    </head>
    <body bgcolor=white>
      <table border="0" cellpadding="10">
        <tr>
          <td>
            <h1>Sample "Hello, World" Application</h1>
          </td>
        </tr>
      </table>
      <p>This is the home page for the HelloWorld Web application. </p>
      <p>To prove that they work, you can execute either of the following links:
    </body>
  </html>
  ```
  * Add a hapi route to your public directory:
  ```javascript
  server.route({
    method : "GET",
    path : '/{param*}',
    handler : {
      directory : {
        path : 'public',
    listing : true
      }
    }
  });
  ```
  * Add to git 
  ```bash
  git add .
  git commit -m "Create static assets."
  ```
  * Push to github
  ```bash
  git push
  ```
  * Experiment with [bootstrap themes](http://startbootstrap.com/template-categories/all/)
  * Use Bower to [install](http://bower.io/docs/api/#install) your theme.