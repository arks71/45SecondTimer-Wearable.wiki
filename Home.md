# Welcome to the 45 Second Timer (Wearable) wiki!

![Sample Images of the wearable micro:bit kits](https://github.com/arks71/45SecondTimer-Wearable/blob/master/20200318_192955.jpg)

This project was designed for a bit of fun to solve the issue of refereeing at venues where a digital clock is not easily visible for the on-rink referees.

The timer is started via the 'A' button, and reset also via the 'A' button, but if you need to stop it (i.e. during a break in play), you use the 'B' button to stop.

The 45 seconds is represented on the LED display via a column of tens on the left and units in the right two columns.  Once the time gets to 10 or lower, it displays 'X' (for 10), and then 9,8,7,6,5,4,3,2,1,0 with a sound beeping.  (NB: the sound seems a bit on the quiet side when on rink so perhaps need to think of another way).  

There is a 'watch' kit from Cool Components that can be used - but note that it needs 2 x CR2025 batteries.
* BBC micro:bit Watch - Smart Coding Kit ( https://coolcomponents.co.uk/products/micro-bit-watch-kit )

The alternative version shown uses a 
* Kitronik MI:pro Protective Case for the MI:power board - Blue ( https://www.kitronik.co.uk/c5611-mipower-case-for-the-bbc-microbit.html )
* Kitronik MI:power board for the BBC micro:bit ( https://www.kitronik.co.uk/5610-mipower-board-for-the-bbc-microbit.html )
* Nylon Watch Bands with Acrylic Base Board for Power:bit and BBC micro:bit ( https://coolcomponents.co.uk/products/nylon-watch-bands-with-acrylic-base-board-for-power-bit-and-bbc-micro-bit?_pos=3&_sid=b002a0e44&_ss=r )

For the Serial output version I also used 
* Kitronik breakout board ( https://www.kitronik.co.uk/5601b-edge-connector-breakout-board-for-bbc-microbit-pre-built.html )  .   (This version is designed to be plugged into an Arduino controlling the large digit display via pin 0 to pin 2, pin 1 to pin 3, gnd to gnd )

A link to the online code editor for the version with Serial output included is here
https://makecode.microbit.org/_0VV60CEJrf9A

The serial output version can be physically connected to the large digit version of the 45 second timer so that a set of micro:bits can be used as remote controls (and worn by the referees/timekeepers).  You'll need 1 micro:bit per referee, 1 for the timekeepers desk (3rd/4th ref), and 1 connected to the large digit display.  (You'll also need power (e.g. battery pack) for the micro:bit connected to the large digit display).

