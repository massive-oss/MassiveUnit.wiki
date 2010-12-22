The munit build tool makes working with unit tests easier and quicker.

### Running munit from the command line

To check that the tool is installed

    haxelib run munit

This should display summary help information for all the commands. We recommend using the inbuilt help for detailed usage and instructions

    haxelib run munit help <command>


### Setting up a new project

**1. Create an empty project directory**

    haxelib run munit config

This will configure the current directory for munit. It will prompt you for some basic information such as 

    test src dir (defaults to 'test') : 
    bin dir (defaults to 'bin') : 
    report dir (defaults to 'report') : 
    hxml file (defaults to test.hxml) : 

After the command has run, your project directory should look something like this:

    .munit
    bin/
    report/
    test/
    test/ExampleTest.hx
    test/TestMain.hx
    test/TestSuite.hx
    test.hxml



