# Installation Instructions
1. Install node.js on your machine
2. Clone the repo
3. Run 'npm install' and 'npm install --dev' in the project directory
4. Create an 'environment.js' file using 'environment.example.js' as a guide
    - Replace `"http://127.0.0.1/test"` under `baseURL` with the URL you will be testing
    - Replace `"admin"` under `username` with the username for the site you are testing
    - Replace `"password"` under `password` with the password for the site you are testing
    - **_Note:_** Your credentials and URL should be in quotes
    - **_Note:_** You must add `http://` or 'https://` in the baseURL or TestCafe will not work 

# Running a Test
1. Type the command `testcafe <browser> <testfile>` while in the project directory
    - Replace `<browser>` with the name of the browser being used
    - Replace `<testfile>` with the name of the test file you would like to execute
    - The browser argument can take multiple browsers as a comma separated list with no spaces ex: `chrome,firefox,opera`
    - Wildcard matching is permitted, running `*.test.js` would run all the tests