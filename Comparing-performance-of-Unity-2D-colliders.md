## Introduction
The purpose of this prototype is to test the performance of Unity's collision system. Specifically its 2D physics engine. Performance is affected by a multitude of factors. My prototype is testing the effect of these three factors: 
* The number of objects
* The shape of the objects involved 
* The lighting of the objects.

The way that these affect performance are all relatively simple. The more objects that there are, the more calculations that the collision system will have to perform. The shape of the objects affects what calculations the physics system will have to make. The lighting of the objects will impact how computationally intensive it is to render the objects.

The method by which the prototype performs the tests is that the objects will spawned in the air over a flat plane. They are spawned in a row within the bounds of the flat plane. if there are still objects that need to be spawned, the spawner resets to the beginning of the row, but higher. Subsequent objects are spawned on top of the previous ones. The performance is measured via average CPU Usage and average FPS. This is done by storing the CPU usage and FPS every 100th of a second for a period of 10 seconds. Once 10 seconds has passed, the values are averaged together. 

The objects I have tested are the basic Unity 2D objects, square, circle, triangle, capsule, and isometric diamond.

**Evaluation Proposal:** Measure FPS and CPU usage when simulating different types of colliders in multiple quantities using Unity’s 2D physics engine.

**Relevance:**
Finding out what the most efficient colliders are is important because Unity and by extension it's physics system has been used to develop some of the best 2D games of the past decade such as Hollow Knight, Cuphead, Ori and the Blind Forest, etc. Outside of games collision detection is used in animations, fluid & disaster simulations, VFX, surgical simulations , etc (Fazioli et al., 2016).

**References:**
1. Fazioli, F., Ficuciello, F., Fontanelli, G. A., Siciliano, B., & Villani, L. (2016). Implementation of a soft-rigid collision detection algorithm in an open-source engine for surgical realistic simulation. 2016 IEEE International Conference on Robotics and Biomimetics (ROBIO), 2204–2208. [https://doi.org/10.1109/ROBIO.2016.7866657](https://doi.org/10.1109/ROBIO.2016.7866657)


## Data Analysis