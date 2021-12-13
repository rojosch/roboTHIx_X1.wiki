Addendum:

How to set up ROS WLAN Remote access:
Note: The Remote PCs only need to have ROS installed, and must be set up like below. The Remote PC Terminal then offers the same workflow as known from the PCs local Terminal.
Note: All Packages and Nodes must exist only once (e.g. on the Robot's PC). Nodes and Packages, which exist twice on Robot PC AND Remote PC will cause problems when beeing launched/run remotely!

1. Assign to local WLAN/LAN: Connect the Robot-Laptop with the Router, sign in to the Router WLAN:
-> SSID: 		ASUS_F8
-> PIN/WLAN-PW: 	45891755

(Credentials to administrate the router can be found on the router housing backplate. 
Warning: The new Access Passwort was changed from "admin" to "Admin" due to password renewal restrictions)

2. Start Terminal (CTRL + ALT + T)
3. Open .bashrc: 
	"$ gedit .bashrc"
4. Start a second Terminal (CTRL + ALT + T)
5. Check your computer's IP Adress:
	"$ ifconfig"
-> eno1 shows your LAN cable based connection IP
-> wlo1 shows your WIFI connection IP

6. To check that both PCs are within the same Network & beeing connected:
	"ping nnn.nnn.nnn.nnn" [n = IP of the computer to connect to]

7. Adapt the .bashrc: add the following lines to the end:
	"export ROS_MASTER_URI=http://192.168.xxx.xxx:11311" [That's the Robot's Laptop IP, where the roscore will be running]
	"export ROS_HOSTNAME=192.168.yyy.yyy [y: Replace with your computer's wlo1 IP for Wireless Connection]
	
8. Launch the roscore and nodes on the Robot PC
9. Try to publish/echo on topics via the remote PC by typing as like as you would do with the Robot's Laptop to verify it works.
