### ConfigAdd
_admin route_

`POST` `.../meetingplugin/api/config`

Fügt eine Einstellung hinzu.

### ConfigDelete
_admin route_

`DELETE` `.../meetingplugin/api/config/<id>`

Löscht eine Einstellung.

### ConfigEdit
_admin route_

`PUT` `.../meetingplugin/api/config/<id>`

Updated eine Einstellung.

### ConfigList
_admin route_

`GET` `.../meetingplugin/api/config/list`

Liefert die vorhandenen Treiber (drivers), die Einstellungen der vorhandenen Treiber (config), sowie allgemeine Einstellungen (general_config).

### ConfigListCourse
_authenticated route_

`GET` `.../meetingplugin/api/course/<course-id>/config`

Liefert die Einstellungen des Meetings-Plugins für eine Veranstaltung.

### ConfigShow
_admin route_

`GET` `.../meetingplugin/api/config/<id>`