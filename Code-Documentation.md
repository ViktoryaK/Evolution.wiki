## brain.py
The module contains simulation logic and consists of two classes: State and Brain. Here phage's genome is created.
## map.py
The cycle of a simulation. Performs phages' actions, processes different generations, and reproduces the phages. Checks compliance with the rules, and controls the amount of phages by cutting the extra ones.
## reproducing.py
Receives a list of organisms of the same species and divides them into pairs. Each of the eighteen numbers from parents' genomes is taken, added, and divided by two. This genome is passed to the offspring.
## visualisation.py
A list of organisms of each generation is passed to the image and then video is created.
## phage.py
Contains classes Phage and HunterPhage with ChloroPhage that inherit from Phage.
## transform_to_file.py
Writes to a file the final state of the simulation, which allows continuing the simulation from the given state.