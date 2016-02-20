# Docking Autopilot

Autopilot for Automated Docking. 

###docking_ap
Boolean to set/get whether the docking autopilot is enabled.

###docking_force_roll
Boolean that sets/gets whether the docking autopilot tries to force a roll angle for docking.

###docking_force_roll_angle
Sets the target angle if docking_force_roll is True.

###docking_overide_safe_distance
Boolean sets/gets whether to override save distance calculation.

###docking_sep_x
Read only double - Separation in X direction.

###docking_sep_y
Read only double - Separation in Y direction.

###docking_sep_z
Read only double - Separation in Z direction.

###docking_speed_limit
Double that sets/gets docking speed limit in m/s.

## Example Script

```python
import krpc;  # Import Library
conn=krpc.connect()  # Setup Connection
mj=conn.krpcmj  # save a lot of repetetive typing
mj.apvessel=conn.space_center.active_vessel #assign apvessel for krpcmj



mj.docking_force_roll=True  ## Setup Docking AP parameters
mj.docking_force_roll_angle=45
mj.docking_overide_safe_distance=False
mj.docking_speed_limit=2.0
mj.docking_ap=True  ##enable Docking AP

import time  ## just needed for the sleep command
while mj.docking_ap==True:
    time.sleep(1)
    print("X:"+str(mj.docking_sep_x)+"  ;  Y:"+str(mj.docking_sep_y)+"  ;  Z:"+str(mj.docking_sep_z)) ##print some status stuff
print("Docking Complete") ##print when we've docked.
```

###The example scripts page has more examples of this AP module in use.