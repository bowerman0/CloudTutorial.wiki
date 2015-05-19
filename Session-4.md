1. Add GitHub [Shields](https://github.com/badges/shields) to your project's README.md
1. Continuous Integration with [Travis CI](http://docs.travis-ci.com/user/getting-started/)
  * Go to your [Travis CI profile](https://travis-ci.org/profile/) page
  * Turn on the build for your project
  * Add the the Travis CI shield to your README.md
  ```
  [![Build Status](https://secure.travis-ci.org/[your user name]/[your project name].png?branch=master)](http://travis-ci.org/[your user name]/[your project name])
  ```
  * Add to git
  ```bash
  git add .
  git commit -m "Add bower to manage front-end dependencies."
  ```
  * push to master
  ```bash
  git push
  ```
  * The Travis CI build should be triggered and your badge should update.
1. Dependency management with [David DM](https://david-dm.org/)
1. Code coverage with [Coveralls](https://coveralls.io/sign-up)