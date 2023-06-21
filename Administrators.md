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
#### BigBlueButton
...
#### DfnVc
...
#### MicrosoftTeams

## Manage default slides
...
### Fonts
...
### Templates