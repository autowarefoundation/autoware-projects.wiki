## Choosing the CARLA version to use

There are currently two versions of CARLA actively maintained by the community:
- [CARLA 0.9.16](https://carla.org/2025/09/16/release-0.9.16/), based on Unreal Engine 4; and
- [CARLA 0.10.0](https://carla.org/2024/12/19/release-0.10.0/), based on Unreal Engine 5.

The advantages of 0.10.x include support for modern Unreal Engine features and greater out-of-the box visual fidelity thanks to the use of systems such as Nanite and Lumen. On the other hand, 0.10.x comes with greater resource usage and remains behind 0.9.x in terms of features implemented within the simulator itself. For a detailed comparison between those two version, please see the following document:

https://docs.google.com/spreadsheets/d/1eMcnUYIO-eED0LLs70I-Z-kpP3kOnx5wEQY3tIpd8J8/edit?gid=1299544423#gid=1299544423

### Status of porting of features to CARLA 0.10.x

The following issue has been set up to track the progress of migrating features of CARLA 0.9.x to CARLA 0.10.x:

https://github.com/carla-simulator/carla/issues/9583

Until the above is complete, the overall recommendation is to use CARLA 0.9.x as the more stable version, unless the visual improvements from 0.10.x are desired. In time it is expected that 0.10.x will catch up, and can therefore be considered as a long-term solution.

## Choosing the integration path with Autoware

| Integration method | CARLA 0.9.16 | CARLA 0.10.0 |
|---|---|---|
| Bridge | :white_check_mark: | :white_check_mark:  |
| Native ROS2 | :x: | :white_check_mark: |
