The `environment.js` file functions as a definition of your local development environment. It is included in the `.gitignore` file so no credentials will be added to the repository. Like Drupal's `settings.php`, please ensure the file is given correct access permissions as it does contain credentials and must be kept secure.

At its most basic, the environment.js file looks like this:
```javascript
module.exports = {
    creds:{
	admin:{
	    username:"admin",
	    password:"password"
        },
        author:{
            username:"author",
            password:"password"
        }
    }
    baseURL:"http://127.0.0.1/isstest"
}
```

The file uses JavaScript objects, which is essentially JSON without the same level of strictness in its validation rules. Within tests, the `environment.js` file will be imported to a local variable which will match the `module.exports` object within the environment file. Each level of the definition hierarchy can be accessed with dot notation from the object root/local variable; so if the local variable is named `Env`, the admin password could be accessed using: `Env.creds.admin.password`. 