# smartASS Autopilot Controls

###SAMode
Enum that contains all of the various modes that SmartASS can be set to.
            off
            killrot
            node
            surface
            prograde
            retrograde
            normal_plus
            normal_minus
            radial_plus
            radial_minus
            relative_plus
            relative_minus
            target_plus
            target_minus
            parallel_plus
            parallel_minus
            advanced
            auto
            surface_prograde
            surface_retrograde
            horizontal_plus
            horizontal minus
            vertical_plus

###sa_mode
Get/set an SAMode enum to set the smartASS mode.  
`mj.sa_mode=mj.SAMode.prograde`

###sa_status
Boolean to enable/disable or read the status of the smartASS AP.

###sa_forceroll(double roll)
Method to enable the 'force roll' checkbox when applicable, and set the roll angle.

###sa_forceroll_clear()
Method to turn off force roll.

###sa_surface(double heading,double pitch,double roll)
Method to set the heading, pitch and roll for the 'surface advanced' smartASS mode.
