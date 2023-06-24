This program was designed with full backwards compatibility for old Cleanitol scripts. While the [old instructions](https://www.sc4devotion.com/forums/index.php?topic=3797.0) for script creation are still valid, there are multiple improvements which allow for more features and flexibility when creating scripts. 

## Creating a Cleanitol Script
The scripts are simple text files composed of one or more rules, with each rule on its own line. There are six types of rules.

### Script Comments
Begin the line with a semicolon `;` to create a script comment. These comments will not be shown to users in the output window and can be useful for personal notes documenting the script.
```
;This is a script comment. This comment will not be visible to users.
```

### User Comments
Begin the line with a right angle bracket `>`. These comments will be shown to the user in the output window. Use these comments for any message you wish to show to the user. *This is a new feature.*
```
>This is a user coment. This comment will be shown to users in the script output window.
```

### User Comment Headings
Begin the line with a right angle bracket and immediately follow with a pound sign `>#`. This will add a line break and heading text to the output window, which can be useful for visually grouping or segmenting the results of different parts of a script. *This is a new feature.*
```
>#This Is A Heading
```

### Removal Rule
Simply list a file name and its file extension for it to be removed. Wildcards are supported through use of asterisks `*`.
```
BSC Flag Pack 1 Test Lot.SC4Lot
*.jpeg
*._Loose*
```
> **Note**
> You cannot specify specific TGIs to remove. This would necessitate opening and modifying DBPF to remove them, which at this time is outside of the scope of this program.

### Dependency Rule
To specify a required dependency, supply a filename and extension. Follow with a semicolon `;` and then the HTTP URL of where to download the file from.
```
JRJ_TC_Aesculus_01a-0x6534284a-0x0f55ca9c-0xb0f8ec8b.SC4Desc; http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
```
You can include a "friendly" name to show in place of the base URL. Add this text between the semicolon and the url.
```
JRJ_TC_Aesculus_01a-0x6534284a-0x0f55ca9c-0xb0f8ec8b.SC4Desc; BSC Props Jeronij Vol 02 Trees http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
```

Instead of using a file name, you can now also specify a TGI set as a required dependency. These follow the same rules as the filename-based dependency rules. *This is a new feature.*
```
0x6534284a 0x0f55ca9c 0xb0f8ec8b;BSC Props Jeronij Vol 02 Trees http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
```

If you specify a TGI dependency, each Type, Group, and Instance number must be prefaced with `0x` and be in hexadecimal format. The separator between the Type, Group, and Instance values is not important. As an example, all of the following are valid:
```
0x6534284a-0x0f55ca9c-0xb0f8ec8b; http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
0x6534284a 0x0f55ca9c 0xb0f8ec8b; http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
0x6534284a, 0x0f55ca9c, 0xb0f8ec8b; http://sc4devotion.com/csxlex/lex_filedesc.php?lotGET=167
```

### Conditional Dependency Rule
In addition to standard dependency rules, you can also specify conditional dependency rules. These rules will trigger only if another file or TGI is present. These rules may be useful for more complex mods that allow users to choose certain components to use or install. With a correctly designed script these will result in a cleaner user experience as the user will not be prompted for missing dependencies for components the user did not install. *This is a new feature.*

To create a conditional dependency, specify two filenames or TGIs, separated by two question marks `??`. The first item will trigger as a dependency only if the second item is present in plugins.
```
jes_AcmeBoilerFactory-0x5ad0e817_0x5283112c_0x30000.SC4Model ?? IRM W2W jes_AcmeBoilerFactory1-0x6534284a-0xbf3fbe81-0xe1278c85_x4.sc4desc; The Acme Boiler Factory https://www.sc4devotion.com/csxlex/lex_filedesc.php?lotGET=66
```
In the above example, the model file is only required if the descriptor file is present in plugins.

TGIs and filenames *can* be intermixed. The following combinations are supported:
| Dependency | Condition | Supported |
| :---: | :---: | :---: |
| Filename | Filename | ✔ |
| Filename | TGI | ✔ |
| TGI | Filename | ✔ |
| TGI | TGI | ✔ |