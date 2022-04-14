_Most of the setup can be referenced from the ROSIntegration repository which is in the README.md file. https://github.com/code-iai/ROSIntegration_

### IMPORTANT NOTE:
However, do not install ROSBridge with their method. Instead, do the following...<br/>

$cd ~/"your workspace name"/src<br/>
$git clone -b 0.9.0 https://github.com/RobotWebTools/rosbridge_suite.git<br/>
$cd ..<br/>
$catkin build<br/>
$source ./devel/setup.bash<br/>

The reason for this is because ROS Integration is not compatible with ROSBridge's new transmission method. Which is why ROSBridge is downgraded to 0.9.0, which is compatible with the current version of ROSIntegration.

## Using ROSIntegration with UE4
When using ROSIntegration, the sequence is the following:

1.)Initialize ROSBridge server in bson_only_mode<br/>
2.)Make sure to insert the WSL 2 application's IP address in the address parameter for the ROSIntegration gameinstance <br/>
3.)Run any ROS scripts<br/>
4.)Insert C++ actors that intialize rostopic and messages at the start of runtime into environment in UE4<br/>
5.)Press play in UE4<br/>