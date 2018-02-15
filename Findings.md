## Conclusions, Recommendations and Future Work

* After testing several SLAM algorithms on our hardware, we can safely say that SVO is the most stable for our application and resources to run both on data sets and live. (C)

* We recommend to test with a down-looking camera, and for this, to optimize the arena for good feature recognition. We propose a setup with features as tags or a carpet with an irregular pattern. (R)

* Optimize the algorithm for front looking camera. It would be helpful to use very high resolution, high dynamic range and find a good sharpness setting. This seems to be the research direction for many SVO users. (F) 

* The embedded computer and camera could be used to do other image recognition tasks, such as tags on other copters, which could be used to estimate distance, orientation and other behaviours of members of the swarm. A ROS interface for the swarm will facilitate this tasks.(CRF)

* Investigate the use of nodelets as means for faster images transfer. (F)

* Install an RTC battery or an stable time server as explained in [[Setting up the ODROID C0]]. (R)

* After more prototypes are built in the lab, it is recomended that the hostnames of the boards be changed to avoid confusion on the network. (R)

![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)

