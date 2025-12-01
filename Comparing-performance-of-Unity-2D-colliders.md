## Introduction
The purpose of this prototype is to test the performance of Unity's collision system. Specifically its 2D physics engine. Performance is affected by a multitude of factors. My prototype is testing the effect of these three factors: 
* The number of objects
* The shape of the objects involved 
* The lighting of the objects.

The way that these affect performance are all relatively simple. The more objects that there are, the more calculations that the collision system will have to perform. The shape of the objects affects what calculations the physics system will have to make. The lighting of the objects will impact how computationally intensive it is to render the objects.

The method by which the prototype performs the tests is that the objects will spawned in the air over a flat plane. They are spawned in a row within the bounds of the flat plane. if there are still objects that need to be spawned, the spawner resets to the beginning of the row, but higher. Subsequent objects are spawned on top of the previous ones. The performance is measured via average CPU Usage and average FPS. This is done by storing the CPU usage and FPS every 100th of a second for a period of 10 seconds. Once 10 seconds has passed, the values are averaged together. 

The objects I have tested are the basic Unity 2D objects, square, circle, triangle, capsule, and isometric diamond. Each object is tested using a lit material that reacts to light, but doesn't produce shadows. They're also tested using an unlit material. The platform that the objects spawn on top of is unlit.
<img width="602" height="298" alt="image" src="https://github.com/user-attachments/assets/e3c87c96-a11c-48d8-bc1a-e6e30d5b4853" />
<img width="601" height="299" alt="image" src="https://github.com/user-attachments/assets/258d326d-4aa9-4131-a6c0-fe44d5bf05b4" />



**Evaluation Proposal:** Measure FPS and CPU usage when simulating different types of colliders in multiple quantities using Unity’s 2D physics engine.

**Relevance:**
Finding out what the most efficient colliders are is important because Unity and by extension it's physics system has been used to develop some of the best 2D games of the past decade such as Hollow Knight, Cuphead, Ori and the Blind Forest, etc. Outside of games collision detection is used in animations, fluid & disaster simulations, VFX, surgical simulations , etc (Fazioli et al., 2016).

**References:**
1. Fazioli, F., Ficuciello, F., Fontanelli, G. A., Siciliano, B., & Villani, L. (2016). Implementation of a soft-rigid collision detection algorithm in an open-source engine for surgical realistic simulation. 2016 IEEE International Conference on Robotics and Biomimetics (ROBIO), 2204–2208. [https://doi.org/10.1109/ROBIO.2016.7866657](https://doi.org/10.1109/ROBIO.2016.7866657)


## Data Analysis
Here is the individual CPU and FPS data for each object:
<img width="927" height="272" alt="image" src="https://github.com/user-attachments/assets/7d13b18f-efe8-4e3c-a33c-cc7b41c372c3" />
<img width="928" height="270" alt="image" src="https://github.com/user-attachments/assets/adbfcf1e-2ba3-47d1-9b20-13148f64ddd5" />
<img width="928" height="270" alt="image" src="https://github.com/user-attachments/assets/f9aa7d05-ffc4-463d-982d-9992a06bad5b" />
<img width="921" height="271" alt="image" src="https://github.com/user-attachments/assets/8095db82-c205-47ad-9650-fb5d779d2a91" />
<img width="926" height="271" alt="image" src="https://github.com/user-attachments/assets/5c55a62b-c3bc-4e68-89bf-a6415aa849d2" />


As you can see, the difference in CPU usage between Lit and Unlit objects is negligible. However the FPS more difference is more noticeable. For 3/5 of the objects, unlit performs better, which is what you would expect, given that light calculations don't have to be done for unlit objects. However for the triangle and isometric diamond objects the reverse is true. The reason why is most likely due to their size and shape. They are the two smallest objects being tested. Smaller objects mean that more of them are on screen at once and have to be rendered. But that doesn't explain why unlit objects perform worse even when there are few objects on screen. The explanation for that is the uneven shape that doesn't settle easily and moves around a lot, which causes further calculations.

<img width="922" height="270" alt="image" src="https://github.com/user-attachments/assets/3c91f482-2594-4d36-8248-38c37e451910" />

From the overall data you can also see that the triangle and isometric diamond also have the highest CPU Usage and lowest FPS. This supports the fact that their performance intensiveness is what causes the lit objects to perform better than the unlit ones. 
