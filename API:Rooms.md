### RoomAdd
_authenticated route_

`POST` `.../meetingplugin/api/rooms`

### RoomDelete
_authenticated route_

`DELETE` `.../meetingplugin/api/rooms/<room-id>`

### RoomEdit
_authenticated route_

`PUT` `.../meetingplugin/api/rooms/<room-id>`

### RoomGenerateQRCode
_authenticated route_

`GET` `.../meetingplugin/api/rooms/qr_code/<course-id>/<room-id>`

### RoomGenerateQRCodePublic
_unauthenticated route_

`GET` `.../meetingplugin/api/rooms/qr_code/<course-id>/<room-id>`

### RoomInfo
_authenticated route_, _unauthenticated route_

`GET` `.../meetingplugin/api/rooms/<course-id>/info`

### RoomInvitationLink 
_authenticated route_

`GET` `.../meetingplugin/api/rooms/invitationLink/<course-id>/<room-id>`

### RoomJoin
_authenticated route_

`GET` `.../meetingplugin/api/rooms/join/<course-id>/<room-id>`

### RoomJoinGuest
_authenticated route_

`GET` `.../meetingplugin/api/rooms/join/<course-id>/<room-id>/<guest-name>/guest`

### RoomModeratorInvitationLinkCreate 
_authenticated route_

`GET` `.../meetingplugin/api/rooms/join/<course-id>/<room-id>/<moderator-password>/moderator`

### RoomModeratorInvitationLinkGet 
_authenticated route_

`GET` `.../meetingplugin/api/rooms/inviteModerator/<course-id>/<room-id>`

### RoomRunning
_authenticated route_

`GET` `.../meetingplugin/api/rooms/<course-id>/<room-id>/status`

### RoomShow
_authenticated route_

`GET` `.../meetingplugin/api/rooms/<room-id>`

### RoomsList
_unauthenticated route_

`GET` `.../meetingplugin/api/course/<course-id>/rooms`