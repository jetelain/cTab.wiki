This documentation is about a work in progress feature. It's available in [Beta version](https://steamcommunity.com/sharedfiles/filedetails/?id=3438247879)

# Requirements

To be able to take photos, you need cTab IRL / cTab Connect mod.

The current version is not compatible with Battleye (stable version might get whitelisted).

If you use a [community cTab Web Server](https://github.com/jetelain/cTab/wiki/Host-a-community-cTab-Web-server), ensure that server is up to date, and that server address is whitelisted in allowedHTMLLoadURIs with the [Description.ext](https://community.bistudio.com/wiki/Description.ext#CfgCommands) of the mission.

Photo service is only available in multi-player game sessions and on "Cloud" version of cTab Web Server.

# Take photos

## Vehicles (terrestrial, or aerial)

Enter a vehicle on Gunner or Commander slot.

Press mouse right button to switch to camera view, then take photo with <kbd>Ctrl</kbd> + <kbd>P</kbd>.

## Drones

Ensure to have drone terminal.

Enter into gunner view of the drone, then take photo with <kbd>Ctrl</kbd> + <kbd>P</kbd>.

## Binoculars

Ensure to have binoculars in the appropriate slot.

Equip binoculars with key <kbd>B</kbd>, press mouse right button to switch to binoculars view, then take photo with <kbd>Ctrl</kbd> + <kbd>P</kbd>.

## Cameras

This feature needs an additional mod: [Hate's Digital Camera](https://steamcommunity.com/sharedfiles/filedetails/?id=2577441180).

Ensure to have camera in the binoculars slot.

Equip the camera with key <kbd>B</kbd>, press mouse right button to switch to camera view, then take photo with mouse left button.

By default, it will also store photos in user profile. You can disable this in cTab addon settings.

# Imagery Intelligence Feed

## In-game

Photos are available in the command tablet. Use the ![image](https://github.com/user-attachments/assets/a9c035be-3523-4bb3-b776-3f73a9bca00e) "Imagery Intelligence Feed" icon.

## Web application (cTab IRL/cTab Connect)

### Markers

All photos have a specific marker ![image](https://github.com/user-attachments/assets/32fd1e99-eeed-4bee-bc8d-f918d70c28d4). Click on the marker to show a thumbnail of the photo. Click on the thumbnail to display the full image.

Markers can be turn on or off : on the left bottom corner, click on ![image](https://github.com/user-attachments/assets/a9c035be-3523-4bb3-b776-3f73a9bca00e) "Imagery Intelligence Feed" icon, then check or un-check "Show markers on map".

### Project drone or aerial images

Aerial photos that are not too distorted, can be displayed on the map. Click on the marker, then check "Show on map". It will be displayed on background, this allows to have Blue Force Tracking information, and to add markers on map based on photo.

### Imagery Intelligence Feed

Photos are available in "Imagery Intelligence Feed". On the left bottom corner, click on ![image](https://github.com/user-attachments/assets/a9c035be-3523-4bb3-b776-3f73a9bca00e) feed icon

You can use the "Archive" button to get a zip file with all photos from the feed. You can also re-import archive from a previous session.

# Limitations

Current limitations on ctab.plan-ops.fr (subject to change in the future):
- Photos are cropped to a 16:9 aspect ratio and are limited to a resolution of up to 1920x1080 (images with higher resolutions will be downscaled).
- Photos are retained for 1 day. Please use the "Archive" feature if you need to keep images for a longer period.
- A session can contain up to 75 photos. When you take the 76th photo, the first one will be removed to maintain the limit.

See also https://ctab.plan-ops.fr/Home/Privacy 