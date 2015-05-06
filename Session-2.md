1. Go to [gitignore.io](https://www.gitignore.io/) to add ignores
  * Type node and grunt
  * Copy the output into your .gitignore file
1. NPM, the node package manager
  * Installing packages globally
  ```bash
  npm install -g [package-name]
  ```
  * Installing packages locally to dependencies
  ```bash
  npm install [package-name] --save
  ```
  * Installing packages locally to devDependencies
  ```bash
  npm install [package-name] --save-dev
  ```
  * Keep your dependencies [up-to-date](https://www.npmjs.com/package/npm-check-updates)
  * flatten your npm dependencies
  ```bash
  npm dedupe
  ```
   * [More information about node_modules](http://nodejs.org/docs/v0.4.1/api/modules.html)

1. Using [grunt-init node](https://github.com/gruntjs/grunt-init-node) to setup [Grunt](http://gruntjs.com/)
  * Install grunt-init
  ```bash
  npm install -g grunt-init
  ```
 * (Windows users need to also install grunt-cli)
  ```bash
  npm install -g grunt-cli
  ```
  * Once grunt-init is installed, place this template in your ~/.grunt-init/ directory. It's recommended that you use git to clone this template into that directory, as follows:
  ```bash
  git clone https://github.com/gruntjs/grunt-init-node.git ~/.grunt-init/node
  ```
  * (Windows users, see [the documentation](http://gruntjs.com/project-scaffolding) for the correct destination directory path)
  ```bash
   git clone https://github.com/gruntjs/grunt-init-node.git %USERPROFILE%\.grunt-init\node
  ```
be careful about %USERPROFILE%, it could go to a different directory. 
  * Run grunt-init for node
  ```bash
  grunt-init node
  ```
  * Answer the questions on the prompt.
  * Install the node modules
  ```bash
  npm install
  ```
  * add the files to git
  ```bash
  git add .
  ```
  * add the files to git
  ```bash
  git commit -m "Committing grunt-init node output."
  ```
1. While you work let grunt watch your changes.
  * Update your Gruntfile.js to check server.js. In the jshint section, add the following:
  ```javascript
  grunt.initConfig({
  // ...more config here
    jshint:
      // ...more config here
      root: {
        src: ['*.js']
      },
      // ...more config here
  ```
  * In the watch section, add the following:
  ```javascript
  grunt.initConfig({
  // ...more config here
    watch:
      // ...more config here
      root: {
        files: '<%= jshint.root.src %>',
        tasks: ['jshint:root', 'nodeunit']
      },
      // ...more config here
  ```
  * In a console type:
  ```bash
  grunt watch
  ```
  * grunt is now watching your code for changes
1. [Hapi.js](http://hapijs.com/)
  * Install hapi.js
  ```bash
  npm install --save hapi
  ```
  * At the top of server.js add a reference to hapi
  ```javascript
  var Hapi = require('hapi');
  ```
  * Remove http
  ```javascript
  var http = require('http');
  ```
  * Replace the following code:
  ```javascript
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
  with:
  ```javascript
  var server = new Hapi.Server();
  ```
  * Select the connection port:
  ```javascript
  if( process.env.PORT ) {
    server.connection({ port: process.env.PORT });
  }
  else {
    server.connection({ port: 1337 });
  }
  ```
  * Add a route:
  ```javascript
  server.route({
      method: 'GET',
      path: '/',
      handler: function (request, reply) {
          reply('Hello, world!');
      }
  });

  server.route({
      method: 'GET',
      path: '/{name}',
      handler: function (request, reply) {
          reply('Hello, ' + encodeURIComponent(request.params.name) + '!');
      }
  });
  ```
  * Start the server:
  ```javascript
  server.start(function () {
    console.log('Server running at:', server.info.uri);
  });
  ```
  * Save the above as server.js
  * Start the server with the command:
  ```bash
  node server.js
  ```
  * Go to http://localhost:1337 in your browser, you will see the text: Hello, world!
  * Go to http://localhost:1337/stimpy, you will see the text: Hello, stimpy!
  * add the files to git
  ```bash
  git add .
  ```
  * add the files to git
  ```bash
  git commit -m "Convert raw http to hapi.js server."
  ```

1. Chill [Winston](https://github.com/winstonjs/winston), logging is covered
  * Install winston:
  ```bash
  npm install winston --save
  ```
  * Install good winston:
  ```bash
  npm install good-winston --save
  ```
  * Install good:
  ```bash
  npm install good --save
  ```
  * add the includes to server.js
  ```javascript
  var GoodWinston = require('good-winston');
  var winston = require('winston');
  ```
  * Add winston logging to hapi, after this line
  ```javascript
  var server = new Hapi.Server();
  ```
  add:
  ```javascript
  server.register({
  register: require('good'),
    options: {
      reporters: [
        new GoodWinston({
          ops: '*',
          request: '*',
          response: '*',
          log: '*',
          error: '*'
        }, winston)
      ]
    }
  }, function(err) {
    if(err) {
      return server.log(['error'],'good load error: ' + err);
    }
  });
  ```
1. Kudu console
  * Go to: http://[your_website].scm.azurewebsites.net
  * Click on the debug console menu item and choose CMD
  * Navigate to the LogFiles directory
  * Navigate to the Application directory
  * Download the latest log file and view the contents