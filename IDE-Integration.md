# IntelliJ

While direct integration is planned, for now you can run munit via a run configuration which launches an external tool. Here's how.

First, it's assumed you have a Haxe project open in IntelliJ which has already been configured for munit.

1. Select `Run -> Edit Configurations`
1. Select `+` and choose `Haxe Application`
1. Give it a name like `Test JS` and select the module it's to run in.
1. Expand the `Before Launch` section and remove `Make` from the list via the `-` button.

    ![screen shot 2014-11-17 at 9 14 38 am](https://cloud.githubusercontent.com/assets/56844/5063529/8dc417ae-6e3e-11e4-8040-08251253b545.png)
1. Select the `+` button and choose `Run External Tool`.
1. In the External Tools window select the `+` button.
1. Fill in the Edit Tool window as shown below, making sure to insert the path to your haxelib executable and which target(s) you want to test in the Parameters. Also ensure to select/call the group `munit`.

    ![screen shot 2014-11-17 at 9 27 38 am](https://cloud.githubusercontent.com/assets/56844/5063478/4c6fe1cc-6e3c-11e4-8da5-b10a56352cc4.png)
1. You can add entries here for each test target

    ![screen shot 2014-11-17 at 9 37 53 am](https://cloud.githubusercontent.com/assets/56844/5063509/ba50299e-6e3d-11e4-8614-4909f365bfdd.png)
1. Choose the entry you want to execute (e.g. `test js`) and select OK
1. Your Run Configuration should now look something like this

    ![screen shot 2014-11-17 at 9 38 03 am](https://cloud.githubusercontent.com/assets/56844/5063515/f39445c8-6e3d-11e4-9195-5f13fb8f7bc2.png)
1. Select `Apply` and close the window.
1. Finally select the new run configuration and run it.

    ![screen shot 2014-11-17 at 9 38 19 am](https://cloud.githubusercontent.com/assets/56844/5063523/6f114034-6e3e-11e4-914f-dd89a4baebf0.png)

# FlashDevelop

You can run munit as a pre/post build or run command:

    cmd /c haxelib run munit test

It is possible to view the test results inside FlashDevelop:

    cmd /c haxelib run munit test -browser flashdevelop

Note that by default the embedded browser may behave like IE8 so you'll want to [force IE to be the latest version](http://weblog.west-wind.com/posts/2011/May/21/Web-Browser-Control-Specifying-the-IE-Version).


