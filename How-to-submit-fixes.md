Go to `Editor`, press `Update list`, select a game from the drop down menu and press `+` button if you want to add new game...

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/55154223-251d-4839-9298-68ca1ddc742a)

...or select existing game from the list on the left and press `Add new fix` button

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/af00d0ad-d0c7-48b7-89ce-2bc7fe32520a)

This will create a new `Fix`

Now fill the fields on the right:

- Name (required): Name of the fix
- Version (required): If it's a new fix, leave it as 1, if you're updating an existing fix, increment it by 1
- Link to file (required): URL or path to local zip archive of the fix. Note: local files larger than 1Gb can't be uploaded from Superheater, upload them to some file hosting and put a link in the field.
  - Install folder: path relative to the game install folder where the archive will be unpacked. If left empty, archive will be unpacked into the game folder. Example: 'bin\win64'
- Variants: list of fix's variants separated by `;`. Fix variant can be selected from a drop down menu while installing the fix. In the archive each variant should be placed in a subfolder with the same name, and only the contents of the selected variant's subfolder will be unpacked when installing the fix. Example: `1920x1080;2560x1080`
- Config: Path to the fix's configuration file or exe. Example: `scripts\config.ini'
- Files to delete: List of files separated by `;` that will be backed up and deleted before the fix is installed. Example: `file.txt;bin\file.exe'
- Files to backup: Same, but original files won't be deleted. Only add files that are not replaced by the fix and the are not in the `Files to delete` field. Files that will be replaced or deleted are backed up automatically.
- Run after install: Path to the file that will be run after the fix is installed. Example: 'install.bat'
- Shared fix: fix that will be installed along with this fix
  - Install folder: same as the other install folder, but for shared fix
- DLL overrides: Linux only. List of dlls separated by `;` that will be added to Wine DLL overrides.
- Noted: developer notes. Only visible in the edtior.
- Dependencies: List of fixes that are required for the current fix. Select them from the `Available fixes` list.
- Description: Description of the fix. Lines starting with `http` will be parsed as URLs. Lines starting and ending with `*` will be bold.

Press `Test fix...`

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/008a0d6d-b41a-47c1-8ddb-184f6785b967)

This will open the main tab with the new fix where you'll be able to test it

Press `Upload fix`

![image](https://github.com/fgsfds/Steam-Superheater/assets/4870330/424ad8a3-e94c-4af0-9441-c6d0105f37fa)

That's it. After review, your fix will be added to the database.

