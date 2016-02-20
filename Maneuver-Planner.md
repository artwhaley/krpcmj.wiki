#Maneuver Planner
Tools for planning maneuvers.

###mp_apa(time, apa)
Places a node to change the apoapsis, at the given time.  Time is global time.

###mp_circ(time)
Places a node to circularize at a given time. 

###mp_fine_tune_ca(distance)
Places a node to adjust closest approach to target to within distance, in meters.

###mp_hohmann()
Places a node to Hohmann transfer to target.

###mp_inc(time, inc)
Places a node to adjust inclination at given time.

###mp_match_velocity(time)
Places a node to match velocity with apvessel's target at specified time.  Could be 0 for now, or some point in the future such as closest approach.

###mp_matchplanes()
Places a node that matches planes with the specified target.

###mp_pea(time, pea)
Places a node to change Periapsis at specified time.

###mp_planet()
Places a node to transfer to another planet at the soonest low energy transfer window.

###execute_all_nodes()
Executes all planned maneuver nodes.

###execute_next_node()
Executes the next planned maneuver node.

###abort_execution()
Aborts execution of maneuver nodes.


###The example scripts page has some examples of this AP module in use.