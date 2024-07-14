Prospector seeks to provide an approximate view of asteroid ore content at great distance, with customizable speed and resolution.

### Users will need to bind their ore detector to the hotbar, and will have several actions available:
- **_Toggle active scanning_** will turn active scanning on/off.  If this is on, your HUD will populate with symbols and information for nearby asteroids.  You must have this mode on to scan asteroids for their ore content.  Aiming the circle (via panning the camera or moving your ship) changes where scans are occurring, and will display any available detailed information for the asteroid at the center.
- **_Toggle data review mode_** enables a slightly different mode to view scan data.  It will aggregate the ores of everything in the box, based on available scan data.  Scanning is paused in this mode, meaning no new data is acquired.
- **_Reset scan data_** resets the scan data for the asteroid in the aiming circle or entire data review box.
- **_Add GPS_** adds a GPS point with an automatically generated name. A- prefixes indicate a single asteroid, C- prefixes indicate a cluster.  Detailed info is visible in the GPS tab of the terminal.

### Client Settings:
- Hit "enter" to bring up chat, then F2.  Click "Mod Settings" in the top left, and then "Prospector" to access the settings

[h3]Configuration Options[/h3]
[b]ScansPerTick:[/b]  This sets the max number of scans per tick, and overall sets the speed an asteroid is scanned based upon the scan spacing

[b]ScanDistance:[/b]  Furthest distance to actively scan an asteroid to determine ore content.  Set to zero for passive scanners that only show the presence of asteroids.

[b]ScanSpacing:[/b]  Density of scan, as an integer.  The asteroid will be divided into a grid based on this value, so very low spacings of 1 or 2m will mean a lot of points to check for material, but a more accurate scan overall.  Set to 100m for passive scanners.

[b]DisplayDistance:[/b]  Distance to show the presence of asteroids.  This includes dark orange unscanned ones and green previously scanned asteroids.

[b]SubTypeID:[/b]  String SubTypeID to look for.  The matching block must be IsWorking for the scanner to be operable.

[b]ScanFOV:[/b]  Angle, in degrees, from the center of camera view that active scans will be conducted.  This essentially forms a cone.