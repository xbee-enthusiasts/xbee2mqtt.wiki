I love XBees and the powerful capabilities they provide in a low-power device. Only trouble is, everything I could think of doing with an XBee involved a smartphone as the human interface to whatever the XBee was connected to. And my smartphone doesn't talk ZigBee. 

xbee2mqtt to the rescue. 

Advantages:
 * TCP/IP transparent (thanks, MQTT!)
 * does not require you to configure a firewall/router/DSL modem etc to be able to reach the XBee from the internet
 * runs on a raspberry pi
 * Message authentication available, so that only those with knowledge of a shared secret can interact with your XBee thru this gateway

Disadvantages:
 * requires an MQTT broker (not a biggie. Hosting is available for free.)
 * crashes sometimes (still kinda buggy)