Prospector includes the vanilla large grid and small grid ore detectors.  For other modded ones, you will need to add a definition.  

The config file for your world can be found at: %AppData%\Roaming\SpaceEngineers\Saves\profile id #\your world name\Storage\3289462382.sbm_Prospector\ScannerConfigs.cfg

### Fields:

| Name | Type | Description |
| --- | --- | --- |
| ScansPerTick | integer | This sets the max number of scans per tick, and overall sets the speed an asteroid is scanned based upon the scan spacing |
| ScanDistance | integer | Furthest distance (in meters) to actively scan an asteroid to determine ore content. Set to zero for passive scanners that only show the presence of asteroids. |
| ScanSpacing | integer | Density of scan, as an integer. The asteroid will be divided into a grid based on this value, so very low spacings of 1 or 2m will mean a lot of points to check for material, but a more accurate scan overall. |
| SubTypeID | string | SubTypeID to link these settings to.  Note that only Ore Detector type IDs are valid to be used for scanners. |
| ScanFOV | integer | Angle, in degrees, from the center of camera view that active scans will be conducted. This essentially forms a cone. |