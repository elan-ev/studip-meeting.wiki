The following manual considers that you have the admin/root rights and have access to the Admin > System > Plugins in your Stud.IP instance.
Besides that, you need to be familiar with the Admin settings and how everything works here!

# Installation:
Always install the latest available version from [Stud.IP Plugin Marketplace](https://develop.studip.de/studip/plugins.php/pluginmarket/presenting/details/2040a1115454ba977cc8f99ff2d834d7).
# Enabling the plugin
After the plugin has been successfully installed, admin has to activate the plugin from the plugin list in admin page

# Configure Meetings
Upon a successful installation and activation of the plugin, a new navigation item called "Configure Meetings" is added to the sidebar list.
This consists of multiple views that provide different setting options to manage, such as follows:

## Configuration
In this page you are able to manage the general settings as well as driver specific settings.

### General Settings
This section included those settings that do not depend on the drivers.
![Screenshot 2023-06-21 at 15 30 17](https://github.com/elan-ev/studip-meeting/assets/53179227/c567ebc8-3d71-416c-8840-ae0eacd23851)
#### Feedback support address
This option provides an extra email for the feedback features (report problem) to send to other than global support email set in Stud.IP settings.
#### Feedback senders address:
**Default mail** results in sending the feedback (Report Problem) with an anonymous (system) sender email
**User mail** on the other hand sends that feedback email but with the user email.
#### Do participants have to agree to the privacy text, before joining a meeting with recording feature?
This provides the feature to show an extra Privacy notification to the users when a meeting is being recorded.
#### Use Stud.IP for default slides
As the name suggests, this option is to choose whether _Meetings Default Slides_ mechanism (Stud.IP) should be responsible for the default slides in meetings mostly BBB or the server itself.
NOTE: To [Manage Default Slides](https://github.com/elan-ev/studip-meeting/wiki/Administrators#manage-default-slides), admin must switch to its view by selecting it in the sidebar and continue with managing them there.

### Drivers
Every driver has 2 similar options:
* `Allow this driver to be used` which enables the driver.
* Display name

#### BigBlueButton
BigBlueButton or BBB is the most common driver, and it contains the following options:
![Screenshot 2023-06-21 at 16 17 31](https://github.com/elan-ev/studip-meeting/assets/53179227/0364f80f-6981-4469-b7cd-4a05a9feca76)

##### Generic Options
* Allow standard recordings
* Allow Opencast recordings
* Enable configuration of recordings
* Start recording automatically by default
* Allow automatically upload of materials
* Welcome message
##### Server Options
Using Add Server button or using edit icon in the servers list item's action column opens a dialog to add or edit servers as follows:
![Screenshot 2023-06-21 at 16 20 21](https://github.com/elan-ev/studip-meeting/assets/53179227/e21ad972-80f1-4d4c-8c56-29466dc7f515)

* Active?: set a server to enabled/disabled.
* Label: The name of the server to be displayed.
* URL of the BBB server
* API key (Salt)
* Access via Proxy
* Connection Timeout
* Request Timeout
* Max. number of participants: it works as a limitation for the specific server not to allow more than the number entered here for each meeting room created with this server.
* Course type: set to be selected and used only in specific course type.
* Description: A simple text to describe the server when selecting it to create meeting room.
##### Presets

#### DfnVc
...
#### MicrosoftTeams

## Manage default slides
...
### Fonts
...
### Templates