Here's what you need to do if you want to contribute to the Arlima project.

1. Install [node and npm](http://nodejs.org)
2. Install [grunt](http://gruntjs.com/) by calling `npm install -g grunt-cli` in your console
3. Install the node modules needed to run the grunt tasks by calling `npm install` in your console, inside the Arlima directory
4. Open up wp-config.php and add `define('ARLIMA_DEV_MODE', true)`. This will make Arlima use the development versions of the javascripts and build the less files in the browser.

Now you can call the grunt tasks for Arlima!

```                               
 current-version  Get current version                                          
        composer  Update composer                                              
  change-version  Bump up the version number, or change version name by adding 
                  --new-version=3.1.0                                          
     validate-js  Check that we're not doing anything wrong in our javascripts 
        build-js  Alias for "validate-js", "current-version", "concat",        
                  "uglify", "change-version" tasks.                            
     create-docs  Create markdown-formatted class documentation in             
                  classes/docs.md                                              
         phpunit  Run phpUnit tests                                            
    localization  Translate .pot-files                                         
 validate-readme  Validate readme.txt                                          
  create-release  Copy source code to release directory                        
         default  Alias for "composer", "phpunit", "validate-js",              
                  "validate-readme", "change-version", "localization",         
                  "create-docs", "less", "concat", "uglify" tasks.
```

### PHPunit
To be able to run the unit tests you must install [phpunit](http://phpunit.de/) and add it to your PATH. It also requires that you have a local installation of WordPress. **Notice!** The tests does not mock WordPress nor the database. The tests will actually create stuff in your WordPress database so you should never run them in a production environment. 

Note that you have to use the flag `--no-globals-backup` if running any of the test cases manually via command line.

### Localization
Translating the pot files requires that you have `msgfmt` installed and added to your PATH.
