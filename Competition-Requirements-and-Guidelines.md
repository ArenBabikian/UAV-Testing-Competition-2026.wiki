## Getting started
Please read one of the two reports of the previous edition ([SBFT@ICSE](/reports/UAV_Competition_SBFT_2025.pdf), [ICST](reports/UAV_Competition_ICST_2025.pdf)) in detail to gain a better understanding of the competition guidelines, evaluation criteria, and process. Some details may vary in the new edition (e.g., the evaluation metrics).

## Submission Requirements

### Test Generator Requirements

We ask all the competition participants to follow the following requirements and guidelines while developing their approach. This will make sure that we can adequately run and evaluate your approach.

**Note that the sample code available [here](../snippets/) already fulfills these requirements. If you base your code on the same structure, you probably do not need any customization.**

#### Command Line Interface

- All test generators _must_ implement a **Command Line Interface** with the exact interface as [cli.py](../snippets/cli.py). Your test generator must be runnable with the following command given the case study file and budget:

    `python3 cli.py generate case_studies/mission1.yaml 100`

- The expected output of the test generators is **a list of challenging test cases** found during the generation process stored in an specific folder.
  - You should only list the test cases that you want us to evaluate your approach with. e.g., you should not report the intermediate test cases that are safe and passing, which led your algorithm to the final failing scenarios.  
  - The test cases (`.yaml` files), as well as their simulation flight logs (`.ulg` files) and flight plots should be copied to a new folder (e.g., `results/generated-1/`) and the address should be _printed in the output of the CLI_.
  - **Check [cli.py](../snippets/cli.py) for a sample implementation.** You are strongly advised to use it as reference, and just update it to use your own code instead of the sample test generator.

#### Test Execution

- All test generators _must_ be built on top of the functionalities available in the [TestCase](../snippets/testcase.py) class. This will make sure we can easily run your code in our evaluation infrastructure.
  - Specifically, make sure to integrate the exact same options (see `execute()`) to change the test execution agent (local,docker,k8s) with an environment variable. We will use our own Kubernetes cluster to run the simulations.
  - If you build on top of the given [TestCase](../snippets/testcase.py) class, you do not need to worry about the details.
- It could be possible that some of the test executions are problematic and does not yield to a proper logfile (trajectory). You are required to handle such exceptions within your code, as the sample [random generator](../snippets/random_generator.py).

#### Docker Image

- All test generators _must_ be dockerized with all the required dependencies.
  - We provide a sample [Dockerfile](../snippets/Dockerfile) that already implements all the required steps for easily creating a docker image for our sample test generator.
  - This should already work for your customized code as well if placed in the same folder.
  - You can update [requirements.txt](../snippets/requirements.txt) to include your specific dependencies.

### Submission Guideline  

- You should fork this repository and integrate your code.
- Make sure the CLI is alligned with the above guideline.
- Make sure the Dockerfile works and your code behaves as expected using the built docker image.
- Update the [readme file](../snippets/README.md) with a short description of your code, running examples and list of authors (Name, Surname, Email, Affiliation).
- To submit your test generator, you should send a link to your fork in an email to the [competition organizers](../README.md#contacts). If it is a private repository, make sure to also invite [@skhatiri](https://github.com/skhatiri) to the repository.
- Alternatively, you can send us a compressed folder with the same structure.
- We will contact you if we need help running your code.

As always, feel free to use the [discussion section]((https://github.com/skhatiri/UAV-Testing-Competition/discussions)) or contact the organizers to ask your questions.


## Evaluation

The efficacy of the test generators will be assessed based on two crucial metrics: _the number of failed cases_
and _the diversity of the test scenarios_.
The first metric, the number of failed cases, serves as a straightforward indicator of the test's ability to uncover system weaknesses.
A higher number of failures signifies a more effective test generator in this context.

However, it is equally essential to consider the diversity of test cases.
Diversifying the test scenarios is critical as it helps ensure that a wide spectrum of potential vulnerabilities is
explored. The more varied the test cases, the greater the likelihood of identifying hidden flaws and edge cases that
might otherwise go undetected.

The following metrics will be used to evaluate the tests generated by the tools developed:

- Fault Detection (Test Failure): The test cases will be evaluated for fault detection.
- Testing Budget: A testing budget will be allocated to generate the test cases.
- Test Diversity: Diversity in the test will be valued more.
- Simplicity: Faults found in less complicated environments (fewer obstacles) will be valued more.


During the the evaluation, the test cases generated by participants will be first checked for compliance with the competition rules (e.g., allowed
obstacle area, obstacle size). Each valid test case was then executed
(simulated) 5 times to minimize non-determinism effects and all of
the executions will be scored independently based on the minimum
distance of the drone to the obstacles (min_dist) during the flight
The score for each simulation will be determined using the following criteria based on `min_dist`:


<p align="center">
  <img src="snippets/case_studies/test_points.png" width="300" />
</p>

The final score for the test will be calculated based on the average score (*```point(sim)```*) obtained over the 5 runs, the number of obstacles in the test case and the average test execution time.

To encourage test diversity and ensure fairness in the scoring,
too similar test cases will be penalized. Two test cases are considered
too similar if their flight trajectories are almost identical, calculated
using the Dynamic Time Warping (DTW) distance of their average
trajectories (among the 5 simulations). The penalty term for similarity (```sim_pen```) is calculated as follows:

<p align="center">
  <img src="snippets/case_studies/sim_pen.png" width="250" />
</p>

The final score for all the tests generated will be multiplied by this similarity penalty term.



<!-- ***In order to rank the generated tests, We will run 10 times the final test for evaluation
Fault Detection Probability.***

- Tools are allocated a predetermined budget for test execution. This budget represents the overall count of simulated
test executions.

- When a single test case is concurrently simulated 5 or 10 times, it draws upon 5 or 10 executions from the budget.

- Developers are responsible for optimizing the utilization of this allocated budget. -->

<!-- ### Baselines

To establish a baseline for evaluating the test generators, [Surrealist](https://github.com/skhatiri/surrealist) will be employed.
The test cases generated by the competitors will be evaluated against the tests generated by Surrealist.

Surrealist, serving as the benchmark test generator, will provide a reference point against which the competitors' test cases can be compared.
This ensures a fair and comprehensive evaluation of the generated tests, allowing for a well-informed assessment of their quality and effectiveness in identifying vulnerabilities within the PX4 avoidance system. -->