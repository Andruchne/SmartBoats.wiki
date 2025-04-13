# Smart Boats - Evolutionary Algorithm & Objectives
## Description
Smart Boats is a Unity project created by @YvensFaos, one of the lecturers from Saxion University of Applied Sciences, which simulates actors, in this case boats and pirates, in an environment where they need to fulfill an objective. At the end of each simulation, the best of them, judging by the count of points they gathered, gets picked, saved, duplicated, and mutated, for the next simulation run. 
<br>
<br>
Forking this repository, I wanted to experiment with this algorithm, and analyse what results can be gathered with new additions and more objectives. Specifically, I wanted to find out how their performance evolves over time, what properties the agents hold as they improve, what patterns in behaviour appear for what possible reasons, as well as how their approach changes, as the objectives change slightly too.

### New Additions & Objectives
Both Boats and Pirates need to retire now, in order to make the gathered points actually count. To make this happen, they need to reach a Checkpoint, which position is always known to them.
<br>
A new type is also added called "Navy", which hunts Pirates. Different from the others, they don't need to retire, in order to save their points.

### Justification
Though not widely spread or known, Evolutionary Algorithms can be a very handy tool, when it comes to optimizing AI, balancing and bringing variation into gameplay (Armanto et al., 2023). If applied correctly, it should be able to save time and resources, otherwise spent with testing and manual optimization. This conclusion, forms the base for my research.

### Research
To get familiar with the concept and idea of an Evolutionary Algorithm, I looked at a tutorial explaining and showing more examples of use-cases (What are Genetic Algorithms? - By argonaut). This was done, next to testing sessions with the ready-made implementation of Smart Boats. To also have a scientific source backing up this process, I've researched into Evolutionary Algorithms in games, and found the relatively recent article "Evolutionary Algorithm in Game – A Systematic Review", showing data and explaining use-cases of this type of algorithm.

### References
What are Genetic Algorithms? - https://www.youtube.com/watch?v=XP2sFzp2Rig
<br>
Armanto, H., Rosyid, H. A. ., Muladi, & Gunawan. (2023). Evolutionary Algorithm in Game – A Systematic Review. Kinetik: Game Technology, Information System, Computer Network, Computing, Electronics, and Control, 8(2). https://doi.org/10.22219/kinetik.v8i2.1714


# About the Procedure
## Simulation
Every Simulation takes thirthy seconds to finish. In it, the actors can move freely and collect points in various ways. In the given area, 150 boxes, 30 boats, 15 pirates, and 8 navys are generated, whenever the simulation starts.
For each variation, a total of 150 Simulations were run, to have enough data to build conclusions upon.
<br>
<br>
![image](https://github.com/user-attachments/assets/6cc3d95b-516b-4953-82ea-3c346c65cfd1)
<br>
<br>
## About the Actors & Algorithm
The actors hold variables, which decide how fast it can move, how far and how much it can see, how random it's movement is, as well as how much worth each recognized object in sight possesses. Every time a simulation ends, all actors get replaced with the one who did best, meaning that those values get taken over. Before it gets run again, those values are changed randomly within a small range, to bring in new variations and possibilities for improvement. This process is what is meant by "mutation", mentioned in the description prior.
<br>
All actors hold the same logic for movement and decision-making. The only difference between all of them, is the way they interact with different things, as well as the rewards they get for reaching objectives.
<br>
Most functions used inside the GenerationManager, the class that determines the winner of the simulation and saves the relevant data, are of O(n) complexity. This is also the highest complexity, that this simulation holds.
<br>
### Boats
The most basic actor is the Boat. Each Box they collect (the yellow spots on the picture), gives them 2 Points. Pirates are able to destroy these Boats, to gain points (regardless of how many points the boat has collected). Colliding with a Navy actor, does nothing but block each others movement. In order to retire, they need to reach the island with the blue flag.
### Pirates
The Pirates are able to collect both Boxes, as well as destroy Boats. However, Boats bring more (5 Points), while Boxes bring way less (0.1 Points). Colliding with a Navy, results in them being destroyed. In order to retire, they need to reach the island with the black flag.
### Navy
Navys are only able to destroy Pirates. Colliding with a Boat, as mentioned before, only leads to them being blocked in movement, while colliding with a Box does nothing. For each Pirate they destory, they aquire 5 Points. Their points are automatically saved, Checkpoints don't matter.

## Procedure
To get the actors to act properly in the first place, they are evolved over 150 simulations, inside an environment that doesn't change. This means, that only a single type of actor is evolving at a time. After all three types of actors have improved upon themselves, they get put inside the same environment again, with the exception that all three types evolve at the same time. This is also done over 150 simulations. 
<br>
This procedure is done for two different objective variants.

### Objective Variants
**Variant 1** - The actors can decide for themselves, when to retire
<br>
**Variant 2** - The actors need to reach a certain threshhold, in order to be able to retire

### Gathering Data
During the simulation runtime, I have manually observed their behaviour at first, taking notes and interpreting possible reasons as to why their behaviour came to be as it did. Additionally to that, I have extended the script, in order to save the stats of the best actor of the simulation run, into a file. This was done, so I would be able to derive data from it, and form a proper analysis. Using a seperate Python script, written for the specific purpose to evaluate my gathered data, I have then converted these files into excel sheets. These excel sheets were then used to create the diagrams in the following chapters.
<br>
Although all data available has been collected and saved, the most relevant one, and the only one's shown here, are the final points, the movement speed, as well as the sight range of the actor. This was done to not overwhelm this page with info, not used for any form of analysis. If needed, the rest of the gathered and saved data, can also be found in the repository, under "Documentation".


## Analysis - Variant 1 Base Training

### Boats
The Boats stood fairly consistent, with the amount of points they gathered over time. Throughout their training, their count mostly ranged between 5 to 8 points, which might be the result of them having to dodge a significant amount of pirates, collect boxes and also be close enough to reach the checkpoint, all in the given time frame. Of course, since the faster you are, the better and saver you are able to collect points and retire, the actors also got faster over time. Their sight seems to also have decreased throughtout the process, in order to not be stuck with gathering all surrounding boxes, and possibly ending up crashing into a pirate or not be able to reach the checkpoint in time. In the end, while observing the actors during the simulation, I noticed that all of them managed to either retire before the end, or got destroyed by pirates.

### Pirates
At first, they tried to keep a balance between retiring and continuing to find sources for points, their result ranging mostly from 5 to 10 points. Interestingly enough, their radius of sight also decreased, so that they were only able to see, what was infront of them. Their range of sight, made up for it though. Relatively fast, approximately at the 50th generation, they were able to all either retire, or get destroyed in the end. What stood out the most though, especially when looking back at the Boats, was their increase of speed. This is a trend which repeats itself for all actors most of the time, as there are way more benefits when being fast, than otherwise. They also began valueing crates more than boats at first, since boats mostly focused on getting back to their own checkpoint, and following them would lure them far away, to the complete opposite side of the area. Those who valued boats more than packages, ended up never reaching their checkpoint, rendering their increased amounts of points collected (25 or more) for naught. Over time, their movement became increasingly random too, which helped them avoid the navy. As the simulation went on, and the pirates became faster and faster, they were eventually able to focus on both boxes, as well as boats, making their gathered and saved points increase drastically, compared to any other actor. 

### Navy
The most significant thing about this actor, was their increase of speed. They got way faster than the other two actors before them, wiping out most the Pirates in seconds. When implementing this new type, my first thought was that they might stick to the Boats and capture the lured in Pirates, but instead, they opted for a complete brute force strategy. With their high speed and random movement, they scanned the whole map. Since they also didn't have to worry about reaching any Checkpoints, map boundaries also didn't matter to them, making them move even outside the area, due to their random directions and speed. Similar to the Pirates their points also increased fairly well over time. Considering that there are way more Boats than Pirates, and seeing that the Navy still holds up with the amount of points the Pirates gathered, one can conclude that most of them got captured by a single Navy unit. In the end, their efficiency with destroying all pirates, varied through each simulation. Their movement was way too random to have a set consistency in that regard.

![image](https://github.com/user-attachments/assets/adb9537b-cd48-4ec2-af6e-0a4c9129c213)
![image](https://github.com/user-attachments/assets/26fa37eb-9fa0-4d85-ae5a-537c18b878fb)
![image](https://github.com/user-attachments/assets/22353297-a8d7-47d2-812a-edc8a4686e97)

