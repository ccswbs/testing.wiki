# Minimum Dependencies
- Node 8.2.1
- npm 5.3.0 (should install with Node.js)
- Testcafe 0.16.2

# Installation Instructions
1. Install [node.js](https://nodejs.org/en/) on your machine.
2. Clone the repo
3. Go to your project directory and delete package-lock.json
4. Run `npm install` and `npm install --only=dev` in the project directory (note that this step will have to be repeated any time the `package.json` file changes, so if you're running into a 'module not found' error after pulling the latest changes, this may be your solution)
5. Create an 'environment.js' file using 'environment.example.js' as a guide
    - Replace `"http://127.0.0.1/test"` under `baseURL` with the URL you will be testing
    - Replace `"admin"` under `username` with the username for the site you are testing
    - Replace `"password"` under `password` with the password for the site you are testing
    - **_Note:_** Your credentials and URL should be in quotes
    - **_Note:_** You must add `http://` or 'https://` in the baseURL or TestCafe will not work 

