Temp

ScansPerTick: This sets the max number of scans per tick, and overall sets the speed an asteroid is scanned based upon the scan spacing

ScanDistance: Furthest distance to actively scan an asteroid to determine ore content. Set to zero for passive scanners that only show the presence of asteroids.

ScanSpacing: Density of scan, as an integer. The asteroid will be divided into a grid based on this value, so very low spacings of 1 or 2m will mean a lot of points to check for material, but a more accurate scan overall. Set to 100m for passive scanners.

SubTypeID: String SubTypeID to look for. The matching block must be IsWorking for the scanner to be operable.

ScanFOV: Angle, in degrees, from the center of camera view that active scans will be conducted. This essentially forms a cone.