# Creating a new Release
In order to create a new release, you need to tag the master branch with 

- release number (please use [semantic versioning](http://semver.org/))
- title 
- description

These are _mandatory_.
 
Upon tag creation, a [travis job](https://travis-ci.org/idealo/logback-redis/) will be launched to verify your release.



