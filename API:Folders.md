### FolderCreate
_authenticated route_

`POST` `.../meetingplugin/api/folder/new_folder`

Fügt einem Ordner einen Unterordner zu.
Übergeordnete Ordner Id wird als Parameter 'parent_id' übergeben.

### FolderList
_authenticated route_

`GET` `.../meetingplugin/api/folders/<course-id>/<folder-id>`

Liefert Informationen über einen Ordner. 
* folder.name -> Name des Ordners
* folder.subfolders -> Unterordner des Ordners
* folder.files -> Dateien in dem Ordner

### FolderUploadFile
_authenticated route_

`POST` `.../meetingplugin/api/folder/upload_file`

Fügt einem Ordner eine Datei hinzu.
Ordner Id wird als Parameter 'parent_id' übergeben.