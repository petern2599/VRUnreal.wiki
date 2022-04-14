_To set up Airsim you can look at the README.md file in this repository as well as reference the Github repository and website for Airsim._
https://microsoft.github.io/AirSim/

# **Important Details Regarding Setting JSON File:**

* The "UdpIp" line in the settings file is the IP address of the WSL 2 application. So Ubuntu 18.04 LTS is used with WSL 2, so by typing "ip address" you can obtain the address. It is under the "eth0" section, following after "inet".
* The "LocalHostIp" line is the IP address of the host so by going to the Windows Powershell application, type in "ipconfig" to get the IP address from WSL 2.
* The "PawnPaths" section is for uploading blueprints for the Airsim pawns to use. In this project, it is mainly used by duplicating modified versions of the base quadrotor blueprints from the Airsim plugin.
* Make sure the "ControlPortLocal" and "ControlPortRemote" are different, so what is done is the last digit of each line is different while keeping the other digits