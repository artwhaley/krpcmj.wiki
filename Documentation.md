# KRPCMJ Documentation!

Krpcmj is a plugin for kRPC, which is in turn a plugin for Kerbal Space Program. Krpcmj exposes most of the functions of Mechjeb so they can be accessed by external applications. It will be kept in step with the releases of kRPC and Mechjeb, so if you run into a problem, the first thing to check is that you've got the current versions of those plugins.  Once those are installed and working, you can throw the krpcmj.dll in your kRPC directory and you're good to go.  I'm going to attempt to document all of the functions of krpc.  I'll be doing the examples in python for the time being, though it should work fine in any of the kRPC client languages. 

##  Getting Started

krpcmj is an additional service that gets added to kRPC.  It's accessed via a kRPC connection object, and the most important property is the 'apvessel' that tells krpcmj which vessel you want to send commands to.  This does not HAVE to be the active vessel, though it does have to be within physics range (typically 4km) and, of course, have a functioning mechjeb unit on board.  Here's a code snippet to connect and set the apvessel.

`conn=krpc.connect()`

`conn.krpcmj.apvessel=conn.space_center.active_vessel`

and for simplicity's sake, we'll assign an object to save some typing.  This isn't required, but all the examples in these docs will assume you've done this.

`mj=conn.krpcmj`

Now you can access all of the features via the object mj.  For example, after doing that:

mj.apvessel=conn.space_center.active_vessel

is equivalent to the line we used earlier to set the apvessel.








