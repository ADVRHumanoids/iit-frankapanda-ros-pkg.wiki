# Official Steps
*on the RT (embedded) machine*  
1. go to web gui with chromium, since firefox complains about security issues:     
  https://172.32.1.10   
  *username*: `sirsiit`  
  *pass*: sirsiit23  
2. **Unlock joints (release brakes)**
3. Activate FCI mode (keep the popup opened). GUI is not usable while in FCI mode
 release emergency button (the one connected directly to the arm)
4. Release emergency button, the one connected directly to the arm.

# Control steps - XBot + Dagana
When using franka with xbot, and the Dagana as ecat slave
### Prerequisites
- this repo and https://github.com/ADVRHumanoids/franka_xbot2
- preempt-rt system (installed as [here](https://frankaemika.github.io/docs/installation_linux.html#setting-up-the-real-time-kernel)) with at least two network cards ("embedded")
- franka lib as written [here](https://frankaemika.github.io/docs/installation_linux.html#installing-from-the-ros-repositories) run sudo apt install ros-noetic-libfranka ros-noetic-franka-ros
- ethernet connection **direct** between "embedded" and the franka box
- ethernet connection "embedded" -> switch -> Dagana. Such switch should have the least amount of connection to handle. SO, connect this switch to another one. This second one can have all the other connection (internet, pilot, other pc)
- *Note* there will be two emergency button: one "official" of the franka, the other connected to the power supply to which the dagana is connected.

### Terminals:
1. ecat_master  
```source franka_xbot2/configs/ecat_master.bash```  
```ecat_master```
(only with dagana)


2. Franka server (from franka_xbot2 repo)  
``` ./franka_server```
(find it in your /devel/lib/)

3. ```Roscore``` (if not always on with the demon)

4. ```xbot2-core --hw franka -C ./franka_xbot2/configs/franka.yaml```

5.  ```xbot2-gui```


# Control Steps - personalized with no xbot 
*again on the RT (embedded) machine*   
1. ```roslaunch haria_project franka_haria.launch rviz:=false```. Probably you want to run rviz on another machine. (*TODO* put this in the iit-frankapanda-ros-pkg?)
2. ```roslaunch moveit_planning cmd_to_moveit.launch``` (*TODO* this to be put in another repo) 

The ~~~cmd_to_moveit~~~ node makes available different topics/services/actions to control the robot. The most important ones are:
- ```/cmd_to_moveit/gripper_action/goal``` the topic for the action to command the gripper
- ```/cmd_to_moveit/poses_command/goal``` the topic action to send multiple poses command. It is an array of poses, Moveit will try to plan a traj for the first one, and it will execute it. If no plan is found, moveit tries to plan for the second pose... and so on. So they are not multiple waypoints
- ```/cmd_to_moveit/twist_command``` to command the EE in Cartesian Velocity
- ```/cmd_to_moveit/cmd_mode``` A service to switch among control modalities. String required as:
  - ```none```
  - ```jointposition```
  - ```homing``` a special jointposition mode that **will make the robot move** toward the homing position
  - ```position``` Cartesian position (for `/cmd_to_moveit/poses_command/goal`). Moveit used (moveitcpp)
  - ```velocity``` Cartesian velocity (for `/cmd_to_moveit/twist_command`). Moveit servo is used here

Other internal topics from moveit and franka_ros should not be used because they bypass cmd_to_moveit so I do not know what will happen. Unless you know what to do. Better to shutdown cmd_to_moveit before using these

# Game Over
When finished, better to shut down the system from the web GUI (top right corner), wait for the fans of the power supply to stop, then remove the current from it.