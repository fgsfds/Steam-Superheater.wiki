Go to `Editor`, select a game from the drop down menu and press `Add new game` button if you want to add new game...

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/6566efa5-175e-444b-aec0-7307b11c50fd)

...or select existing game from the list on the left and press `Add new fix` button

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/74c5a7e1-0e8d-48d1-a734-0319773d69cb)

This will create a new `Fix`

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/35bd8d68-ba72-4f46-91ab-961fa39793e9)

Now fill the fields on the right:

- Name (required): Name of the fix
- Version (required): If it's a new fix, leave it as 1, if you're updating an existing fix, increment it by 1
- Link to file (required): URL or path to local zip archive of the fix. Note: local files larger than 100Mb can't be uploaded from Superheater, upload them to some file hosting and put a link in the field.
- Unpack archive to: path relative to the game install folder where the archive will be unpacked. If left empty, archive will be unpacked into the game folder. Example: 'bin\win64'
- Variants: list of fix's variants separated by `;`. Fix variant can be selected from a drop down menu while installing the fix. In the archive each variant should be placed in a subfolder with the same name, and only the contents of the selected variant's subfolder will be unpacked when installing the fix. Example: `1920x1080;2560x1080`
- Config file: Path to the configuration file or exe. Example: `scripts\config.ini'
- Files to delete: List of files separated by ; that will be backed up and deleted before the fix is installed. Example: `file.txt;bin\file.exe'
- Files to backup: Same, but original files won't be deleted. Only add files that are not replaced by the fix and the are not in the `Files to delete` field. Files that will be replaced or deleted are backed up automatically.
- Run after install: Path to the file that will be run after the fix is installed. Example: 'install.bat'
- Dependencies: List of fixes that are required for the current fix. Select them from the `Available fixes` list.
- Description: Description of the fix. Lines starting with `http` will be parsed as URLs. Lines starting and ending with `*` will be bold.

Press `Upload fix`

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/c744fa6d-51a1-47df-bf06-3d495857a925)

That's it. After review, your fix will be added to the database.

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/326b54be-079c-408c-96a3-fb463a140727)

