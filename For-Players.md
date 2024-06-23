This program works by analyzing the contents of a script (commonly referred to as a Cleanitol file or Cleanitol script). These scripts are text files and may be included with certain mods or dependency packs. These scripts can:
* Search for outdated and obsolete plugin files and give you the option to remove them from your plugins folder,
* Search for non SC4 files like readmes and screenshots and give you the option to remove them from your plugins folder, and
* Search your plugins folder for dependencies and notify you of missing dependencies and where to download them.

This program also includes an updated version of `CleanupList.txt`, which is a nearly comprehensive list of all non SC4 files which may be in your plugins folder. Running this script to find and remove these files from plugins will result in a quicker loading time when playing the game - the fewer files in Plugins the game has to parse the quicker the game will load. Contact me if I am missing any extensions and I will add them to this file for future distributions.

## Using the Program
![Application Screenshot](https://github.com/noah-severyn/SC4Cleanitol/raw/main/SC4CleanitolWPF/images/concise.png)

First, select a script to run, then run the script. The results of the script are shown in the output window. If there are files marked for removal after running the script, pressing the **Move files** button will move the designated files to a new folder located in the Simcity 4 directory adjacent to the Plugins folder in your user directory, i.e. `My Documents\Simcity 4\BSC_Cleanitol\...`. Each time files are moved a new directory will be created here with the date/time the script is run. Also included in each directory is an HTML file summarizing the actions taken and an `undo.bat` file which will copy these files back into their original location in the Plugins folder if executed. To execute the undo script, double click the file.

### Script Execution Options
* **Verbose Output** - Toggle to show the outcome of every rule in the script (verbose is checked), or only the important messages (verbose is unchecked).
* **Update TGI Database** - Scan all files in the plugins folder to create the list of all TGIs present. This can significantly increase the time required to execute the script, so unless you are running a mostly vanilla game with few plugins it is recommended to use this option occasionally - run for the first time at application startup or after many new files are added or removed from Plugins.