Welcome to the SC4Cleanitol documentation!

SC4 Cleanitol is a modern implementation of the original [BSC Cleanitol](https://www.sc4devotion.com/csxlex/lex_filedesc.php?lotGET=97) program released in 2013. This program provides an easy way to clean your plugins folder of all non SC4 related files making the game quicker to load, can remove out of date and obsolete plugins, and can tell you what dependencies you have and which dependencies you need for a given mod.

![Application Screenshot](https://github.com/noah-severyn/SC4Cleanitol/raw/main/SC4CleanitolWPF/images/concise.png)

This new version is designed to be backwards compatible with old Cleanitol scripts, but nevertheless includes numerous improvements including:
1. Ability to specify TGIs in addition to file names as a dependency. One of the drawbacks of using filenames is if a user renames a file or datpacks their plugins folder the Cleanitol script will report a missing dependency even if that asset might *actually* be there.
1. Ability to specify conditional dependencies - i.e. only report `item A` as a dependency if `item B` is present. This is very useful for mods which may allow the user to choose certain components to install. This way the user will not be prompted for a missing dependency for a component they did not install.
1. Multilingual support. The previous version of this program was available only in English.
1. Cross platform compatibility. The previous version of this program was available to Windows users only

If you are a player trying to run a script, refer to the [Player Instructions](https://github.com/noah-severyn/SC4Cleanitol/wiki/For-Players). If you are a writing a script, refer to the [Creator Instructions](https://github.com/noah-severyn/SC4Cleanitol/wiki/For-Script-Creators).