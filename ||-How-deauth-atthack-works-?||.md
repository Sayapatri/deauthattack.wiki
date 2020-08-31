 Wi-Fi deauthentication  attack is a type of denial-of-service attack that targets communication between a user and a Wi-Fi wireless access point.

The deauthentication attack isn’t some special exploit of a bug. It’s a created protocol and is being used in real world applications.

The attacker can spoof the MAC address of the victim and send the deauth frame to the AP on behalf of the victim

The IEEE 802.11 (Wi-Fi) protocol contains the provision for a deauthentication frame

There are three types of 802.11 frames: management, control, and data. Management frames are used to mange the BSS, control frames control access to the 

medium, and data frames contain payloads that are the layer 3-7 information. We will focus on deauthentication under Management Frame
 
![deauth frame under management frame](https://github.com/Sayapatri/deauthattack/blob/master/Materials/managent%20frames.JPG)

![frame types](https://github.com/Sayapatri/deauthattack/blob/master/Materials/managemnt%20framess.JPG)

The attacker can spoof the MAC address of the victim and send the deauth frame to the AP on behalf of the victim then the connection to the client is 

dropped

The cool thing about this attack is that even in 2019 where all networks are using a WPA2 encryption you can still easily deauth anything or anyone 

without even being inside the network!

