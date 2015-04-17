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
1. Using [grunt-init node](https://github.com/gruntjs/grunt-init-node) to setup [Grunt](http://gruntjs.com/)
  * Install grunt-init
  ```bash
  npm install -g grunt-init-node
  ```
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
  git commit -m "Committing grunt-init "node" output."
  ```
1. GitHub project management
  * Fork the project
  * GitHub [Shields](https://github.com/badges/shields)
  * Continuous Integration with [Travis CI](http://docs.travis-ci.com/user/getting-started/)
  * Code coverage with [Coveralls](https://coveralls.io/sign-up)
