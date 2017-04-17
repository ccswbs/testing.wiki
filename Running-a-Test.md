1. Type the command `testcafe <browser> <testfile>` while in the project directory
    - Replace `<browser>` with the name of the browser being used
    - Replace `<testfile>` with the name of the test file you would like to execute
    - The browser argument can take multiple browsers as a comma separated list with no spaces ex: `chrome,firefox,opera`
    - Wildcard matching is permitted, running `*.test.js` would run all the tests

_**Note:**_ If you are running the test on windows, you must add `npm run` before the command, your command should now look like `npm run testcafe <browser> <testfile>` Alternatively, you can try installing testcafe globally as well as locally by running ```npm install -g testcafe" which should allow you to run the ```testcafe <browser> <testfile>``` command.