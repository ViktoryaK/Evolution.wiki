# Rules and logic
Evolution is a complicated process driven by many rules and factors. We took the most important and basic ones and simplified them. Yet the overall scheme remains complex and has taken a lot of time and effort to think through. <br />
### Energy
As already mentioned, there are two species: predators (the red ones) and preys (the green ones). Hunters receive energy from eating greens, which on the contrary, obtain energy from sunlight during photosynthesis. Energy is one of the most crucial factors. While moving, each organism consumes several units of energy. If a hunter's energy level is lower than a specific number, an organism just stops moving, but providing there is a prey at a short distance, it will still eat it. The same for greens with a slight difference: when they do not have enough energy, they stop moving to receive some due to photosynthesis (the closer to the upper side, the more energy they get because there is more sunlight). If the energy level is negative or zero, then both species die. 
### Direction of movement
The direction is embedded in the genome during the organism's creation, as well as its initial position, the position of the closest enemy and numbers that determine in which direction the creature will tend to move. By their nature, greens tend to move up because there is more light, consequently, they can get more energy there.
### Reproducing
At the end of a life cycle, organisms leave offspring, from 2 to 4. Still, not all of them manage to find a pair. If there isn't an organism of the same species at a certain distance, a creature will not be able to reproduce.
### Mutations
Mutations also play an important role in population development and genome diversity. A certain percentage of the probability of the offspring's genome being changed is set. In our case, it is 5%.
# Brain structure
When each creature is randomly created, it receives a set of genes that consists of eighteen numbers. Each will affect the creature's behavior, decisions and actions. <br />
Below you can see a finite-state machine that represents brain structure.
<p align="center">
  <img 
    width="300"
    height="300"
    src="https://user-images.githubusercontent.com/91615687/172058743-b2bd0af5-e7b6-4ddd-9c2e-44bb7f438127.png"
  >
</p>
![brain](https://user-images.githubusercontent.com/91615687/172058743-b2bd0af5-e7b6-4ddd-9c2e-44bb7f438127.png)
