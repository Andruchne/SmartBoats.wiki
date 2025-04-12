# Smart Boats - Evolutionary Algorithm & Objectives
## Description
Smart Boats is a Unity project created by @YvensFaos, one of the lecturers from Saxion University of Applied Sciences, which simulates actors, in this case boats and pirates, in an environment where they need to fulfill an objective. At the end of each simulation, the best of them, judging by the count of points they gathered, gets picked, saved, duplicated, and mutated, for the next simulation run. 
<br>
<br>
Forking this repository, I wanted to experiment with this algorithm, and analyse what results can be gathered with new additions and more objectives. Specifically, I wanted to find out how their performance evolves over time, what properties the agents hold as they improve, what patterns in behaviour appear for what possible reasons, as well as how their approach changes, as the objectives change slightly too.

### New Additions & Objectives
Both Boats and Pirates need to retire now, in order to make the gathered points actually count. To make this happen, they need to reach a Checkpoint, which position is always known to them.
<br>
A new type is also added called "Navy", which hunts pirates. Different from the others, they don't need to retire, in order to save their points.


# About the Procedure
## Simulation
Every Simulation takes thirthy seconds to finish. In it, the actors can move freely and collect points in various ways. 
<br>
For each variation, a total of 150 Simulations were run, to have enough data to build conclusions upon.
<br>
<br>
![image](https://github.com/user-attachments/assets/6cc3d95b-516b-4953-82ea-3c346c65cfd1)
<br>
<br>
## About the Actors & Algorithm
The actors hold variables, which decide how fast it can move, how far and how much it can see, how random it's movement is, as well as how much worth each recognized object in sight possesses. Every time a simulation ends, all actors get replaced with the one who did best, meaning that those values get taken over. Before it gets run again, those values are changed randomly within a small range, to bring in new variations and possibilities for improvement. This process is what is meant by "mutation", mentioned in the description prior.
<br>
All actors hold the same logic for movement and decision-making. The only difference between all of them, is the rewards they get for reaching objectives.
<br>
### Boats
The most basic actor is the boat. Each box they collect (the yellow spots on the picture), gives them 2 Points. Pirates are able to destroy these boats, to gain points (regardless of how many points the boat has collected). Colliding with a Navy actor, does nothing but block each others movement. In order to retire, they need to reach the island with the blue flag.
### Pirates
The pirates are able to collect both boxes, as well as destroy boats. However, boats bring more (5 Points), while boxes bring way less (0.1 Points). Colliding with a Navy, results in them being destroyed. In order to retire, they need to reach the island with the black flag.
### Navy
The navy are only able to destroy pirates. Colliding with a boat, as mentioned before, only leads to them being blocked in movement, while colliding with a box does nothing. For each pirate they destory, they aquire 5 Points. Their points are automatically saved.

### Scenario Variants
Variant 1 - The actors can decide for themselves, when to retire
<br>
Variant 2 - The actors need to reach a certain threshhold, in order to be able to retire

