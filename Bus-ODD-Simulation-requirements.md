## Vehicle model ##


## Environment model ##


## Integration interface with Autoware Universe ##

publish / subscribe | category | topic | msg | frame_id | hz
-- | -- | -- | -- | -- | --
publish | clock | /clock | rosgraph_msgs/Clock |   | 100~1000
subscribe | control | /control/command/turn_indicators_cmd | autoware_auto_vehicle_msgs/TurnIndicatorsCommand |   | 10
subscribe | control | /control/command/hazard_lights_cmd | autoware_auto_vehicle_msgs/HazardLightsCommand |   | 10
subscribe | control | /control/command/control_cmd | autoware_auto_control_msgs/AckermannControlCommand |   | 60
subscribe | control | /control/command/gear_cmd | autoware_auto_vehicle_msgs/GearCommand |   | 10
subscribe | control | /control/command/emergency_cmd | tier4_vehicle_msgs/msg/VehicleEmergencyStamped |   | 60
publish | camera | /sensing/camera/traffic_light/camera_info | sensor_msgs/CameraInfo | traffic_light_left_camera/camera_link | 10
publish | camera | /sensing/camera/traffic_light/image_raw | sensor_msgs/Image | traffic_light_left_camera/camera_link | 10
publish | gps | /sensing/gnss/pose | geometry_msgs/PoseStamped | gnss_link | 1
publish | gps | /sensing/gnss/pose_with_covariance | geometry_msgs/PoseWithCovarianceStamped | gnss_link | 1
publish | imu | /sensing/imu/tamagawa/imu_raw | sensor_msgs/Imu | tamagawa/imu_link | 30
publish | lidar | /sensing/lidar/left/pointcloud_raw | sensor_msgs/PointCloud2 | velodyne_left_base_link | 10
publish | lidar | /sensing/lidar/left/pointcloud_raw_ex | sensor_msgs/PointCloud2 | velodyne_left_base_link | 10
publish | lidar | /sensing/lidar/right/pointcloud_raw | sensor_msgs/PointCloud2 | velodyne_right_base_link | 10
publish | lidar | /sensing/lidar/right/pointcloud_raw_ex | sensor_msgs/PointCloud2 | velodyne_right_base_link | 10
publish | lidar | /sensing/lidar/top/pointcloud_raw | sensor_msgs/PointCloud2 | sensor_kit_base_link | 10
publish | lidar | /sensing/lidar/top/pointcloud_raw_ex | sensor_msgs/PointCloud2 | sensor_kit_base_link | 10
publish | vehicle status | /vehicle/status/control_mode | autoware_auto_vehicle_msgs/ControlModeReport |   | 30
publish | vehicle status | /vehicle/status/gear_status | autoware_auto_vehicle_msgs/GearReport |   | 30
publish | vehicle status | /vehicle/status/steering_status | autoware_auto_vehicle_msgs/SteeringReport |   | 30
publish | vehicle status | /vehicle/status/turn_indicators_status | autoware_auto_vehicle_msgs/TurnIndicatorsReport |   | 30
publish | vehicle status | /vehicle/status/hazard_lights_status | autoware_auto_vehicle_msgs/HazardLightsReport |   | 30
publish | vehicle status | /vehicle/status/velocity_status | autoware_auto_vehicle_msgs/VehicleReport | base_link | 30


## Sensors ##

### Vehicle sensors ###
- Ouster LIDAR OS1-64
- RADAR Delphi ESR
- GNSS + IMU Trimble BX992-INS
- Camera On Semi AR0231:
  - 1 x AC-AR0231-H30
  - 2 x AC-AR0231-H120
  - 5 x AC-AR0231-H60

### Virtual / Ground Truth sensors ### 
- Ground Truth Localization
- Ground Truth Instance Segmentation
- Ground Truth 2D/3D Bounding Boxes 

## Scenarios ##

## Simulation based validation ##