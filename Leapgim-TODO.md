Leapgim TODO
============

GUI
----

- Show connected server ip or hostname

- Let's use React and Material-UI..
	- http://material-ui.com/#/get-started/examples
	- http://facebook.github.io/react/
	- http://webpack.github.io/
	- https://github.com/callemall/material-ui/tree/master/examples


Integration
-----------

- Use source maps ONE

- Server autoreload DONE

- A convenience script for running both the client and the server from a single script DONE


Extend gesture support
----------------------

- timed gestures DONE

- tear down gestures (mouse button up when a pinch gesture is no longer present) DONE

- swipe and circle

- pointables (= use a pen as a magic wand or something)

- multi step gestures
	- Optional audio notifications for different steps

- Audio feedback idea: use some kind of proximity indicator for when a user is near a touch zone or close to a certain pinch strength. Think of a rusty door hinge and initially produces a screeching noise and then clicks as the door is opened.

- Support keyboard actions


Alpha release
-------------

- The legacy version is hosted in npm and is currently linking to our repository. The version in npm is outdated and doesn't work, while our current version seems robust for basic mouse control. Let's do a release during the weekend cuz we're getting bad PR because of it.


Cross platform support
----------------------

- Test on Windows
- Test on OS X
