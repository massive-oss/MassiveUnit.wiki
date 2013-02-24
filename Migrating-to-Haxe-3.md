Hi everyone,

For those trying to run munit tests on the Haxe 3 RC, we have some haxe-3 compatible release candidates for munit and mcover and mlib. You will need all three installed for the munit tool chain to work correctly.


Tagged releases:

    https://github.com/massiveinteractive/MassiveLib/archive/2.0.0-rc.1.zip
    https://github.com/massiveinteractive/MassiveUnit/archive/2.0.0-rc.1.zip
    https://github.com/massiveinteractive/MassiveCover/archive/2.0.0-rc.1.zip

Or from source:

    https://github.com/massiveinteractive/MassiveLib/tree/feature/haxe-3
    https://github.com/massiveinteractive/MassiveUnit/tree/feature/haxe-3
    https://github.com/massiveinteractive/MassiveCover/tree/feature/haxe-3


Please note – these release candidates are currently Haxe 3 only (we will maintain the existing haxe 2.x in separate branches  going forward). We've deliberately bumped all the major versions to 2.0 to avoid conflict with early Haxe 2 releases - so don't get excited looking for any additional features hidden in these releases :)

Please report any issues, or help patch the source – there are dedicated haxe-3 branches for all three on github


### Migration tips

- remove `import js.Dom` from generated TestMain

