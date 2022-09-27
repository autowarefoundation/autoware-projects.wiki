Autoware Mapping WG is responsible for all activities related to creating and sharing details of mapping hardware systems, mapping software packages, creating point cloud maps and HD-Maps for the selected ODDs, sensor calibration techniques for Lidar, GNSS/INS, Camera and aligning with members who have experience in the field and encouraging sharing of knowledge in the related technologies.

The group’s main goal is to improve the current mapping pipeline and support companies who are new to this domain for them to deploy autonomous vehicles using Autoware software. 

The WG is open to anyone who wants to contribute and learn AV mapping technologies.

# Working group leaders

The WG doesn't have a leader yet. The meetings are held by Armağan Arslan (Leo Drive). Candidate leaders are listed below:
- Mert Yavuz (Adastec)
- MapIV (Yuki Kitsukawa)
- Tomtom

# Working group goals

Mapping Working Group has divided its goals into 4 categories w.r.t. their priorities to be developed as Short, Mid, Long & Strech Goals. The mapping WG proposal presentation could be viewed here: [Mapping-WG Proposal](https://docs.google.com/presentation/d/1gWsj48LfvQ-2bYiqZlUNW5OSlGziUtGWsZcHMyncTXQ/edit#slide=id.g14643629316_0_132).

## Short Term Goals

- Comparison of the ready open source tools and choosing or preferring a tool and giving support for one tool and creating tutorial [map documentation](https://autowarefoundation.github.io/autoware-documentation/main/how-to-guides/creating-maps-for-autoware/#creating-a-point-cloud-map)
- Creating documentation for software and hardware tested/used by members as a reference to update the architecture page accordingly. [map architecture](https://autowarefoundation.github.io/autoware-documentation/main/design/autoware-architecture/map/)

- Add geo-referencing to NDT Mapping (any other open source tool) so that separate maps could be added to each other to create large area point cloud maps
- [Dynamic map loading](https://github.com/autowarefoundation/autoware/discussions/2812)

## Mid-Term Goals
- Test the calibration techniques of IMU-Camera-Lidar, further develop or use the techniques for mapping
[Related Issue](https://github.com/orgs/autowarefoundation/discussions/2727)
- Remove all the vehicles & pedestrians from the point cloud map using perception
    - [Dynamic point remover](https://github.com/irapkaist/removert) 
    - [4DMOS](https://github.com/PRBonn/4DMOS)
- Add camera feature-based mapping & localization techniques

## Long-Term Goals
- Integrate [Eagleye](https://github.com/MapIV/eagleye) into Autoware to improve the ndt-based localization GNSS/INS-based localization 
- Implement ortho-image map loader into Autoware to integrate [Hawkeye](https://github.com/MapIV/hawkeye)
- Test and develop mapping techniques to be used for localization in [highway/high speed](https://www.semanticscholar.org/paper/L3-Net%3A-Towards-Learning-Based-LiDAR-Localization-Lu-Zhou/0df81be86926562d02048755e11ca7a6582aa6c5)
- Development & Support for Autoware to use commercial (e.g. Tomtom) or other open source formats like [opendrive](https://gitlab.lrz.de/tum-cps/commonroad-scenario-designer)
- Create semi-Automatic HD-Mapping
- Developing Eagleeye to be used for post-processing to be used for Mobile Mapping System (MMS)
- Create mapping software which uses RTK GNSS/INS and fuses NDT Mapping for geo-referenced indoor-outdoor point cloud and feature map generation
- Create colorized point cloud for simulation & lanelet2 generation

## Strech Goals
- Create & publish a mapping database where people could reach to the point cloud map and HD-Map of cities
- Create a mapping hardware kit which could be shipped to the selected ODD vehicles location
- Contribute to Cloud-Compare (or similar open source projects) or invite to AWF for better synchronization with a point cloud editor.
- Detect HD-Map changes on the move

# Meeting minutes
See the discussions with the [Meeting:mapping_wg](https://github.com/autowarefoundation/autoware/discussions?discussions_q=label%3A%22Meeting%3A+mapping_wg%22+) label 


</details>


# How to participate in the working group

## Weekly meeting information

The Mapping work group meets weekly at 10:00 Am UTC (subject to change) every Wednesday. For meeting information, see the the [Autoware Foundation's events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) for when the upcoming meetings will be held. If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will not add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.

The meetings and other announcements will be made every week at Autoware Discord. To join Autoware Discord server please use the link: https://autoware.herokuapp.com/