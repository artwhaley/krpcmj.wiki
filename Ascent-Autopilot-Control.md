# Ascent Autopilot

### ascent_ap
A boolean toggle to get or set whether the ascent autopilot is activated.  Equivalent to the "Engage Autopilot" and "Disengage Autopilot" buttons in the Mechjeb Ascent Window.

`mj.ascent_ap=True  #enables the ascent AP - if an engine is active, the vehicle takes off and... hopefully ascends.`

### ascent_alt
Double value that gets/sets the desired orbital altitude in meters.

### ascent_inc
Double that gets/sets the desired orbital inclination for launch, in degrees.

### ascent_climb_roll
Double, gets/sets the roll angle for vertical ascent.  Only used if ascent_force_roll is enabled as well.

### ascent_turn_roll
Double, gets/sets the roll angle used during gravity turn.  Only used if ascent_force_roll is enabled as well.

### ascent_force_roll
Boolean, gets/sets whether the ascent AP will attempt to control roll of vessel.

###ascent_limit_aoa
Boolean, toggles limiting of Angle of Attack

###ascent_max_aoa
Double, gets/sets the angle in degrees that ship is allowed to deviate from current prograde heading.

###ascent_corrective_steering
Boolean that sets/gets whether corrective steering is enabled.

### ascent_lan_difference
Double that sets/gets the LAN difference for a launch to rendezvous

### ascent_ascent_phase_angle
Double that sets/gets the launch phase angle

###ascent_now(double alt, double inc)
Shortcut method for executing an immediate launch to altitude at phase angle. 
`mj.ascent_now(100000, 0)`

is equivalent to 
`mj.ascent_alt=100000'

mj.ascent_inc=0'

'mj.ascent_ap=True`

###ascent_

So a complete script to launch a vessel into a 100km equatorial orbit, with a roll of 30 during vertical ascent and 90 during gravity turn might look like this:



###Notes:  functions exist for launch into plane and launch to rendezvous, but at the time I was coding, these chunks of mechjeb were being worked on, so they're untested functions.  Additionally, see the AP Core page for other settings useful during launch, such as limiting by dynamic pressure or terminal velocity, setting max thrust, etc.


