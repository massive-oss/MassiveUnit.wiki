### Running swf and js tests in Safari 

There is currently a bug which prevents tests being run in the Safari browser for js, swf and swf9 platforms. The bug seems to relate to the nekotools server injecting header information into the body of html and js files.

### Running tests under Windows 7 (possibly XP too)

When executing the tests using the command line tool on windows, you can occasionally receive the following fatal error:

**Fatal error in gc: Bad stack base in GC_register_my_thread_inner**

This appears to be an issue with a third party library NekoVM is using and is unfortunately beyond our control.

Further information:

* [[http://haxe.1354130.n2.nabble.com/neko-fatal-error-in-gc-td4272564.html]]
* [[http://haxe.1354130.n2.nabble.com/Bad-stack-base-in-GC-register-my-thread-inner-td5623216.html]]

### HTTP POST causes Nekotools server to hang

HTTPClients have been removed by default from the TestMain class due to the Nekotools server hanging after a certain amount of data has been sent to it (aggregated across all targets). This prevents tests being able to report back to the command line in real world sized test suites.

See http://lists.motion-twin.com/pipermail/neko/2011-August/002913.html

To re-enable junit and txt reports add the following line to the test runner instance in TestMain:

    runner.addResultClient(new massive.munit.client.HTTPClient(new massive.munit.client.

We're going to be shifting to use nodejs soon which will avoid this bug.


### haxelib run munit fails to exit with correct error code on OSX

There is a bug in haxelib on osx that prevents exit codes > 0 from being returned by the haxelib process.

See http://code.google.com/p/haxe/issues/detail?id=879 for more details
