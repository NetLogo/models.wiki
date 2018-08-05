# Changes since previous release

Revised Sample Models:
- Blood Sugar Regulation: minor info tab updates.
- Rebellion: minor color scheme adjustments for accessibility.
- Rock Paper Scissors: moved to the top-level of the `Biology` folder.

Revised HubNet Models:
- Disease Doctors HubNet: shape for doctors updated for accessibility.

Revised Code Example:
- LS Parent Example: renamed `setup-models` button.

# 5.3.1

NetLogo 5.3.1 includes a significant number of revised and improved models.

There are also two new folders under Sample Models: a Psychology folder (that includes the new Piaget-Vygotsky Game model) and a Philosophy folder (that includes the new Signaling Game model).

New models:
- BeeSmart HubNethttps://github.com/NetLogo/NetLogo/wiki/Release-notes
- Piaget-Vygotsky Game
- Signaling Game

Revised Sample Models:
- Artificial Neural Net - Multilayer: improved code formatting, improved info tab
- Bank Reserves: updated info tab   
- BeeSmart Hive Finding: improved interface
- Birthdays: updated code comment and info tab
- Bug Hunt Camouflage: improved code
- Bug Hunt Speeds: improved interface, improved code
- Climate Change: improved code
- Diprotic Acid: moved plotting code to plot
- Disease Solo: improved code
- Fireflies: improved info tab
- Fireworks: improved code, improved info tab formatting, fixed typo
- Flocking: improved code
- Geometron Top-Down: improved code, fixed runtime error
- Gravitation: improved code
- Honeycomb: improved code
- Hotelling's Law: improved code
- Ising: improved info tab
- Mandelbrot: improved code
- Muscle Development: fixed typos
- Oil Cartel Alternate HubNet: improved code
- Pac-Man Level Editor: improved code, fixed runtime error
- Pac-Man: improved code
- Partition Perms Distrib: improved code
- Paths: improved code, new feature to show patch popularity
- Rumor Mill: updated info tab
- Scatter: moved plotting code to plot 
- Segregation: improved interface
- Shepherds: updated sheep shapes
- Simulated Annealing: moved plotting code to plot
- Strong Acid: moved plotting code to plot
- Tetris: improved code
- Traffic Intersection: improved code
- Turbulence: updated info tab
- Virus: updated info tab
- Voronoi - Emergent: improved code
- Weak Acid: moved plotting code to plot
- Wealth Distribution: improved info tab
- Wolf Sheep Predation (Docked Hybrid): improved code formatting, updated wolf and sheep shapes
- Wolf Sheep Predation (System Dynamics): improved code formatting
- Wolf Sheep Stride Inheritance: updated wolf and sheep shapes

Revised Alternative Visualizations Models:
- Flocking - Alternative Visualizations: improved code
- Virus - Alternative Visualization: updated info tab
- Virus - Circle Visualization: updated info tab

Revised 3D Models:
- Fireworks 3D: improved code
- Flocking 3D: improved code
- Flocking 3D Alternate: improved code

Revised HubNet Activities:
- Bird Breeders: fixed runtime error
- Bug Hunters Camouflage HubNet: the original "one region" version of that model is back under the name "Bug Hunters Camouflage HubNet". The "two regions" version has been renamed "Bug Hunters Adaptations HubNet".
- Prisoners Dilemma HubNet: fixed error in testing of user strategies
- Sampler HubNet: improved code
- Walking HubNet: improved code

Revised Curricular Models:
- 4 Block (two) Stalagmites: improved code
- 4 Block Stalagmites: improved code, improved interface
- 4 Blocks: improved code
- Connected Chemistry 1 Bike Tire: improved interface, improved code
- Current in a Wire: improved code
- Current in a Wire: moved plotting code to plot
- DNA Replication Fork: improved code
- epiDEM Basic: improved code and info tab
- epiDEM Travel and Control: improved code and info tab
- Equidistant Probability: improved code
- Expected Value Advanced: fixed runtime error
- Expected Value: improved code
- Red Queen: moved plotting code to plot
- Series Circuit: improved code
- Series Circuit: moved plotting code to plot
- Urban Suite - Awareness: improved code formatting and plotting code
- Urban Suite - Economic Disparity: moved plotting code to plot
- Urban Suite - Economic Disparity: updated info tab  
- Urban Suite - Pollution: improved code and info tab
- Urban Suite - Positive Feedback: moved plotting code to plot
- Urban Suite - Structure from Randomness 1: moved plotting code to plot
- Urban Suite - Tijuana Bordertowns: improved code

Code Examples
- Ants (Perspective Demo): improved code
- Ask Ordering Example: converted to tick-based updates
- Flocking (Perspective Demo): improved code
- Matrix Example: fixed output widget font size
- Patch Clusters Example: improved code
- Random Seed Example: improved code
- Termites (Perspective Demo): improved code
- Tie System Example: improved code

All models:
- Disabled buttons until ticks start when they were causing runtime errors
- Widened notes that were truncated in the interface tab on Linux
- Shortened lines of code longer than 170 characters

# 5.3.0

The primary reason for this release was to update NetLogo to work with Java 8. Beyond that, there were no major changes.

# 5.2.1

The models library has been upgraded in 5.2.1. In particular, for users of the "Introduction to Agent-Based Modeling" textbook by Wilensky and Rand, the library contains the latest versions of the textbook models and the code corresponds with the second printing of the textbook.

Revised Sample Models:
- Altruism: improved info tab
- Ant Lines: improved code
- Artificial Anasazi: changed default map view to "zones"
- Chemical Equilibrium: adjusted color scheme for color blindness
- Cooperation: improved info tab
- Daisyworld: fixed slider display
- Divide the Cake: improved info tab
- Heat Diffusion: improved info tab
- Hydrogen Diffusion 3D: moved plotting code to plot, improved code formatting, and fixed truncated labels on Linux
- Lennard-Jones: improved code
- N-Bodies: improved info tab
- PD Basic Evolutionary: disabled GO until ticks start
- Sandpile, Robby the Robot: fixed broken CC0 image in info tab
- Segregation: improved info tab
- Simple Kinetics 2 and 3: improved info tab
- Traffic Grid, GridLock HubNet, GridLock HubNet Alternate: prevented runtime error with speed limit of zero

Revised Curricular Models:
- 4 Block Stalagmites: fixed runtime error
- 4 Block Two Stalagmites: improved info tab; fixed runtime error
- Bug Hunt Disruptions: fixed runtime error
- Bug Hunter Competition HubNet: fixed compilation error
- Fish Spotters HubNet: now uses new version of `approximate-hsb`
- Ising: improved interface and improved view updates speed
- Tijuana Bordertowns: removed deprecated primitives, improved code
- Urban Suite - Tijuana Bordertowns: fixed runtime error

Revised Code Examples:
- Lottery Example: now plotting mean number of wins per turtle size
- Myself Example: converted turtle buttons to observer buttons
- Network Import Example: added note regarding Networks extension in info tab

Revised IABM Textbook models:
* Chapter 2:
  - Simple Economy: improved histogram plot
* Chapter 3:
  - Fire Simple Extension 2 and 3: updated with revised code from the textbook
  - Segregation Simple, 1, 2 and 3: improved code
* Chapter 5:
  - Agentset Efficiency: now using different labels for green patches in `go-2`
  - Preferential Attachment Simple: added degree distribution plot; improved coloring, code and into tab, and interface layout
  - Random Network: added `reset-ticks` in `setup` to enable buttons, turned off world wrapping
  - Traffic Basic Adaptive: improved the main algorithm
* Chapter 8:
  - Run Example: added `reset-ticks` in `setup` to enable buttons
  - Traffic Grid Goal: prevented potential runtime error with speed limit of zero

New IABM Textbook model:
- Traffic Basic Adaptive Individuals: a solution to exploration 20 from chapter 5

All models:
- Fixed broken URLs in info tabs
- Fixed typos
- Stripped trailing whitespace in code and info tabs
- Converted many models to tick-based updates: Sierpinski Simple 3D, Ask Ordering Example, Box Drawing Example, Breed Procedures Example, Case Conversion Example, Color Chart Example, File Input Example, HSB and RGB Example, Info Tab Example, Link Breeds Example, Link Lattice Example, Matrix Example, Moore & Von Neumann Example, Neighborhoods Example, Network Import Example, One Turtle Per Patch Example, Patch Clusters Example, Profiler Example, Random Seed Example, Scatter Example, GasLab with Sound, Musical Phrase Example, Percussion Workbench, Table Example, Transparency Example, User Interaction Example, Sound Workbench, CC Atmosphere, CC Rusting Reaction, 4 Blocks Stalagmites, 4 Block Two Stalagmites, Run Result Example, Simple Viral Marketing, Optical Illusions, BeeSmart - Hive Finding, Merge Sort, PD Basic.

# 5.2.0

NetLogo 5.2 has a wealth of new and revised models.

New models:
- Artificial Anasazi
- Bacteria Food Hunt
- Bacteria Hunt Speeds
- BeeSmart - Hive Finding
- Bug Hunt Disruptions
- Bug Hunt Environmental Changes
- Bug Hunt Predators and Invasive Species - Two Regions
- Hydrogen Diffusion 3D
- Lennard-Jones
- Paths

There are 46 new models in the new IABM Textbook folder. These models are used in the new textbook by Wilensky and Rand.
- Turtles Circling Simple
- Ants Simple
- Heroes and Cowards
- Life Simple
- Simple Economy
- 4 DLA extensions
- 4 El Farol Extensions
- 4 Fire Extensions
- 4 Segregation Extensions
- 5 Wolf Sheep Extensions
- Agentset Efficiency
- Agentset Ordering
- Communication-T-T Network Example
- Preferential Attachment Simple
- Random Network
- Traffic Basic Adaptive
- Traffic Basic Utility
- Traffic Grid Goal
- Spread of Disease
- Voting Component Verification
- Voting Sensitivity Analysis
- Arduino Example
- Disease With Android Avoidance HubNet
- Example HubNet
- Run Example
- Run Result Example
- Simple Machine Learning
- Simple Viral Marketing
- Ticket Sales
- Sandpile Simple

There are 5 new models in the new Alternate Visualizations folder:
- Ethnocentrism - Alternative Visualization
- Flocking - Alternative Visualizations
- Heat Diffusion - Alternative visualization
- Virus - Alternative Visualization
- Virus - Circle Visualization

Promoted models (no longer unverified):
- Honeycomb
- Minority Game
- Oil Cartel

Revised models:
- AIDS: fixed probability in infection procedure
- Bug Hunters Camouflage: improved code and info tab
- CC Reversible Reaction: fixed bug in hydrogen setup
- Climate Change: corrected info tab
- Connected Chemistry: all models now have the same variable names
- DaisyWorld: updated link in info tab
- El Farol: improved comments and info tab
- Ethnocentrism: corrected  info tab and updated GUI
- Fireflies: improved visualization
- Gas Lab 2nd Law: revised a plot
- HSB code example: now uses new primitives
- Life 3D: updated visualization
- Prisoners Dilemma - HubNet: corrected  info tab
- Segregation: revised visualization, code and info tab
- Series Circuit: updated info tab
- Slime: Improved visualization
- Tabonuco Yagrumo Hybrid: updated info tab
- Tabonuco Yagrumo: updated info tab
- Virus: revised code and info tab
- Wolf Sheep Predation: refined info tab

New and Revised Code examples:
- GasLab With Sound: updated info tab
- GoGoMonitor: updated for new gogo extension
- GoGoMonitorSerial: updated for new gogo-serial extension
- GoGoMonitorSimple: updated for new gogo extension
- GoGoMonitorSimpleSerial: updated for new gogo-serial extension
- HSB and RGB Example: updated for new primitives
- Many Regions Example: new code example
- Mouse Example: now uses tick-based updates
- Palette Example: new code example

All HubNet models are now listed in the HubNet Activities folder.

# 5.1

Improved Models:

* Ants
* Connected Chemistry 7 Ideal Gas Law — no longer contains "dark particles”
* Life 3D
* Fireflies
* Conic Sections 2

New Model:
* K-Means Clustering

# 5.0.5

Improved models:

* Artificial Neural Net - Multilayer
* Connected Chemistry curricular models
* Dining Philosophers
* DNA Protein Synthesis
* File Input Example
* File Output Example
* Giant Component
* Intersecting Links Example
* Membrane Formation
* Party
* Preferential Attachment
* Sample Stalagmite
* Traffic Basic
* Traffic Grid
* Traffic Two Lanes
* Virus (Biology)
* Wolf Sheep Predation

# 5.0.4

New Models:
* Biology: Membrane Formation
* Math: Voronoi - Emergent

Promoted / Majorly Improved Models:
* Artificial Neural Net (now named "Artificial Neural Net - Multilayer")
* Chemical Equilibrium
* Dice
* Grain Growth
* Hotelling's Law
* Sandpile

Minorly Improved Models:
* AIDS
* Bird Breeders
* Bug Hunters Camouflage
* Bug Hunters Competition
* Perceptron (now named "Artificial Neural Net - Perceptron")
* Simple Kinetics 1

# 5.0.3

* Oil Cartel: fix so plots in clients work
* Unverified models reviewed and updated to Sample Models: Flocking Vee Formations, GasLab Circular Particles, Language Change, Perceptron
* new BEAGLE Evolution models: DNA Protein Synthesis
* new Connected Chemistry model: Reversible Reaction

# 5.0.2

* new BEAGLE Evolution models: DNA Replication Fork, Fish Spotters
* new Connected Chemistry models: Gas Combustion, Rusting Reaction,
Solid Combustion

# 5.0.1

* new social science model: Hotelling's Law
* new BEAGLE Evolution models: Bird Breeders, Bug Hunters Competition,
  Critter Designers, Fish Tank Genetic Drift

# 5.0

- new Sample Models: Sandpile, Lightning, Osmotic Pressure,
Robby the Robot, Preferential Attachment 3D
- new Curricular Models: Bug Hunt Consumers, Bug Hunt Predators
and Invasive Species, Plant Speciation, epiDEM Basic, epiDEM
Travel and Control, Connected Chemistry Atmosphere
- new Code Examples: Info Tab Example, GoGoMonitorSimple