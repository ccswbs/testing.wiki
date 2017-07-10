# Introduction
This section of the wiki pertains to any changes made outside of test files. This includes local modules, npm packages, scripts, etc. If you are only writing tests, you shouldn't need this section.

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