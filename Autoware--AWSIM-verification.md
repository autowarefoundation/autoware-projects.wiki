
Test Case | Test Purpouse | Description | Expected Output (success) | Additional Requirements (Time, Distance requirements) | Link to openscenario file
-- | -- | -- | -- | -- | --
Sensing & Perception
SP_1 | Obstacle detection | The car NPC is located 10m ahead of EGO | The NPC is detected | Detection precision = 0.1m |  
SP_2 | Traffic Lights detection | The EGO is located 10m before the Traffic Ligths. The traffic lights change color from red, to yellow, to green | The traffic lights colors are correctly detected |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
Localization & Mapping
LM_1 | NDT Init localization | Set EGO at position = (x, y, z) | The EGO initilize at the same at position (x, y, z) |   |  
  |   |   |   |   |  
  |   |   |   |   |  
  |   |   |   |   |  
Planning & Control
PC_1 | Lane Change | Set the 2D goal pose at the adjacent lane 20m ahead EGO | EGO can succesfully change lane and achive 2D goal pose | Lane changed in 5 seconds |  
  | Obstacle Avoidance | Set car obstacle 15m ahead EGO close to lanelet bound and set 2D goal 10m ahead Obstacle | EGO can avoid obstacle and achive 2D goal pose |   |  
  | Obstacle Stop | Set human obstacle 15m ahead EGO and set 2D goal 5m ahead Obstacle | EGO can stop 2m before obstacle |   |  


