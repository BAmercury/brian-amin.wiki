# OS:
Ubuntu/Xubuntu/Lubuntu 14.04 (Trusty Tahr)

For a virtual machine, you may want to run Xubuntu or Lubuntu, make sure you are downloading the 14.04 versions of those distros

# Software Installation
## Python Packages
Important note: DO NOT INSTALL AN AGGREGATED PYTHON PACKAGE LIKE ANACONDA. ROS will have a LOT of trouble identifying system filepaths for these libraries, and it would take a lot of time trying to reroute your ROS environmental variables. Install these packages individually:
Open Terminal, and type out these following commands:
    
    sudo apt-get install python-numpy
    sudo apt-get install python-matplotlib
    sudo apt-get install python-scipy
    sudo apt-get install ipython
## OpenCV
Run this in terminal:
    sudo apt-get install libopencv-dev python-opencv

## ROS Indigo
Follow this [ROS Installation Guide](http://wiki.ros.org/indigo/Installation/Ubuntu)
Remember to perform the **desktop-full installation**

When you are finished intalling, you will need to configure your workspace. Follow: [Workspace Setup](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

Remember to source your setup.bash files (You will need to source these files anytime you open a new terminal window and you would want to perform rosrun/roslaunch commands to start up your ROS code:

    source /opt/ros/indigo/setup.bash
    source devel/setup.bash
# Getting OpenCV working with ROS
**NOTE: YOU MAY WANT TO DO SOME ROS TUTORIALS BEFORE YOU JUMP INTO DOING THIS**
You'll need to download TWO packages to add into your catkin_ws src package folder:
https://github.com/ethz-asl/opencv2_catkin (Download as a ZIP, extract and place into catkin_ws/src

https://github.com/ethz-asl/opencv2_catkin (Download as a ZIP, extract and place into catkin_ws/src

Now when you create a package that you will use with your OpenCV code you will need to edit the CMakeLists file to show/find packages for opencv2_catkin:

    find_package(catkin REQUIRED COMPONENTS
      rospy
      opencv2_catkin
    )
On my Github you can look at the OpenCVResources folder, and check out CMakeLists.txt and just follow along that as a guideline.

# ROS Tutorials
Go here [LINK](http://wiki.ros.org/ROS/Tutorials) or follow through the list:

1. Configuring your ROS environment: [ROS Tutorial 1](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment)

2. ROS Filesystem (Optional, works the same way as navigating Linux filesystem):[ROS Tutorial Optional](http://wiki.ros.org/ROS/Tutorials/NavigatingTheFilesystem)

3. Creating ROS Package: [ROS Tutorial 3](http://wiki.ros.org/ROS/Tutorials/CreatingPackage)

4. Building ROS Package: [ROS Tutorial 4](http://wiki.ros.org/ROS/Tutorials/BuildingPackages)

5. Understanding ROS Nodes (Optional): [ROS Tutorial Optional 2](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)

6. Understanding ROS Topics (Optional): [ROS Tutorial Optional 3](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)

7. Writing a Publisher/Subscriber in Python: [ROS Tutorial 7](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28python%29)

8. Examining Publisher/Subscriber in Python: [ROS Tutorial 8](http://wiki.ros.org/ROS/Tutorials/ExaminingPublisherSubscriber)




