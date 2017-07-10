# Local Modules
All custom functionality is added via local modules to leverage node's organizational methods. This allows us to include pieces of functionality from anywhere without having to worry about relative file paths. Additionally, with local modules, their separation keeps the project neater along with making tests and scripts more manageable.

## package.json
Most of the time, this file will not need to be edited manually. The fields should be mostly self-explanatory but the sections detailed below have special considerations.

**scripts:** Lines in this section define short bash scripts that may be invoked using `npm run [script]`. The key is the name of the script that will be called from the terminal while the value is the actual instructions to execute. For instance, the line `"convert":"node convert.js"` may be invoked using `npm run convert` and is the same as typing `node convert.js` into the terminal.

**dependencies:** These are a list of modules used in the project. These will rarely have to be edited manually, a practice that should be avoided if at all possible. Adding the `--save` flag to `npm install [module]` and `npm remove [module]` when adding or removing a module will keep the manifest up to date automatically.

**devDependencies:** This section is the same as `dependencies` but uses the flag `--save-dev` instead.

**ava:** This is an example of a configuration object. It will vary based on which module is being configured, but likely won't change much once initially set.

## index.js
This file may contain any JavaScript but only variables and functions within the `module.exports` object will be visible when the module is imported. Essentially, evertything is private by default and referencing it from `module.exports` makes it public.

There isn't really anything particularly UoG-specific. The above is just a quick overview, refer to the [node.js documentation]() for more information on module development.

## [module_name].ava.js
This file contains multiple ava tests for the module it belongs to. When developing for the test suite, [test driven development] practices should be employed, and this is where the tests will be stored.

## Creating New Local Modules
A local module has a very simple structure which only requires a few steps to set up. Developing the module should follow test driven development practices:
1. Create a new subdirectory in the local_modules directory, setting its name to that of the module.
2. Run the `npm init` command and follow the instructions provided:
    - The entry point is the name of the source file that will contain the main project code. This is typically 'index.js'.
    - The test command will be `ava [module_name].ava.js`, which points ava to the file that contains the unit tests.
3. Write test cases for the module first, outlining them with empty, named tests. These will fail at first because they are making no assertions yet.
4. Use test-driven development to develop the module
    - If ava is install globally, the --watch flag may be used
5. Run `npm install --save local_modules/[module_name]` to install the module (which just copies the module from local_modules to node_modules and adds a record of it in the package.json file, which is the important part.
7. Don't forget to commit all files including those in the local_modules directory.


## Modifying Existing Local Modules
There are several steps involved in modifying the code for existing modules:
1. Create test cases for the new functionality to be added by creating empty, named tests. They will fail because they don't make any assertions.
2. Make changes to the code and update tests according to test driven development methodology.
3. Run ALL ava tests included in the module to ensure there is no regression.
4. Increment the package.json version number. It doesn't matter how much it goes up, just that it's higher than it was previously.
5. Run `npm update` in the main project directory. This will copy over any new files so the test suite can properly make use of them.
6. Commit changes to the local_modules and any other files.

## UG Custom Modules
There are currently three custom UG modules that were added using the above processes. More may be added as needed.

### UG Utils
Utils are helper function that pertain strictly to the test suite and never interact with the site being tested. This module inclues functions to generate data, perform conversions, or supply enums. The key difference from UG Actions is that utils are strictly internal and are almost always pure functions.

### UG Actions
Unlike utils, actions are helper methods that directly interact with the site being tested. This can occur by calling testcafe methods or making use of  the REST API. This will often be used to create shared method for common tasks and avoid repeating code.

### UG Pages
Pages are used to define webpages on  the test site and make controls easier to reference. This module is mostly used to avoid complicated relative links. Of all the local modules, this one is most likely to be modified as it is so closely tied to writing tests. Unless a test is working with a well-defined, frequently tested page, it is probable that the test writer will have to add selectors for controls on the page they are testing.

# Adding NPM Modules
Any NodeJS module may be installed using the `npm install --save [module_name]` command. This command downloads the module files to a subdirectory within the `node_modules` directory and, if using the `--save` flag, also automatically updates the dependency list in `package.json`. As the `node_modules` directory is included in the `.gitignore` file, modules must be redownloaded using the `npm install` command which functions similarly to `drush make ...` with `package.json` as its source list of modules.

Module files may be present in the `node_modules` directory, but won't be visible to NodeJS unless they are listed in the `package.json` file. Deleting a module's subdirectory from the `node_modules` directory will effectively remove the module, but note that it will be redownloaded the next time the `npm install` command is run. Therefore, the `npm remove --save [module_name]` is the proper way to remove a module as it will also remove its reference from `package.json`

NodeJS does not distinguish between enabled vs. disabled modules, just whether the module files are present. Even when NodeJS is aware of a module, issues in removing a module will only arise when the module is included in the project directly using the `require` method, or indirectly as a dependency of another module. This is another reason the `npm remove` command is useful; it properly tracks dependencies to minimize these errors.

Best practice for NodeJS modules is to only install the module you actually need and allow npm to automatically manage dependencies. For instance, if module_a is a dependency of module_b, one should run `npm install --save module_b` which will add module_b but *not* module_a to the dependencies list in `package.json`, the latter of which should only be added using the same command if it is directly being included somewhere in the project.

Once a module has been added using the `npm install --save [module_name]` command, subsequent `git pull` commands will require `npm install` to be run, which reparses the dependencies list and downloads any new modules it finds.