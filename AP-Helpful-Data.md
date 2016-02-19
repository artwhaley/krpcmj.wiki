A collection of useful bits of data, mostly gathered from mechjeb's orbital extensions and such...


###biome()
Returns a string that tells what biome is currently beneath the apvessel.

###closest_app_dist()
Returns distance of closest approach to apvessel's target during the next orbit

###closest_app_time()
Returns number of seconds until closest approach

###closest_app_vel()
Returns relative velocity at closest approach

###dvstats()
Returns a list of lists of doubles that contains all of the dvstats for apvessel.
Format is `[atmospheric_deltaV, vacuum_deltaV, atmospheric_TWR, vacuum_TWR, burn_time_at_max_throttle]`
 
`print mj.dvstats()`
yields:
`[[0.0, 0.0, 0.0, 0.0, 0.0], [2615.26611328125, 2802.07080078125, 3.6534801454109256, 3.914443081202743, 47.07191848754883]]`

and to get the vacuum DeltaV of stage 1 you could use `mj.dvstats()[1][1]`

###is_eq_an()
Boolean to get whether Equatorial Ascending Node exists.
 
###is_eq_dn()
Boolean to get whether Equatorial Descending Node exists.
 
###is_tgt_an()
Boolean to get whether Ascending Node exists with target orbit.

###is_tgt_dn()
Boolean to get whether Descending Node exists with target orbit.

###next_time_alt(alt)
Returns the number of seconds until apvessel crosses the specified altitude.  Useful for scheduling a circularization burn at a certain altitude.

###phase_angle()
Returns phase angle relative to mainbody's orbit
 
###relative_inc()
Returns the relative inclination between apvessel and it's target.
 
###time_eq_an()
Returns seconds until next Equatorial Ascending Node.

###time_eq_dn()
Returns seconds until next Equatorial Descending Node.
 
###time_tgt_an()
Returns seconds until next Target Ascending Node.
 
###time_tgt_dn()
Returns seconds until next Target Descending Node.
 
