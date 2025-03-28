# Operational Design Domain working group

The Operational Design Domain Working Group (ODD WG) is responsible for defining the Operational Design Domain, its use cases and test scenarios. This Working Group collaborates with the core autonomous driving development Working Groups to generate the following work products tailored to each application domain:
- ODD definition: the conditions under which Autoware should operate safely
- ODD use cases: specific operational situations that can happen within the intended ODD.
- Test scenarios: sequences of events that compose an ODD use case. Test scenarios are tested weekly on TIER IV's CI/CD pipeline (Evaluator). 

# Working group leader(s)

- @diegoyabuki Diego YABUKI (TIER IV)

# Working group goals

The goals of the Operational Design Domain Working Group are:
1. Establish the design process for defining Operational Design Domain and its scenarios
    - Investigate literature on ODD definition and ODD based development
    - Create and agree upon the ODD definition template
    - Design process for defining supporting scenarios for the ODD
    - Reach consensus on machine readable format of the scenarios
2. Support the application domain Working Groups in the definition of ODDs and use cases
    - Fill in the ODD template with appropriate parameters
    - Investigate literature on ODD based development and Continuous Integration
3. Create test scenarios based on the ODDs to be validated
    - Understand existing scenario examples and build a more comprehensive deck
    - Write all the necessary scenarios in the machine readable format
    - Conduct scenario simulation weekly and feedback the result to the relevant working groups

# Current activities and how to contribute (WIP)

## Achievements since July, 2020

- Identified [AWF document which describes the importance of ODD based development](https://drive.google.com/drive/folders/18n6Pcu6KG8ifLQbg1jCbL3NnPNWvO0DV). 
- Literature search for ODD definition and its process.
    - One of the most important literatures was [A Framework for Automated Driving System Testable Cases and Scenarios](https://www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/13882-automateddrivingsystems_092618_v1a_tag.pdf).
- Designed [ODD for Cargo Delivery and AVP](https://docs.google.com/spreadsheets/d/1MzewAaauy1v3se8xKYj8uyPBUKRZxL_XYb63SSU69j4/edit#gid=2106477006), for comparison.
- [Compared scenario description formats](https://docs.google.com/spreadsheets/d/1T974NPZdB3g_ntaWnyAGHQiUhEPUSz8y_QmGqenBo0Q/edit#gid=0).
- Reached consensus on the [simulation road map](https://drive.google.com/drive/folders/1bNtKvfjyZ24-dMjkzfqlRZ5RpNI9-neh) and the usage in cargo delivery development.
    - First step : Adopt TIER IV's GUI scenario editor, test runner, and planning simulator.
        - TIER IV format is based on OpenScenario 1.0 with some enhancements.
        - These tools are being made open sourced for use in Autoware community.
    - Second step : Integrate LGSVL via ZeroMQ adapter and discuss more abstract scenario formats. 
- Shared [use case scenario list](https://docs.google.com/spreadsheets/d/1aXBVfG2ZS0ZpdrXneD9oKcIVJPP_2C3MuwQoo0uIPTU/edit#gid=1448275877) from TIER IV-Yamaha factory parts delivery project ([video](https://www.youtube.com/watch?v=RvEMZ0EBYts)).
- Working group members have created the machine readable scenarios form the list and set them onto the [Gitlab repository](https://gitlab.com/autowarefoundation/operational-design-domains).
- TIER IV has open-sourced [the scenario simulation framework](https://tier4.github.io/scenario_simulator_v2/) which is used in ODD WG including GUI scenario editor, scenario runner and the planning simulator.
- Designed [ODD for public road bus service](https://docs.google.com/spreadsheets/d/1ksGOQ9U5y19nQmZ5Vx73CHHhgTwFX2fq/edit#gid=2106477006).
- Listed 100+ use cases and created machine readable scenarios from [the use case list](https://drive.google.com/drive/folders/18sfeCyp6piVbypuyCTVj50HI5kEr0YFt).
- The created scenarios have been uploaded to the CI/CD pipeline and being used for development of Autoware universe for public road bus ODD.
- Worked on the use cases based on the collective feature/task list by AWF working groups including pull out ODD (2023).
- Worked on the dense urban ODD which is the focus of the Autoware Labs tsk force (2024).

## Scenario Tool Summary

* [Autoware Evaluator (CI/CD pipeline)]
    - Cloud based DevOps (integration of the development tools including the scenario editor and the scenario simulator below)
    - A product from TIER IV and offered for the official Autoware Foundation projects like Cargo Delivery and Public Road Bus, etc.
    - [The user guide](https://docs.web.auto/en/user-manuals/evaluator/introduction) is available TIER IV document site
    - As it consumes AWS resource, the (batch) weekly execution of the scenario simulation is managed by the Software/ODD WG leads

* [Scenario Simulator V2 (Scenario testing framework)]
    - Stand alone scenario simulation tool
    - An OSS from TIER IV freely available for any Autoware developer/researcher
    - [The documentation of the Scenario Testing Framework](https://tier4.github.io/scenario_simulator_v2-docs/) (open sourced from Tier IV) is on GitHub

* [The GUI Scenario editor](https://scenario.ci.tier4.jp/)
    - Web based GUI scenario editor freely available from TIER IV
    - You can create and export scenarios with this web interface
    - [The user guide](https://docs.web.auto/en/user-manuals/scenario-editor/introduction) is available TIER IV document site

* [TIER IV account]
    - The working group members who are interested in creating and testing scenarios are advised to create a free TIER IV account [here](https://account.tier4.jp/). If you already have a TIER IV account, you cn skip this step.
    - Once you have created your TIER IV account, please let @Igata-ctrl know the e-mail address used for the registration and first/last names. After @Igata-ctrl registered your TIER IV account to the AWF ODD group in the Evaluator (CI/CD pipeline), you can go to [AWF Autoware Evaluator page](https://evaluation.tier4.jp/evaluation/reports?project_id=awf) to see the simulation results, create/edit scenarios, etc.

# Meeting minutes

See the discussions ith the [meeting:odd-wg](https://github.com/orgs/autowarefoundation/discussions/categories/working-group-meetings?discussions_q=category%3A%22Working+group+meetings%22+label%3Ameeting%3Aodd-wg) label. Dates are in (GMT+9:00) JST (Japan Standard Time).

<details><summary>Archived Meeting minutes from Gitlab</summary>

* [2022/03/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/222)
* [2022/03/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/221)
* [2022/03/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/220)
* [2022/02/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/216)
* [2022/02/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/211)
* [2022/02/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/208)
* [2022/02/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/205)
* [2022/01/25](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/202)
* [2022/01/18](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/199)
* [2022/01/11](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/196)
* [2022/01/04](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/194)
* [2021/12/21](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/191)
* [2021/12/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/187)
* [2021/11/30](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/185)
* [2021/11/23](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/182)
* [2021/11/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/179)
* [2021/11/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/177)
* [2021/11/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/175)
* [2021/10/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/174)
* [2021/10/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/171)
* [2021/10/12](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/169)
* [2021/10/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/167)
* [2021/09/28](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/165)
* [2021/09/21](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/163)
* [2021/09/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/161)
* [2021/09/07](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/159)
* [2021/08/31](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/157)
* [2021/08/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/155)
* [2021/08/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/153)
* [2021/08/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/151)
* [2021/08/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/149)
* [2021/07/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/148)
* [2021/07/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/145)
* [2021/07/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/143)
* [2021/06/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/140)
* [2021/06/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/139)
* [2021/06/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/136)
* [2021/06/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/133)
* [2021/06/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/132)
* [2021/05/25](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/129)
* [2021/05/18](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/126)
* [2021/05/11](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/124)
* [2021/04/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/121)
* [2021/04/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/119)
* [2021/04/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/117)
* [2021/04/06](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/115)
* [2021/03/30](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/113)
* [2021/03/23](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/111)
* [2021/03/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/108)
* [2021/03/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/106)
* [2021/03/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/104)
* [2021/02/23](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/102)
* [2021/02/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/100)
* [2021/02/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/98)
* [2021/02/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/96)
* [2021/01/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/95)
* [2021/01/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/93)
* [2021/01/12](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/91)
* [2021/01/05](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/88)
* [2020/12/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/87)
* [2020/12/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/84)
* [2020/12/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/82)
* [2020/12/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/80)
* [2020/11/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/79)
* [2020/11/17](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/76)
* [2020/11/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/75)
* [2020/11/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/72)
* [2020/10/27](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/69)
* [2020/10/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/67)
* [2020/10/13](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/65)
* [2020/10/06](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/64)
* [2020/09/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/61)
* [2020/09/15](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/58)
* [2020/09/09](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/56)
* [2020/09/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/53)
* [2020/08/25](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/51)
* [2020/08/19](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/50)
* [2020/08/11](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/48)
* [2020/08/04](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/46)
* [2020/07/29](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/43)
* [2020/07/21](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/42)
* [2020/07/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/40)
* [2020/07/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/39)
* [2020/07/02](https://gitlab.com/autowarefoundation/autoware-foundation/-/issues/35)
</details>

* The ODD working group shared folder for discussion material is [here](https://drive.google.com/drive/folders/1DO2G_hYq_Skk7oodlF9ojpoPpX9NNiUV). Please click the "ask for permission" button or contact [Diego Yabuki](mailto:diegoken.yabuki@tier4.jp) if you do not have access to the folder and/or any of the files in there.

* We have another shared folder to publicly share the discussion result, use cases, ODD definitions [here](https://drive.google.com/drive/folders/18sfeCyp6piVbypuyCTVj50HI5kEr0YFt)   

# How to participate in the working group

## Weekly meeting information

The ODD working group meets weekly on a fixed time slot. Depending on the circumstances of contributors, we can discuss new time slots or change to a flexible schedule.

* ODD WG meetings are held in the following single time slot.

    - 7:00am, Monday (PDT) / 6:00am, Monday (PST) US Pacific Time
    - 10:00am, Monday (EDT) / 9:00am, Monday (EST) US Eastern Time
    - 4:00pm, Monday (CEDT) / 3:00pm, Monday (CEST) Poland time
    - 5:00pm, Monday (TRT) Turkey time
    - 10:00pm, Monday (CST) Taiwan time
    - 11:00pm, Monday (JST) Japan Time

To receive calendar invites to the working group's meetings, join the Operational Design Domain working group's [meeting invite group](https://groups.google.com/a/autoware.org/d/forum/operational-design-domain-working-group-meeting-invitations). Being a member of this group will ensure you receive calendar invites for all working group meetings. However you do not need to be a member of this group to participate in meetings or working group activities.

You can also look at the [Autoware Foundation's events calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com) for when the upcoming meetings will be held. If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will not add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.

The Operational Design Domain working group may announce meetings on the [ROS Discourse in the Autoware category](https://discourse.ros.org/t/autoware-odd-working-group-call-for-participation/14986). Keep an eye on that category for meeting announcements, then simply join the meeting to participate.

## Discussion

Discussion for the Operational Design Domain working group happens in the following places.

- #odd channel on the Autoware Discord
- Technical discussion should be done in the GitLab issue tracker for the project and repository in question.
- General discussion should be held on [Gitlab Discussions](https://github.com/orgs/autowarefoundation/discussions/) or in the [dedicated Autoware category at the ROS Discourse](https://discourse.ros.org/c/autoware).
- Note that the [meeting invite group](https://groups.google.com/a/autoware.org/d/forum/operational-design-domain-working-group-meeting-invitations) is not used for discussion. It is only used for managing event invitations. Discussion is disabled for this group.