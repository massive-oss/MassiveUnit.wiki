The munit build tool makes working with unit tests easier and quicker.

Running munit from the command line
-------------------------

To check that the tool is installed

    haxelib run munit

This should display summary help information for all the commands. We recommend using the inbuilt help for detailed usage and instructions

    haxelib run munit help <command>


Setting up a new project
-------------------------

### 1. Run config

From inside your project directory...


    haxelib run munit config

### 2. Specify your custom test paths

This will configure the current directory for munit. It will prompt you for some basic information such as 

    test src dir (defaults to 'test') : 
    bin dir (defaults to 'bin') : 
    report dir (defaults to 'report') : 
    hxml file (defaults to test.hxml) : 


This command will generate the specified paths (if they don't exist already).

After the command has run, your project directory should look something like this:

    .munit
    bin/
    report/
    test/
    test/ExampleTest.hx
    test/TestMain.hx
    test/TestSuite.hx
    test.hxml


### .munit

This file contains the settings defined through config.  It uses a simple name/value pair string format.

    version=0.2.0.116
    src=test
    bin=bin
    report=report
    hxml=test.hxml

### test.hxml

This is a stub hxml file for building the tests. By default it includes targets for all platforms officially supported by munit.

	# Flash 9+
	-main TestMain
	-cp test
	-lib munit
	-swf9 bin/main_test.swf

	--next

	#Flash 8
	-main TestMain
	-cp test
	-lib munit
	-swf bin/main8_test.swf

	--next

	# JavaScript
	-main TestMain
	-cp test
	-lib munit
	-js bin/main_test.js

	--next

	# Neko
	-main TestMain
	-cp test
	-lib munit
	-neko bin/main_test.n


### TestMain.hx

This is the generated main class for the munit test runner. It includes some specific reporting clients and functionality for running through munit.


### TestSuite.hx

This is a test suite class that is generated each time the 'gen' or 'test' commands are run in munit. It automatically includes all Test classes within the current src directory.

	import massive.munit.TestSuite;
	import ExampleTest;
	/**
	 * Auto generated Test Suite for MassiveUnit.
	 * Refer to munit command line tool for more information (haxelib run munit)
	 */
	class TestSuite extends massive.munit.TestSuite
	{		
		public function new()
		{
			super();
			add(ExampleTest);
		}
	}

### ExampleTest.hx

This is an example test class to use as a template in your project. It includes all common metadata for setup and teardown methods, sync and async tests. See [[Working with Test Classes]] for more information


