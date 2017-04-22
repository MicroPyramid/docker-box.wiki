#### Atleast One extra IP is required to setup docker-box.


Two types of network are used, one for IP's with MAC address attached to them and other for IP's without mac addresses and also they can be part of different subnet.


### MACVLAN: 
IP's with MAC address will utilize MACVLAN type of networking. During installation you should provide subnet, gateway for these IP's.  

### Bridge:
IP's without MAC addresses will utilize bridge type of networking. During installation you should provide the subnet, gateway for these IP's