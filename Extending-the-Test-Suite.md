# Project Directory Overview
The project root directory should contain only metadata files, which consist of:

| File         | Description                                                                                                                |
|--------------|----------------------------------------------------------------------------------------------------------------------------|
| .babelrc     | Configuration file for Babel, a JavaScript transpiler that allows for the most modern features to work on older platforms. |
| .gitignore   | A Git configuration file that indicates which files to ignore (standard .gitignore).                                      |
| LICENCE      | The copyright licence for the program (GPL).                                                                               |
| README.md    | Contains quickstart and basic usage instructions.                                                                          |
| .example.env | Example of what the .env file should look like.                                                                            |
| package.json | Manifest file for the project, includes aliases for terminal commands, dependencies, and some module configuration.        |

The two important files in this list are the [environment file]() and the [package.json]() file which are detailed on their respective pages.

There will also be a few subdirectories:

| Directory     | Description                                                                                                            |
|---------------|------------------------------------------------------------------------------------------------------------------------|
| e2e_tests     | Contains the end-to-end tests written for use against ccswbs/hjckrrh. Subdirectory structure mirrors 'test_cases'.     |
| local_modules | Contains modules specific to this test suite. Similar to custom modules in Drupal.                                     |
| node_modules  | Essentially the node.js equivalent of Drupal's contrib modules.                                                        |
| test_cases    | Contains Gherkin feature-files outlining tests cases for various features. Subdirectory structure mirrors 'e2e_tests'. |

There are currently three local modules for the test suite:

| Module     | Description                                                                                                                                          |
|------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| ug-util    | A general utility module that mostly contains dummy content generation methods and convenience formatters.                                           |
| ug-actions | Provides common actions taken against the test site's RESTful API such as logging in, creating/deleting nodes, and creating/deleting taxonomy terms. |
| ug-page    | Contains selector files used for targeting page elements in tests |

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