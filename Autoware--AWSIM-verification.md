> :warning: The page is in Work in Progress

Autoware/AWSIM verification aims to establish a procedure for Autoware and AWSIM testing. The tests evaluate the features of the following Autoware components:
- [Sensing](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/sensing/) & [Perception](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/perception/)
- [Localization](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/perception/) & [Mapping](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/map/)
- [Planning](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/planning/) & [Control](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/control/)

---
The [scenario_simulator_v2](https://github.com/tier4/scenario_simulator_v2) is used for tests execution. 
The tests are created in [OpenScenario](https://releases.asam.net/OpenSCENARIO/1.0.0/ASAM_OpenSCENARIO_BS-1-2_User-Guide_V1-0-0.html) format.
> :warning: scenario_simulator_v2 will support AWSIM simulation in next realeases

The list of tests can be found [here](https://docs.google.com/spreadsheets/d/1WqcU0fPepVea-U89tJd-lxoP8H_HLyHyvZ7JXfyqI_M/edit#gid=0) [WIP]

The scenarios are available in (link to repo) [WIP]
> TODO: create repo for OpenScenario tests

---
For tests purposes is used
- [Autoware](https://github.com/autowarefoundation/autoware/tree/awsim-stable) on `awsim-stable` branch
- [AWSIM](https://github.com/tier4/AWSIM) on `main` branch
- [Nishinjuku map](https://github.com/tier4/AWSIM/releases/download/v1.1.0/nishishinjuku_autoware_map.zip)

