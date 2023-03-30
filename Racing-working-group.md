The Racing Working Group was established to lead the development of the integration of Autoware.Universe to autonomous racing environments. This working group is open to anyone that is related to autonomous racing and provides knowledge in this field, including those who are not members of the Autoware Foundation.

# Working group leaders

* [Christian John](https://www.linkedin.com/in/christianjohn1/) (Tier.IV)
* [Zhijie Qiao](https://www.linkedin.com/in/zhijie-qiao-876b1514a/) (Autoware CoE @ UPenn)

# Working group goals

The goals of the Racing Working Group are:

1. Bring the Autoware.Universe autonomous driving software stack to autonomous race vehicles like the [F1TENTH racecar](https://f1tenth.org/), [Indy Autonomous Challenge (IAC) racecar](https://www.indyautonomouschallenge.com/), and [Autonomous Gokart](https://engineering.purdue.edu/evGrandPrix/autonomous/).
2. Create Simulation environments (race vehicles, race tracks) that enable virtual testing of autonomous racecars.  
3. Develop new algorithms for the Autoware.Universe software that operate an autonomous vehicle at at high speeds in racetrack environments. This includes the following:
    * Object detections for speeds up to 300 km/h
    * Visual localization methods for localize the vehicle on racetracks with little landmarks for speeds up to 300 km/h
    * Multi Vehicle path planning
4. Develop new algorithms for the Autoware.Universe software that operate an autonomous vehicle at the limits of handling at high speeds in adversarial scenarios. This includes the following:
    * Raceline generation (Minimum curvature, minimum time)
    * Behavior planner that reacts to race rules
    * High dynamic path planner for overtaking maneuvers hat high speeds and high accelerations
    * Multi vehicle Interaction and aggressive driving
    * Balancing safety and performance
5. Evaluate Autoware.Universe on high performance autonomous vehicles that operate on the limits of the vehicle dynamics at high speeds in adversarial scenarios.  
6. Create new small-scale hardware platforms (1:10 scale and 1:3 scale) that enable testing of Autoware.Universe and its functionalities faster than on classical passenger cars.
7. Create University training programs that will teach ROS2 and Autoware.Universe in the context of autonomous racing. These programs are open source and will provided on the openEDX platform [F1TENTH Courses](https://courses.f1tenth.org/dashboard).  
8. Provide support for international hackathons and racing events where small-scale vehicles race against each other.


# Current activities

* Hardware-F1Tenth: The Racing Working Group is currently working on the development of a newer version of the 1:10 scale vehicles. This includes an update from the Jetson Xavier computing devices to more flexible platforms and a resign of the mechatronic and sensing layout.
* Hardware-Gokart: The Racing Working Group is currently working on the development of a standardized 1:3 scale EV Autonomous gokart. This will complement the F1Tenth as a larger scale vehicle to support the testing of more complex modules and algorithms.
* Software-F1Tenth: The Racing Working Group is currently working on the development of the Autoware.Universe integration on the F1TENTH vehicle. This includes the development of all relevant ROS2 drivers for the F1TENTH vehicle (perception, localization, planning, control), the development of the Autoware.Universe interface for F1TENTh and the testing of Autoware.Universe on the vehicle.
* Software-Gokart: The Racing Working Group is currently working on the development of the Autoware.Universe integration on the autonomous gokart. This includes the development of all relevant ROS2 drivers for the gokart (perception, localization, planning, control), the development of a containerized environment, and the testing of Autoware.Universe on the vehicle.
* Software-IAC: The Racing Working Group is currently working on the development of the Autoware.Universe, particularly the perception module integration on the Indy Autonomous Challenge race car. Next competition will be held summer 2023 in Mozan, Italy.

# Ongoing Competitions
* [F1Tenth Competition CPS Week 2023](https://cps2023-race.f1tenth.org/): May 8th - 9th 2023, San Antonio, Texas USA.
* [F1Tenth Competition ICRA 2023](https://icra2023-race.f1tenth.org/): May 29th - June 1st 2023, Excel London, UK.
* [F1Tenth Competition IEEE IV 2023](https://iv2023-race.f1tenth.org/): June 4th - June 7th 2023, Anchorage, Alaska, USA.
* [Autonomous Karting Series](https://engineering.purdue.edu/evGrandPrix/): May 2023, West Lafayette, Indiana, USA.

# Results and Achievements:

* [F1TENTH vehicle as Standard Platform](https://f1tenth.org/build.html): We provide the Bill of Material and an in-depth build manual (slides, videos) to set up a small-scale autonomous racing vehicle. This vehicle is the standard testing platform for Autoware.Auto, is allowed to race in racing events and is the baseline for further developments.

* [Racing ODD Definition](https://drive.google.com/file/d/1ksGOQ9U5y19nQmZ5Vx73CHHhgTwFX2fq/view?usp=sharing): This file includes a high level definition of what we need to take care about when it comes to autonomous racing with Autoware.Universe . We define the possible physical infrastructures, operation limits, possible objects to detect etc. This is compliant to other Autoware.Universe ODDs and creates a machine readable file for the automatic generation of test scenarios. 

* [Racing in SVL Simulator](https://www.svlsimulator.com/): The SVL simulator enables the simulation of racing vehicles (F1TENTH, IAC racecar) as well es different racetrack environments (Indianapolis Motor Speedway, Indianapolis Motor Speedway 1:10 scale, DiY Robocar Circuit Launch)

* [EV Grand Prix](https://engineering.purdue.edu/evGrandPrix/): The first autonomous gokart competition held at Purdue University, West Lafayette with participants from top universities such as University of California San Diego, Georgia Tech, Purdue University, etc.

* Talks and Workshop: The topic of autonomous racing is increasing its popularity over time and different researchers organized workshops on this particular topic. You can see what is going in the community here:
  *  [1st Workshop on Autonomous Racing - ICRA 2021](https://linklab-uva.github.io/icra-autonomous-racing)
  *  [2nd Workshop on Autonomous Racing - ICRA 2022](https://icra2022.f1tenth.org/)
  *  [Autoware Workshop - IEEE MOST 2023](http://ieeemobility.org/2023/workshop.html)
  *  [Autoware Workshop - IEEE IV 2023](https://2023.ieee-iv.org/workshops/)
 
# Meeting minutes
See the discussions with the [Meeting:racing_wg](https://github.com/autowarefoundation/autoware/discussions/categories/working-group-meetings?discussions_q=category%3A%22Working+group+meetings%22+label%3A%22Meeting%3A+racing_wg%22) label 

* [2023/03/30](https://github.com/orgs/autowarefoundation/discussions/3388)
* [2023/03/16](https://github.com/orgs/autowarefoundation/discussions/3326)
* [2023/03/02](https://github.com/orgs/autowarefoundation/discussions/3296)
* [2023/02/16](https://github.com/orgs/autowarefoundation/discussions/3284)
* [2022/04/28](https://github.com/orgs/autowarefoundation/discussions/253)
* [2022/03/31](https://github.com/autowarefoundation/autoware/discussions/140)
* [2022/02/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20220210)
* [2022/02/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20220203)
* [2022/01/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20220127)
* [2022/01/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20220120)
* [2022/01/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20220113)
* [2021/11/04](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211104)
* [2021/10/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211014)
* [2021/10/07](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20211007)
* [2021/09/30](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210930)
* [2021/09/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210917)
* [2021/09/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210909)
* [2021/09/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210902)
* [2021/08/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210826)
* [2021/08/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-202108019)
* [2021/08/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210805)
* [2021/07/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/RacingWG-minutes-20210729)


# Get Started on Autonomous Racing

Autonomous Racing is a special application in the field of autonomous driving. Different researchers around the world developed algorithms for driving autonomously at the dynamic limits. To get started in the field of autonomous racing we are recommending the following literature and code repositories:

* [Autonomous Vehicles on the Edge: A Survey on Autonomous Vehicle Racing](https://arxiv.org/abs/2202.07008). This paper is the first-ever holistic survey on all the research that has happened in the field of autonomous racing. It provides a clear and structured overview on all the efforts in the field of software and hardware development. Look into this paper first to see what happened already and get and idea of the state of the art. In addition, a list of the papers can be found in this [Github Repository](https://github.com/JohannesBetz/AutonomousRacing_Literature)

* [Learn to Drive (and Race!) Autonomous Vehicles?](https://www.youtube.com/watch?v=cb2ogjrp6u4&list=PL7rtKJAz_mPfco1w8SBygmroa27TyFSLy&index=1). This education lecture was made for the Embedded Systems Week 2021 and gives a short introduction about Autonomous Driving and Racing. [Code is provided](https://github.com/f1tenth/ESweek2021_educationclassA3) for three different algorithms that will race an F1TENTH car in the F1TENTH gym.

* [What we can learn from autonomous racing?](https://www.researchgate.net/publication/327892743_What_can_we_learn_from_autonomous_level-5_motorsport_chassistech_plus). This paper gives a high-level overview why autonomous motorsport is interesting for R&D. This explains both the challenges and the opportunities we have by solving the problem of autonomous racing.

* [Optimal Raceline Generation](https://github.com/TUMFTM/global_racetrajectory_optimization). A racecar needs to follow an optimal raceline to be as fast as possible. This repository includes an optimization algorithm for a minim curvature and minimum time optimization.

* Racetrack Database: To run an autonomous vehicle on a racetrack you need to have data about the racetrack layout. We provide the racetrack layouts (2D representation) of international racetracks for normal scaled vehicle and 1:10 vehicles:
   * [Racetrack Database (Normal Scale)](https://github.com/TUMFTM/racetrack-database)
   * [Racetrack Database (1:10 Scale)](https://github.com/f1tenth/f1tenth_racetracks)

# How to participate

The Racing Working Group is meeting every Thursday virtually where you can join via Zoom. Have a look in the [Autoware Calender](https://calendar.google.com/calendar/u/0/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30@group.calendar.google.com&ctz=Asia/Tokyo) to get the times of the meeting.