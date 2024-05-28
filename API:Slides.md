### DefaultSlideShow
_unauthenticated route_

`GET` `.../meetingplugin/api/defaultSlide/<meeting-id>/<token>`

### FontDelete
_admin route_

`DELETE` `.../meetingplugin/api/defaultSlide/font/<font-type>`

### FontRead
_admin route_

`GET` `.../meetingplugin/api/default_slide/font`

Liefert gesetzte Schriftarten für _regular_, _italic_, _bold_italic_ und _bold_.

### FontUpload
_admin route_

`POST` `.../meetingplugin/api/default_slide/font`

Upload einer Schriftart für _regular_, _italic_, _bold_italic_ oder _bold_.

### SlidesShow
_unauthenticated route_

`GET` `.../meetingplugin/api/slides/<meeting-id>/<slide-id>/<token>`

### TemplateDelete
_admin route_

`DELETE` `.../meetingplugin/api/default_slide/template/<page>/<what>`

Löscht eine Vorlage für eine Folie.

### TemplatePreview
_admin route_

`GET` `.../meetingplugin/api/default_slide/template/preview/<page>`


### TemplateRead
_admin route_

`GET` `.../meetingplugin/api/default_slide/template`

Liefert die Vorlage für eine Folie.

### TemplateSampleDownload
_admin route_

`GET` `.../meetingplugin/api/default_slide/template/sample/<what>`

### TemplateUpload
_admin route_

`POST` `.../meetingplugin/api/default_slide/template`

Hochladen einer Vorlage für eine Folie.