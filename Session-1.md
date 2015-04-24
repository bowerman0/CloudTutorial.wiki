Create an [Azure website](http://azure.microsoft.com/en-us/documentation/articles/web-sites-nodejs-develop-deploy-mac/)
===============
1. Create a new GitHub repository:
  * In the upper-right corner of any page, click , and then click New repository.
  * In the Owner drop-down, select the account you wish to create the repository on.
  * Type a name for your repository, and an optional description.
  * Choose a public repository.
    * You can choose to to make the repository either public or private. Public repositories are visible to the public, while private repositories are only accessible to you, and people you share them with.
  * Initialize your repository with a README, .gitignore, and a license.
  * _For more detailed information about creating GitHub repositories, see: [Creating a GitHub repository](https://help.github.com/articles/creating-a-new-repository/)_
1. Setup an Azure web site
  * Log in to the [Azure Portal](https://portal.azure.com/).
  * Click the + NEW icon on the bottom left of the portal
  * Click Web + Mobile, then Web app.
  * Enter a value for URL.
  * Select an App Service plan or create a new one. If you create a new plan, select the pricing tier, location, and other options.
  * Click Create.
  * Once the status changes to Running, the portal will automatically open the blade for your web app.
  * Click Deployment. (You may need to scroll to see this part of the blade.)
  * Click Choose Source, then GitHub. Click OK.
  * Authorize access and select the repository name and branch to deploy.
1. Create 'Hello World' server.js
  * In your command terminal, clone the repository:
  ```bash
  git clone https://github.com/[username]/[repository].git
  ```
  * Using a text editor, create a new file named server.js.
  * Add the following as the contents of the server.js file, and then save it:
   ```javascript
   'use strict';
   var http = require('http');
   var port = process.env.PORT || 1337;
   console.log('Starting up - port is:' + port);
   var resCount = 0;
   http.createServer(function(req, res) {
     console.log('Response count:' + ++resCount);
     res.writeHead(200, { 'Content-Type': 'text/plain' });
     res.end('Hello World\n');
     console.log('Sent response to client.');
   }).listen(port);
   ```
  * Open the command-line, and use the following command to start the web app locally:
  ```bash
  node server.js
  ```
  * Open your web browser and navigate to http://localhost:1337. A web page displaying "Hello World" will appear.
  * Add server.js to git.
  ```bash
  git add server.js
  ```
  * Commit the contents locally.
  ```bash
  git commit -m "My first commit."
  ```
  * Push the contents to remote.
  ```bash
  git push
  ```
  * Open your web browser and navigate to http://[your_page_name].azurewebsites.net/. A web page displaying "Hello World" will appear.
1. [IISNode](https://github.com/tjanczuk/iisnode) [settings in YAML](http://tomasz.janczuk.org/2012/05/yaml-configuration-support-in-iisnode.html)
  * Create the iisnode.yml file next to your server.js file:
  ```yml
  loggingEnabled: true
  devErrorsEnabled: true
  ```
  * Commit the changes and push to master:
  ```bash
  git add iisnode.yml
  git commit -m "Add iisnode.yml for debugging."
  git push
  ```
  * Use the Azure Command Line to view the [Log](http://www.hanselman.com/blog/StreamingDiagnosticsTraceLoggingFromTheAzureCommandLinePlusGlimpse.aspx) stream with [Debugging](http://azure.microsoft.com/en-us/documentation/articles/web-sites-nodejs-debug/):
  ```bash
  azure site log tail [sitename]
  ```
  * Do not forget to disable debugging information for production. Reset iisnode.yml to:
  ```yml
  loggingEnabled: false
  devErrorsEnabled: false
  ```

1. About your new toy...
  * [Benefits](http://blogs.msdn.com/b/hanuk/archive/2012/05/05/top-benefits-of-running-node-js-on-windows-azure.aspx) of running Node.js on Azure
