# StarCraft II pathing 
(source: https://howtorts.github.io/2014/01/06/pathing-literature-review.html)

If you have a gdcvault subscription, theres a video on how StarCraft II does its pathing. http://gdcvault.com/play/1014514/AI-Navigation-It-s-Not

They talk about their steering behaviours, which is really awesome.

Some take aways:

* They make a triangle navmesh (via delaunay triangulation) of their map and use A* on it for pathing.
* They then use steering and collision to handle when they get close to other units
* No dynamic memory is used in their their pathing engine
* Their Steering behaviours include
* * Following
* * Flocking
* * Grouping
* * Separation
* * Avoidance
* * Arrival
* * (Maybe more)
* Avoidance was hard to get right.
* They ignore people moving in your general direction, people who are idle (can push out of way).
* Look at what is infront of you and aim at the gap closest to the center.
* Read minds of people walking towards you and turn in the same direction (so you go the opposite way)
* Avoidance lets units walk around static groups of units
* Collision. Lots of rules around who pushes who.
