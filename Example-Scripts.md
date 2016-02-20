Examples of more complex scripts that mix the functions of krpcmj in useful ways.

##Simple Launch Script
Well commented and easy to change script to get a rocket into orbit using Mechjeb's Ascent Autopilot
```python
import krpc;  # Import Library
conn=krpc.connect()  # Setup Connection
mj=conn.krpcmj  # save a lot of repetetive typing
sc=conn.space_center
mj.apvessel=sc.active_vessel #assign apvessel for krpcmj


mj.ascent_alt=85000                          ##Orbital Altitude:
mj.ascent_inc=5                              ##Orbital Inclination
mj.ascent_corrective_steering=True           ##Corrective Steering Enabled
mj.ascent_limit_aoa=True                     ##Limit to Angle of Attack
mj.ascent_max_aoa=10.0                       ##Set Maximum Angle of Attack
mj.core_limit_q=True                         ##Limit to Max Q
mj.ascent_ap=True                            ##Engage Ascent Autopilot
mj.apvessel.control.activate_next_stage()    ##Stage once to Activate Engines

while mj.ascent_ap==True:  # Wait until the launch is complete
    pass

##Other code for after launch could go here.
```

##Simple Docking Script with Data Readout
```python
import krpc;  # Import Library
conn=krpc.connect()  # Setup Connection
mj=conn.krpcmj  # save a lot of repetitive typing
sc=conn.space_center
mj.apvessel=sc.active_vessel #assign apvessel for krpcmj

mj.docking_force_roll=True  ## Setup Docking AP parameters
mj.docking_force_roll_angle=45
mj.docking_overide_safe_distance=False
mj.docking_speed_limit=2.0
mj.docking_ap=True  ##engage Docking AP

import time  ## just needed for the sleep command
while mj.docking_ap==True:
    time.sleep(1)
    print("X:"+str(mj.docking_sep_x)+"  ;  Y:"+str(mj.docking_sep_y)+"  ;  Z:"+str(mj.docking_sep_z)) ##print some status stuff
```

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

##Launch, Transfer, and Land on Mun
Script for a fully automated one-way mun mission!  Demonstrates Ascent, Maneuver Planner and Landing Modules!

```python
mj.autowarp=True
print("Vessel Ready for launch...")  # Print a status message


print("Launching Vessel to 85km Parking Orbit")
mj.ascent_alt=85000   ##Launch the Vessel:
mj.ascent_inc=0
mj.ascent_corrective_steering=True
mj.ascent_limit_aoa=True
mj.ascent_max_aoa=10.0
mj.core_limit_q=True
mj.ascent_ap=True
status=mj.ascent_status
print(status)
mj.apvessel.control.activate_next_stage() 
while mj.ascent_ap==True:  # Wait until the launch is complete
    if status != mj.ascent_status:
        status=mj.ascent_status
        print(status)
print("Launch Complete")  # Print a status message
print("Apoapsis: "+ str(mj.apvessel.orbit.apoapsis_altitude))
print("Periapsis: "+ str(mj.apvessel.orbit.periapsis_altitude))

print ("Targeting Moon")
for n,b in sc.bodies.iteritems(): ##Iterating through all bodies until we find the Mun
	if n=='Mun':
		sc.target_body=b

print("Using Rendezvous Autopilot for Plane Change and Transfer Burn...")
mj.rendezvous_ap=True
while mj.rendezvous_ap==True:  # Loop until injection burn is complete
    if mj.rdzv_message[:2]=="On":  #  We're watching for the "On Intercept Course" message to know when to cancel autopilot so we don't rendezvous at full speed!
        mj.rendezvous_ap=False
        sc.active_vessel.control.remove_nodes()
        sc.warp_to(sc.active_vessel.orbit.time_to_soi_change+sc.ut+10)  #Warp to SOI change

print("Mun SOI Achieved.  Adjusting Periapsis...")  # Print a status message
mj.mp_pea(sc.ut,sc.active_vessel.orbit.body.equatorial_radius+15000)  # Set Periapsis to 15km above surface
mj.execute_next_node()
while mj.executor_status==True:
    pass

print("Circularizing...")  
mj.mp_circ(sc.active_vessel.orbit.time_to_periapsis+sc.ut)  #Circularize at Periapsis
mj.execute_next_node()
while mj.executor_status==True:
    pass

print("Configuring for landing...")
while sc.active_vessel.control.current_stage>0:   #Get to stage 0.  Change this if you land in a different stage!
    sc.active_vessel.control.activate_next_stage()

print("Landing")
mj.land_gear=True
mj.land_now()
status= mj.land_message
print(status)
while mj.land_ap==True:  # Wait until the landing is complete
    if(status!= mj.land_message):
       status= mj.land_message
       print(status)
print("Welcome to the Mun!")
```

##Example Maneuver Planner Snippets!

```python
#####!!!!!!  THE BELOW ARE JUST SNIPPETS - PLANNING ALL OF THESE NODES LIKE THIS WON'T WORK - USE JUST THE MANEUVER YOU NEED.   
#####!!!!!!  ALL SNIPPETS ASSUME YOU'VE CONNECTED AND ASSIGNED OBJECTS LIKE THIS:

import krpc;  # Import Library
conn=krpc.connect()  # Setup Connection
mj=conn.krpcmj  # save a lot of repetetive typing
sc=conn.space_center
mj.apvessel=sc.active_vessel #assign apvessel for krpcmj


#####!!!!!!  EXAMPLE SNIPPETS.  AGAIN - THIS IS NOT A WORKING SCRIPT WITH ALL OF THESE RIGHT AFTER EACH OTHER!!!!

mj.mp_circ(mj.next_time_alt(100000)+sc.ut)  ##Circularize the next time the vessel's orbit crosses 100km

mj.mp_circ(sc.active_vessel.orbit.time_to_apoapsis+sc.ut)  ##Circularize at the next apoapsis

mj.mp_circ(sc.active_vessel.orbit.time_to_periapsis+sc.ut)  ##Circularize at the next periapsis

mj.mp_matchplanes()  ##Match Planes with target vessel

mj.mp_pea(sc.ut,sc.active_vessel.orbit.body.equatorial_radius+150000)  ##Plan a burn immediately to adjust Periapsis to 150km

mj.mp_apa(sc.ut,sc.active_vessel.orbit.body.equatorial_radius+300000)  ##Plan a burn immediately to adjust Apoapsis to 300km
```