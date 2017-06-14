# Creating a Test
## Required 
To create a test you will need:
1. A test file named `<feature>.test.js` replace `<feature>` with the feature you are testing
    - If a test file already exists for the feature, you can simply add tests within that file
    - This file must be saved in the `e2e_tests` sub-directory
    - If there is an associated test case (which every test should have), then this test file should mirror the name and location of its feature file. That is, the feature file `test_cases/profiles/pp6.feature` would produce `e2e_tests/profiles/pp6.test.js` as a test file
2. A selectors file named `<page name>.js` replace `<page name>` with the name of the page the file is for
    - Ex: if the path is `/node/add/faq` the name of the file would be `faq.js` and it would be stored in `/pages/node/add/`
    - You will need one of these files for every page you intend to interact with during the test
    - If this file already exists, you can edit the file to ensure the selectors you need are defined
**_Note:_** If you are using any general utilities such as generating a string or a URL, check to see if a function doesn't already exist in the `utils.js` file.  If it does not, add the function in that file so that it can be imported and used in other tests.

## Test Writing Basics
A thorough document outlining the test functions can be found at http://devexpress.github.io/testcafe/documentation/test-api/

The test suite is a node.js project and, as such, allows for all features of the framework such as modularization which we use regularly. Any JavaScript file that contains an export (ie. `module.exports`), can be imported into another file by declaring a constant variable and using the 'require' method with a file or module name.

Node modules installed using the npm package manager should be imported using just a module name:

`const qs = require('querystring');`

Project files should use a relative path to the file:

`const Util = require('./utils.js');`
