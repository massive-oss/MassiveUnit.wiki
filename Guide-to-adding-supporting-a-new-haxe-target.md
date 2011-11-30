This is a **DRAFT** Document

There are three steps to adding support for a new target

*   Support of target in core unit testing framework codebase
*   Support for target in the MUnit build tool for compiling, running and testing against that target
*   Verifying (or updating) example application to support additional target

Existing target specific logic is handled by inbuilt compilation flags (flash, js, neko). New targets should follow similar conventions

In many cases the existing targets have functionality split between single threaded (js, flash) and multithreaded (neko) implementations for executing tests and pushing output (to console or on screen). 

**NOTE:** The easiest thing is probably to do a search for 'is neko' to highlight target specific branching based on conditional compilation flags 

## Extending Core

#### Test execution

TestRunner.run() may need to be updated to handle the execution thread on command line targets.

    massive.munit.TestRunner.run()

#### Timers

TestRunner also utilises massive.munit.util.Timer for Async tests (see summary below)

The MUnit Timer class is based off haxe.Timer, with better support delay/stamp on neko target.

As each target is handled differently, this will need to be updated.

    massive.munit.util.Timer

#### Reflection

MUnit relies heavily on reflection (Reflect) for identifying and executing tests at runtime. If there are target specific issues with reflection then the following classes may need target specific workarounds:

    massive.munit.TestRunner
    massive.munit.TestClassHelper
    massive.munit.async.AsyncDelegate
    massive.munit.async.AsyncFactory

#### Report Clients

There are a number of default report clients that contain target specific logic for printing output:

    massive.munit.client.PrintClient
    massive.munit.client.RichPrintClient
    massive.munit.client.HTTPClient


The most basic support would require updates to PrintClient.print() and RichPrintClient.print(). As can be seen in the snippet below (from PrintClient) the basic output already has logic for several unsupported targets (php, cpp)

    override public function print(value:Dynamic)
    {
        super.print(value);
        
        #if flash9
            textField.appendText(value);
            textField.scrollV = textField.maxScrollV;
        #elseif flash
            value = untyped flash.Boot.__string_rec(value, "");
            textField.text += value;
            textField.scroll = textField.maxscroll;
        #end
        
        #if (js || flash)
            external.print(value);
        #elseif neko
            neko.Lib.print(value);
        #elseif cpp
            cpp.Lib.print(value);
        #elseif php
            php.Lib.print(value);
        #end
       }





## Extending Tooling

To be completed...

* adding target type
* updating test command
* updating run command



## Updating Example app
