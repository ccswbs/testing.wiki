# Creating a Test
## Required 
To create a test you will need:
1. A test file named `ug_<feature>.test.js` replace `<feature>` with the feature you are testing
    - If a test file already exists for the feature, you can simply add tests within that file
    - This file must be saved in the root testing directory
2. A selectors file named `<page name>.js` replace `<page name>` with the name of the page the file is for
    - Ex: if the path is `/node/add/faq` the name of the file would be `node_add_faq.js`
    - You will need one of these files for every page you intend to interact with during the test
    - If this file already exists, you can edit the file to ensure the selectors you need are defined
    - This file must be saved in the page directory
**_Note:_** If you are using any general utilities such as generating a string or a URL, check to see if a function doesn't already exist in the `utils.js` file.  If it does not, add the function in that file so that it can be imported and used in other tests.

## Test Writing Basics
A thorough document outlining the test abilities can be found at http://devexpress.github.io/testcafe/documentation/test-api/
