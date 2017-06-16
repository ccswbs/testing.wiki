# Overview
Any additional custom functionality built on top of testcafe lives in a local module. Placing the code in a module vs. a standard file allow node to automatically resolve paths, which means we can avoid a mess of relative links when developing tests. At its most basic, a local module contains only three files: a manifest file, `package.json`; a source file, `index.js`; and a test file, `[module_name].ava.js`.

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

# Creating New Local Modules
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


# Modifying Existing Local Modules
There are several steps involved in modifying the code for existing modules:
1. Create test cases for the new functionality to be added by creating empty, named tests. They will fail because they don't make any assertions.
2. Make changes to the code and update tests according to test driven development methodology.
3. Run ALL ava tests included in the module to ensure there is no regression.
4. Increment the package.json version number. It doesn't matter how much it goes up, just that it's higher than it was previously.
5. Run `npm update` in the main project directory. This will copy over any new files so the test suite can properly make use of them.
6. Commit changes to the local_modules and any other files.