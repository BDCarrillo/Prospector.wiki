Worskhop link: [https://steamcommunity.com/sharedfiles/filedetails/?id=3289462382](https://steamcommunity.com/sharedfiles/filedetails/?id=3289462382)

Prospector seeks to provide an approximate view of asteroid ore content at great distance, with customizable speed and resolution.  Scan data is kept locally per client and is persistent between sessions.  Consider it your personal cloud storage that all of your compatible Ore Detectors can access.  When up close to an asteroid you'll need to rely on your Ore Detector itself for precise locations of ore.

Vanilla ore detectors are brought over with example configurations.  The current configurations can be seen in-game in the client settings menu.  For modded ore detectors, check out the [Scanner Config Options](https://github.com/BDCarrillo/Prospector/wiki/Scanner-Config)

### Users will need to bind their ore detector to the hotbar, and will have several actions available:
- **_Toggle active scanning_** will turn active scanning on/off.  If this is on, your HUD will populate with symbols and information for nearby asteroids.  You must have this mode on to scan asteroids for their ore content.  Aiming the circle (via panning the camera or moving your ship) changes where scans are occurring, and will display any available detailed information for the asteroid at the center.
- **_Toggle data review mode_** enables a slightly different mode to view scan data.  It will aggregate the ores of everything in the box, based on available scan data.  Scanning is paused in this mode, meaning no new data is acquired.
- **_Reset scan data_** resets the scan data for the asteroid in the aiming circle or entire data review box.
- **_Add GPS_** adds a GPS point with an automatically generated name and shorthand references to the ore types found. A- prefixes indicate a single asteroid, C- prefixes indicate a cluster.  Detailed info is visible in the GPS tab of the terminal.

### Client Settings:
- Hit "enter" to bring up chat, then F2.  Click "Mod Settings" in the top left, and then "Prospector" to access the settings

### World Settings:
There are two configurable files that are in the world's storage folder.
- _**CustomOreTags**_ this defines the shorthand for custom ores when GPS tags are created.  Refer to the automatically created example to see the formatting structure.  Note there is no character limit, but keep it reasonable.  Industrial Overhaul and Better Stone ore types are already formatted by Prospector internally.  [Ore-Tags](https://github.com/BDCarrillo/Prospector/wiki/Ore-Tags)
- _**ScannerConfigs**_ this defines the scanner details, and is expanded upon here: [Scanner-Config](https://github.com/BDCarrillo/Prospector/wiki/Scanner-Config)

### Limitations:
- Does not work in grav wells >0.2g or for planets/boulders!  Other mods handle planetary scanning really well!
