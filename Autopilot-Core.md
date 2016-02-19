#Autopilot Core

The Core Settings are mostly limits that affect all of the other autopilot modules.  

###core_limit_throttle
Boolean that sets/gets throttle limiting enabled or disabled.

###core_max_throttle
Double that sets/gets the value to limit throttle to if core_limit_throttle is True.


###core_limit_q
Boolean that sets/gets dynamic pressure limiting.

###core_max_q
Double that sets/gets the value to limit dynamic pressure to to if core_limit_q is True.

###core_limit_terminal_v
Boolean that sets/gets limiting to terminal velocity.  ((deprecated in 1.0.5 according to Sarbian!))

###core_limit_accel
Boolean that sets/gets limiting to a maximum acceleration value.

###core_max_accel
Double that sets/gets the maximum acceleration to limit to if core_limit_accel is True.

###autowarp
Boolean that sets/gets whether autowarp is enabled for mechjeb autopilot modules.