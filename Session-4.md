1. Add GitHub [Shields](https://github.com/badges/shields) to your project's README.md
  * Continuous Integration with [Travis CI](http://docs.travis-ci.com/user/getting-started/)
  * Go to your [Travis CI profile](https://travis-ci.org/profile/) page
  * Turn on the build for your project
  * Add the the Travis CI shield to your README.md
  ```
  [![Build Status](https://secure.travis-ci.org/[your user name]/[your project name].png?branch=master)](http://travis-ci.org/[your user name]/[your project name])
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add Travis CI badge to README.md."
  ```
  * push to master
  ```bash
  git push
  ```
  * The Travis CI build should be triggered and your badge should update.
1. Dependency management with [David DM](https://david-dm.org/)
  * Add the the David DM shield for your dependencies to your README.md
  ```
   [![dependency Status](https://david-dm.org/[your user name]/[your project name].svg?branch=master)](https://david-dm.org/[your user name]/[your project name])
  ```
  * Add the the David DM shield for your dev dependencies to your README.md
  ```
  [![devDependency Status](https://david-dm.org/[your user name]/[your project name]/dev-status.svg)](https://david-dm.org/[your user name]/[your project name]#info=devDependencies)
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add David DM badges to README.md."
  ```
  * push to master
  ```bash
  git push
  ```
1. Code coverage with [Coveralls](https://coveralls.io/sign-up)
  * Install jscoverage and coveralls (nodeunit should already be isntalled from earlier)
  ```bash
  npm install nodeunit jscoverage coveralls --save-dev
  ```
  * Add a coveralls script to "scripts" in your package.json:
  ```javascript
  "scripts": {
    "test": "nodeunit test",
    "coveralls": "jscoverage lib && YOURPACKAGE_COVERAGE=1 nodeunit --reporter=lcov test | coveralls"
  }
  ```
  * Ensure your app [requires instrumented code](http://www.vapidspace.com/coding/2014/01/31/code-coverage-metrics-with-nodeunit/) when process.env.YOURPACKAGE_COVERAGE variable is defined. In your unit tests, change the includes to check for the instrumented unit tests (replace 'YOUR_MODULE_NAME' with unit test name):
  ```javascript
  module.exports = process.env.YOURPACKAGE_COVERAGE
    ? require('./lib-cov/[YOUR_MODULE_NAME]')
    : require('./lib/[YOUR_MODULE_NAME]')
  ```
  * Run your tests with a command like this:
  ```bash
  npm run coveralls
  ```
  * Add [grunt-coveralls](https://github.com/pimterry/grunt-coveralls)
  ```bash
  npm install grunt-coveralls --save-dev
  ```
  * Add grunt-coveralls to Gruntfile.js:
  ```javascript
  grunt.loadNpmTasks('grunt-coveralls');
  ```
  * Add the coveralls task to your Grunfile.js:
  ```javascript
  grunt.initConfig({
    coveralls: {
      // Options relevant to all targets
      options: {
        // When true, grunt-coveralls will only print a warning rather than
        // an error, to prevent CI builds from failing unnecessarily (e.g. if
        // coveralls.io is down). Optional, defaults to false.
        force: false
      },

      your_target: {
        // LCOV coverage file (can be string, glob or array)
        src: 'coverage-results/extra-results-*.info',
        options: {
          // Any options for just this target
        }
      },
    },
  });
  ```
  * Then run:
  ```bash
  grunt coveralls
  ```
  * or:
  ```bash
  grunt converalls:your_target
  ```
  * Add coveralls to your .travis.yml:
  ```
  after_success:
  - coveralls
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add coveralls support."
  ```
  * push to master
  ```bash
  git push
  ```
  * Add your code coverage badge to README.md:
  ```
  [![Coverage Status](https://coveralls.io/repos/[your user name]/[your project name]/badge.png?branch=master)](https://coveralls.io/r/[your user name]/[your project name]?branch=master)
  ```