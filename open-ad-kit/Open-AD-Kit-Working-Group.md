# Open AD Kit Working Group

Inspired by [Scalable Open Architecture For Embedded Edge’s (SOAFEE)](https://soafee.io/) take on how to enable the Software Defined Vehicle (SDV), Open Autonomous Drive Kit (Open AD Kit) aims to democratize autonomous drive systems (ADS) by bringing the cloud and edge closer together. In doing so, Open AD Kit will lower the threshold for developing and deploying the Autoware software stack.

## Working Group Leaders

- Oğuz Kağan Öztürk (Leo Drive)
- David Walmroth (Ann Arbor Autonomous Vehicle Group)

<details>
<summary>Former leaders</summary>

- Armağan Arslan (Leo Drive)
- Matt Spencer (Arm)
</details>

## Vision

Accelerate the SDV trend by adopting and extending cloud native technology whilst creating a one stop shop of autonomous drive modules that can be used across commercial, ecosystem and research applications.

## Mission

Deliver a cloud-native workflow which delivers virtualized components for autonomous solutions utilizing modern software defined methodologies. Open AD Kit will provide a starter kit to enable the ecosystem to bootstrap adoption of cloud native paradigms for developing composable and updateable automotive applications in the cloud which are then deployable to the automotive edge.

## Working Group Goals

The Open AD Kit working group's main goals are to:
- Introduce modern cloud-native development methodologies in the Autoware software stack and CI/CD
- Add virtualization in the software stack
    - Use a hypervisor to run multiple VMs with the desired OS 
    - Enable applications to be deployed in a containerized environment
- Deploy Autoware as a microservices architecture
    - Enable ease of deployment both in the cloud and at the edge
    - Use a mixed-critical aware orchestrator to manage containers
- Provide a consistent production environment in which to deploy Autoware by leveraging [Edge Workload Abstraction and Orchestration Layer (EWAOL)](https://ewaol.sites.arm.com/meta-ewaol/overview.html), a hardware-agnostic custom Linux distribution built using Yocto

### Benefits of Open AD Kit
- Developers will be able to include their software alongside Autoware
- Ease of deployment of Autoware in a production environment
- Reduce the need to test at the edge, as testing will be moved into the cloud,
  - Also referred to as "shift-left testing"

### Open AD Kit Architecture

![Image](https://user-images.githubusercontent.com/30662532/170374473-694cc51a-4d80-41d3-a8b4-ce3de5201e42.png)

### Relationships between Autoware, Reference Designs, and Open AD Kit

![AWF_OpenADKit-ReferenceDesign drawio](https://user-images.githubusercontent.com/63835446/172755493-ab693dcd-c8e3-469c-a5f9-95fff2db5b3f.png)

- Autonomous Driving System (ADS) refers to a system installed in an autonomous vehicle which is capable of driving the vehicle without a driver
- DevOps platform supports the ADS during its development, testing and production stages
- Reference Design is a design document that exhibits the architecture of ADS and a usage guideline of DevOps Platform
- Open AD Kit implements software tools and data pipelines of DevOps platform, provides hardware and system software, and supports Autoware

### Out of Scope

The Open AD Kit working group does not develop new ADS features.

## Activities

### Overview On-going
- Adding new features to Autoware's CI/CD
  - Schema and parameter files testing through GitHub actions
  - Reducing the development environment (DE) container size
  - Enable a multi-stage container build pipeline
- Listing ROS packages and dependencies for each of Autoware's main components (Sensing, Localization, Mapping, Perception, Planning, Control, DBW interface)
- DevOps Dojo: ROS Node Configuration - see [step-by-step instructions](https://docs.google.com/document/d/10DQezFZ0XAjO2S0IG_6O36p1WhZI7be68QRhNirzdac/edit#heading=h.z8xipsmunki6) for more details

Refer to the [Open AD Kit project page](https://github.com/orgs/autowarefoundation/projects/6) for the status of on-going tasks.

### Overview Past
- Planning the scope of Open AD Kit 2.0

### Autoware roadmap

- The ultimate goal is to achieve a Robotaxi MaaS platform:
  - Level 4 autonomous driving in dense urban environments.
  - A ride-hailing platform that allows riders to hail an autonomous car with their smartphone and take a trip.

![AWF RoadMap drawio](https://user-images.githubusercontent.com/63835446/172755648-41f94eb4-59e6-49b8-b6a6-7d5d2224e231.png)

## Meeting Minutes
From March 10th 2022 onward, meeting minutes can be found in GitHub discussions with the [Meeting:openadkit_wg](https://github.com/orgs/autowarefoundation/discussions/categories/working-group-meetings?discussions_q=is%3Aopen+category%3A%22Working+group+meetings%22+label%3A%22Meeting%3A+openadkit_wg%22) label.

<details>
<summary>Archived Meeting minutes from GitLab</summary>

- [2022/02/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20220224)
- [2022/02/10](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20220210)
- [2022/01/26](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20220126)
- [2022/01/12](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20220112)
- [2021/12/16](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20211216)
- [2021/12/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20211201)
- [2021/11/03](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20211103)
- [2021/10/20](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20211020)
- [2021/10/06](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20211006)
- [2021/09/22](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210922)
- [2021/09/08](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210908)
- [2021/08/24](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210824)
- [2021/07/28](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210728)
- [2021/07/14](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210714)
- [2021/07/01](https://gitlab.com/autowarefoundation/autoware-foundation/-/wikis/open-ad-kit/minutes/20210701)
</details>

## How to Participate
The Open AD Kit working group meets every week on a rotating schedule as follows:
- Even months: Wednesday 10pm UTC
- Odd months: Wednesday 3pm UTC

For meeting information, see the [Autoware Foundation event calendar](https://calendar.google.com/calendar/embed?src=autoware.org_6lol0ho5ft0217h8c60pi1fm30%40group.calendar.google.com&ctz=Asia%2FTokyo) for when upcoming meetings will be held. 

If you use Google Calendar, you can subscribe to this calendar directly to have it displayed alongside your own calendar events. To do this, click the "+ Google Calendar" link in the bottom right corner of that site. Note that this will *not* add the events to your own calendar, meaning you may not receive notifications about meetings starting soon. For those not using Google Calendar, you can add the calendar to your own by downloading it as an ICS file and importing that into your calendar software.