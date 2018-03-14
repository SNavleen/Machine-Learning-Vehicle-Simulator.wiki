As a testing environment we’ve created a web application for simulating different variations of the algorithm. This application is essentially a model city built from a network of road objects allowing us to check against real-world conditions like heavy traffic and inner-city highways.

Within the simulation we’ve allowed for a percentage of our vehicles to be labeled as Dumb Cars. These DC’s attempt to simulate regular human driving behaviour in the following two ways:

* For routing we’ve used Dijkstra’s shortest path algorithm (similar to how a regular GPS would route a vehicle)
* Lane changes are only done if they are needed in order to make a left or right turn (ex. No left turns from the right lane)
