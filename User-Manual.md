## Overview
Slime Farm is an evolution simulator. The simulation consists of a series of iterations where slime-like creatures forage for food. It uses a genetic algorithm to gradually change the population’s genes over several generations to eventually approach the optimal values that maximize foraging efficiency.

For each simulation, a new CSV file to output statistics to is created. The configuration for the simulation is recorded, along with the average, minimum, and maximum values for each gene calculated during each iteration.

## Configuration
_Note_: this information can also be viewed in app by pressing the help button next to the parameter.
- **Tiles X** - The number of tiles in the width of the environment. Range from 10 to 50. Each tile is 64x64 pixels in size.
- **Tiles Y** - The number of tiles in the height of the environment. Range from 10 to 50. Each tile is 64x64 pixels in size.
- **Population Size** - The number of slimes in the population. Range from 3 to 100.
- **Food Count** - The number of food pellets in each iteration. Range from 1 to 300.
- **Mutation Probability** - The probability that a gene mutation will occur during breeding. Range from 0.0
to 1.0.
- **Scenario** - Changes various properties of the simulation. Three different scenarios exist:
  - Scenario 1: a slime’s speed and vision radius are uncorrelated. Uses food collected as the fitness statistic.
  - Scenario 2: a slime’s speed and vision radius are inversely correlated. This means a speed value of x will equate to a vision radius of 255 - x. Uses food collected as the fitness statistic.
  - Scenario 3: a slime’s vision radius is fixed. Movement consumes energy, and energy is replenished when food is consumed. If a slime runs out of energy, it is removed from the iteration. Uses time in the iteration as the fitness statistic.
- **Vision Radius Value** - Exclusive to scenario 3. Determines the constant vision radius that is used. Range from 0 to 255.
- **Max Energy** - Exclusive to scenario 3. Determines the maximum amount of energy a slime will have. Range from 300 to 1000.
- **Energy Consumption Modifier** - Exclusive to scenario 3. Controls how much faster a slime of minimum speed will consume energy compared to a slime with maximum speed. Range from 1.0 to 10.0.
- **Simulation Mode** - Two simulation modes are available:
  - Infinite: The simulation will continue on the same trial until manually ended.
  - Finite: Fixed number of trials and iterations per trial. The simulation will terminate after all the trials have run.
- **Trial Length** - Exclusive to finite simulation mode. Defines the number of iterations in each trial.
- **Number of Trials** - Exclusive to finite simulation mode. Defines the number of trials that will run in the simulation.
- **Output Directory** - The directory on the file system where the statistics CSV will be stored.