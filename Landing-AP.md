#Landing AP

The landing autopilot...  lands...  automatically...  like a pilot.

###land_now()
Function that activates landing autopilot in 'land somewhere' mode.

###land_target()
Function that activates landing autopilot in 'land at target' mode.

###land_ap
Boolean to set/get whether landing autopilot is enabled.  Setting to False disengages landing autopilot.

###land_chutes
Boolean to get/set whether parachutes are deployed by landing AP.

###land_gear
Boolean to get/set whether landing gear is deployed by landing AP.

###land_show_path
Boolean to toggle whether landing predictions are displayed or not.

###land_suicide_burn
Returns estimated time until Suicide Burn.

###land_set_target(double lat, double lon)
Sets the target latitude and longitude for landing.

###land_target_lat
Read only - returns Landing Target Latitude.

###land_target_long
Read only - returns Landing Target Longitude.

###land_ut
Estimates time until landing.


###The example scripts page has examples of this AP module in use.
