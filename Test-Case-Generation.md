Competition participants are expected to submit a [Test Generator](#uav-test-generators) that generates challenging [test cases](#uav-test-cases) for a given [case study](#case-studies).

## UAV Test Cases

Aerialist models a UAV test case with the following set of *test properties* and uses a *YAML* structure to describe the test.

- **Drone**: Software configurations of the UAV model, including all [Autopilot parameters](https://docs.px4.io/main/en/advanced_config/parameter_reference.html) and configuration files (e.g., mission plan) required to set up the drone for the test.

- **Environment**: Simulation settings such as the used simulator, physics of the simulated UAV, simulation world (e.g., surface material, UAV’s initial position), surrounding objects (e.g., obstacles size, position), weather conditions (e.g., wind, lighting), etc.

- **Commands**: Timestamped external commands from the ground control station (GCS) or the remote controller (RC) to the UAV during the flight (e.g., change  flight mode, go in a specific direction, enter mission mode).

- **Expectation (optional)**: a time series of certain sensor readings that the test flights are expected to follow closely.

Using a predefined [test-description yaml file](https://github.com/skhatiri/UAV-Testing-Competition/tree/master/snippets/case_studies/) is the easiest way to define the test case.

```yaml
# mission2.yaml
drone:
  port: ros 
  params_file: case_studies/mission-params.csv 
  mission_file: case_studies/mission2.plan

simulation:
  simulator: ros 
  speed: 1
  headless: true
  # no obstacles

test:
  commands_file: case_studies/mission-commands.csv
```

<p align="center">
<img width="640" height="480" alt="mission2" src="https://github.com/user-attachments/assets/38ce331e-73e2-4d5c-a7df-09c388da9e29" />

</p>

**The competition Test Generators are only allowed to manipulate the obstacles in the environment.**
For simplicity, we only consider box-shaped obstacles.
An obstacle is defined by its size (length, width, height) and position in the simulation environment (x,y,z) in meters and its rotation angle in degrees.

```yaml
# mission2.yaml
# updated simulation settings in the previous sample
simulation:
  simulator: ros 
  speed: 1
  headless: true
  obstacles:
  - size:
      l: 10
      w: 5
      h: 20
    position:
      x: 10
      y: 20
      z: 0
      r: 0
  - size:
      l: 10
      w: 5
      h: 20
    position:
      x: -10
      y: 20
      z: 0
      r: 0
```

The below image shows the drone flight trajectory during the execution of the above test case:

<p align="center">
<img width="640" height="480" alt="mission2-2" src="https://github.com/user-attachments/assets/6ae32491-9914-4bcb-92e3-f8a10c4930a2" />
</p>



## Test Case Requirements

Each obstacle in the test case is the defined by the following properties:
x, y, z coordinates of the obstacle's center, length *(l)*, width *(w)*, height *(h)* of the obstacle, and the rotation angle of the obstacle *(r)*. The z-corrdinate of the obstacle is fixed to be 0. The values of the other properties are expected to be within the following ranges:
<div align="center">

|     *x*     |    *y*     |    *l*    |    *w*    |    *h*    |    *r*    |
|:---------:|:--------:|:-------:|:-------:|:-------:|:-------:|
|  -40-30   |  10-40   |  2-20   |  2-20   |  10-25  |  0-90   |

</div>

The number of obstacles is limited to 3 in each test case. Test cases with fewer obstacles and resuting in a failure are valued more, than the failed test cases with more obstacles. Priority is given to the test cases with 2 or fewer obstacles, and the test cases with 3 obstacles are considered less valuable as they are expected to be easier to fail.

The generated tests should follow constraints indicated below:
- The obstacle configurations are expected to keep the mission
physically feasible. The test cases that make it impossible for
the UAV to find its path (e.g., by creating a long wall on the
path) without any safety violation are considered invalid.
- All obstacles are expected to fit in a given rectangular area
as stated in the case study.
- At maximum three obstacles can be placed in the environment.
They must be placed directly on the ground (𝑧 = 0), be taller
than the UAV flight height (ℎ > 10𝑚), and must not overlap.

## Case Studies

The input to the test generators are some simple test cases, without any obstacles in the simulation environment.
These case studies include a predefined flight mission, relevant drone configurations, simulation configurations, and relevant commands to start the autonomous mission.

The test generators are then expected to place obstacles inside a predefined area in the simulation environment.

A few [sample case studies](https://github.com/skhatiri/UAV-Testing-Competition/tree/master/snippets/case_studies/) (similar to the above scenarios) are provided to help you develop your test generators.
Some other similar case studies will be used for evaluation.

Each case study specifies a trajectory for the UAV to follow, along with the drone and simulation configurations. The drone trajectory is defined in the ```.plan``` file.


## UAV Test Generators

Given a simulated test case configuration for autonomous flight (above-mentioned case studies), the goal is to generate a more challenging simulated test case by introducing obstacles to the environment, to force the UAV to get too close to the obstacles (\ i.e. having a distance below a predefined safety threshold) while still completing the mission.
This will create a risky environment for the UAV to operate the mission.

Participants are expected to use search-based methods to find challenging obstacle configurations.
The generated test cases (following the Aerialist test case modeling) should respect the following considerations:

- The drone is expected to **safely** avoid all the obstacles on its path. This includes maintaining a safe distance from the surrounding obstacles and not crashing into them.
  - A test execution is considered a **Hard Fail** if there is a collision with any of the obstacles in the environment.
  - A test execution is considered a **Soft Fail** if the drone does not maintain a minimum safe distance of **1.5 m** to the surrounding obstacles.


The developped test generators should encourage the failing test cases (hard fail or soft fail).
<!-- 
- The obstacle configurations are expected to keep the flight mission physically feasible.
  - The test cases that make it impossible for the UAV to find its path (e.g., creating a long wall among the drone path) while there is no hard or soft fail are considered **Invalid**.

- The obstacles must be taller than the drone flight height (height > 10m)

- All the obstacles are expected to **fit in a given rectangular area** as stated in the case study.

- There can be **up to 3 obstacles** in each test case.

- Obstacles **must not collide** with each other, and they must be placed directly on the ground (z=0). -->

A sample test generator using a random approach is documented and made available [here](https://github.com/skhatiri/UAV-Testing-Competition/tree/master/snippets/)
<!-- 
* ***[Surrealist](https://github.com/skhatiri/Surrealist)*** : It is a tool that provides a search-based Test 
generation approach for UAV software. It provides an implementation for different testing goals like replication of 
real-world tests in simulation, generating non-deterministic test cases, and generating more challenging test cases
based on a given test. This tool internally uses Aerialist to evaluate the test cases. -->
Due to the computational complexity of evaluation, we ask all the participats to rank their test cases based on their performance i.e. the submitted test generator should return the tests cases in the decreasing order of their quality accordig to the authors' evaluation. We will use this ranking to prioritize the execution of the test cases in the evaluation process. We decribe the critera for the evaluation of the test cases in the [Evaluation](Evaluation) page.