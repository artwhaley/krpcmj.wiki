# Translatron Autopilot

###TransMode
An Enum of the various modes the Translatron can be set to.  Specifically - 
       off, orbital, surface, vertical, relative, direct.     

###translatron_mode
Property where you set/get the TransMode of the translatron.

###translatron_ap
Boolean that sets/gets to enable/disable the translatron autopilot

###translatron_cancel_hv
Boolean that sets/gets to enable/disable cancel horizontal velocity mode.

###translatron_vv
Double that sets the intended vertical velocity for Translatron.

## Example Script
```python
import krpc;  # Import Library
import time;

print("Setting up...")  # Print a status message
conn=krpc.connect()  # Setup Connection
sc=conn.space_center
mj=conn.krpcmj  # save a lot of repetetive typing
mj.apvessel=sc.active_vessel #assign apvessel for krpcmj
ves=sc.active_vessel

mj.translatron_mode=mj.TransMode.vertical  # Hold Vertical Velocity Mode
mj.translatron_vv=2.0                      # Set Vertical Velocity
mj.translatron_cancel_hv=True              # Cancel Horizontal Velocity
mj.translatron_ap=True                     # Engage Autopilot
ves.control.activate_next_stage()          # Launch Vessel

f=ves.flight(sc.active_vessel.orbit.body.reference_frame)  #Grabbing flight telemetry, referencing the ground

while f.surface_altitude < 20:              #Ascent to 20m AGL
    pass

mj.translatron_vv=0.0                       #Hover
mj.translatron_cancel_hv=False
ves.auto_pilot.engage()
ves.auto_pilot.target_pitch_and_heading(80,180)  #Move South

time.sleep(10)

ves.auto_pilot.disengage()   #Stop moving South
mj.translatron_cancel_hv=True  #Cancel any Horizontal Velocity

while f.speed>0.2:
    pass

mj.translatron_vv=-5.0       #Descend Fast

while f.surface_altitude > 10:
    pass

mj.translatron_vv=-1.0      #Descend Slower

while True:
    if ves.situation==sc.VesselSituation.landed:
        mj.translatron_ap=False   #Shut down AP once on the ground
        break
print("Done.")
```