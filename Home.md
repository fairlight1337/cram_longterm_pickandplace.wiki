Once you have everything set up as shown in the tutorial session in the lab, you perform the following steps:

* Log on to the PR2 robot (user `demo`). From the `common` PC, you can do this by typing `pr2`; from any other PC on the lab LAN, type `ssh demo@pr2a`.
  * Type `robot claim` (also, be sure to `robot release` when you're done)
  * Open up `byobu`
  * Type `hydro`
  * Type `roslaunch /etc/ros/hydro/robot.launch`. Note: This is working now, as the `ROS_ENV_LOADER` environmental variable is now set properly.
  * Press `F2` for a new window
  * Type `hydro`
  * Type `moveit`
  * Press `F2` for a new window
  * Type `groovy`
  * Type `kinect`
  * Press `F2` for a new window
  * Type `groovy`
  * Type `roslaunch pr2_moveit_generated nav_pcontroller.launch`
  * Press `F2` for a new window
  * Type `groovy`
  * Type `map`
  * Press `F2` for a new window
  * Type `groovy`
  * Type `snap`

* Log on to the `common` PC (user `common`); don't SSH into it, do it in person (due to difficulties with GL forwarding - VGL didn't work anymore somehow)
  * Open a terminal
  * Type `hydro_test`
  * Type `rs` (no need to switch the directory anymore, `rs` does that for you now)
  * Open another terminal
  * Type `hydro_test`
  * Type `rviz`
  * Open another terminal
  * Type `hydro_plans`
  * Type `roslaunch pr2_description_lowred upload_pr2.launch`
  * Open another terminal
  * Type `hydro_plans`
  * Type `repl`

In the now open REPL, do this:
* Type `,`
* Type `ros-load-system`, followed by `ENTER` and `cram_longterm_pickandplace`
* Type `,`
* Type `!p`
* Type `longterm`, followed by `ENTER`
* In the REPL, type `(roslisp-utils:startup-ros)`
* In the REPL, type `(start)`; this initializes the pick and place environment and posts the collision environment to MoveIt!
* Now switch over to RViz and localize the robot (click `2D Pose Estimate` and point the robot into the assumed pose; after that, drive and turn it around a bit with the Joystick; remember: pairing, then holding L1 and driving with the analog sticks)
* In the REPL, type `(longterm)`; this actually starts the pick and place task