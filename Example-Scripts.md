Examples of more complex scripts that mix the functions of krpcmj in useful ways.

##Launch to Rendezvous
This script will spawn a saved craft file (named "supply") from the VAB, launch it into an 80km equatorial phasing orbit, rendezvous with whatever vessel was active when you invoked the script, locate an open docking port, and dock - All without any user intervention!  
```python
import krpc;  # Import Library
import sys;
print("Setting up...")  # Print a status message
conn=krpc.connect()  # Setup Connection
mj=conn.krpcmj  # save a lot of repetetive typing
mj.autowarp=True
targetindex=-1;
for idx, vessel in enumerate(conn.space_center.vessels):
	if vessel==conn.space_center.active_vessel:
		targetindex=idx
conn.space_center.launch_vessel_from_vab("supply")
mj=conn.krpcmj
print("Vessel Ready for launch...")  # Print a status message
mj.apvessel=conn.space_center.active_vessel #assign apvessel for krpcmj
conn.space_center.target_vessel=conn.space_center.vessels[targetindex]  #assign the vessel we were flying originally as the target.

print("Launching Vessel to 80km Phasing Orbit")
mj.ascent_alt=80000   ##Launch the Vessel:
mj.ascent_inc=0
mj.ascent_corrective_steering=True
mj.ascent_limit_aoa=True
mj.ascent_max_aoa=10.0
mj.core_limit_q=True
mj.ascent_ap=True
mj.apvessel.control.activate_next_stage() 
status=mj.ascent_status
while mj.ascent_ap==True:  # Wait until the launch is complete
    if status != mj.ascent_status:
        status=mj.ascent_status
        print(status)
print("Launch Complete")  # Print a status message
print("Apoapsis: "+ str(mj.apvessel.orbit.apoapsis_altitude))
print("Periapsis: "+ str(mj.apvessel.orbit.periapsis_altitude))

print ("Activating Rendezvous Autopilot")
mj.rdzv_dist=100
mj.rdzv_max_orbits=10
mj.rendezvous_ap=True
while mj.rendezvous_ap==True:  # Wait until the launch is complete
    if status !=mj.rdzv_message:
        status=mj.rdzv_message
        print(status)
print("Rendezvous Complete")  # Print a status message

print ("Finding and Selecting Available Docking Ports")
for p in conn.space_center.active_vessel.parts.docking_ports:
    if p.state == conn.space_center.DockingPortState.ready:
        conn.space_center.active_vessel.parts.controlling=p.part
        print ("Open Port Found on Our Vessel.  Searching Target Vessel.")
for p in conn.space_center.target_vessel.parts.docking_ports:
    if p.state == conn.space_center.DockingPortState.ready:
        conn.space_center.target_docking_port=p
        print ("Open Port Found on Target Vessel  Proceeding to Docking.") 
print ("Activating Docking Autopilot")
mj.docking_ap=True
while mj.docking_ap==True:
    pass
print("Docking Complete")

```