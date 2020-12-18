## Overview
Slime Farm is an evolution simulator. The simulation consists of a series of iterations where slime-like creatures forage for food. It uses a genetic algorithm to gradually change the population’s genes over several generations to eventually approach the optimal values that maximize foraging efficiency.

Each iteration, the slimes and food will be randomly placed in the environment. Slimes will randomly wander around the environment until a food pellet enters its vision circle. Once this occurs, it will pathfind to it and collect it. A slime's speed and radius of its vision circle are controlled by genes, which are used in the genetic algorithm.

For each simulation, a new CSV file to output statistics to is created. The configuration for the simulation is recorded, along with the average, minimum, and maximum values for each gene calculated during each iteration.

## GUI and Controls

The GUI renders the slimes foraging each iteration. A slime is coloured based on its speed value
using a colour ramp from red to purple. The slime’s vision circle is also rendered to make it clear what
exactly the slime can see. This circle is coloured similarly to the slime, but using the vision radius value
instead of the speed value.

A camera can be used to navigate the environment. Scrolling with the mouse wheel zooms in and out, and clicking with the mouse wheel and dragging can be used to pan around the environment.

Pressing the plus key will double the game speed, and pressing the minus key will half the game speed. The slowest speed is 1x and the fastest speed is 16x. Pressing the ”P” key at any time will pause the simulation until it is pressed again or the speed is adjusted.

The side panel can be toggled by clicking on the left side with the arrow icon. This panel includes UI components for adjusting the configuration. At the bottom of the panel is a button to start a new simulation using the configuration. When the simulation is running, the menu can still be opened, but all of the components will be made uneditable. The start simulation button will be turned into an end simulation button and can be used to manually end the simulation at any time.

## Configuration
_Note_: this information can also be viewed in app by pressing the help button next to the parameter.
- **Setting** - Changes the floor tiles used. The change is purely aesthetic.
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