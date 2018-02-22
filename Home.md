![finkeneye](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27867829_10156280685570625_1935328121628611094_n.jpg?oh=21b2ce771dc1f2bf95c99bb7d0e23301&oe=5B0AFE3E)

# FINken eYe - SVO Onboard the FINken Copters 

This project implements a semi-direct monocular visual odometry pipeline onboard the FINken copters from the [SwarmLab](http://www.is.ovgu.de/SwarmLab.html) at The Otto-von-Guericke University Magdeburg.

Refer to our [presentation slides](https://www.slideshare.net/MichaelMera/finken-eye-visual-slambased-position-estimation) for a quick summary of the project.

Video demonstration on a Dataset: https://www.youtube.com/watch?v=2zl-lPfJE_o
Video demonstration on Live Camera: Will be added soon.

## 1. Objectives

* To build a hardware setup on the FINken copter to acquire and process camera vision.
* Research and test existing vSLAM algorithms and use the best out of them on the hardware. 
* Evaluate the vSLAM algorithm for pose estimation and localization of the Finken quadcopter.

## 2. Related Work

Brief Summary of SLAM including classification and description of algorithms: [[Background Work]]

Our selected algorithm: [[Semi-Direct Visual Odometry: The Theory]]

SVO common [[Notation]]

## 3. FINken eYe: Technical Details

The Body: [[Hardware]] and interfaces with FINken.

The Mind: [[Software Pipeline]] and interface with the ground station `nest1` and flight control.

## 4. FINken eYe: Implementation

Wiring and Mounting: [[Boarding FINken]]

Here you will find instructions for [[Setting up the ODROID C0]] and for [[Building SVO with ROS on ODROID C0]].

Afterwards please refer to [[Running SVO]].  

[[Serial Communication]]

## 5. Results of the Runs

After experiment analisys: [[Runtime Evaluation]] 

Examined at runtime [Over the Bayesian Recusrsion](https://github.com/Adu143/FINken-EYE/wiki/Semi-Direct-Visual-Odometry:-The-Theory#visual-odometry)

## 6. Conclusions, Recommendations and Future Work

Please see: [[Findings]]

Helpfull Resources: [[References]] 

***
### Acknowledgements

We thank Dr. Christoph Steup and Prof. Dr. Sanaz Mostaghim for all the advise and support, it was key to the successful completion of our project. We also thank all the staff in the SwarmLab for precisely setting up the equipment and materials required for our work.

### Disclaimer

This version of SVO has been tested under ROS Indigo with Ubuntu 14.04 LTS on Odroid C0 embedded board. This is research code, any fitness for a particular purpose is disclaimed.

### Citations

This project is based on the great `rpg_svo` developed by Forster et. al and we are using it purely for academic purposes. We express our sincere admiration for their work. For the latest updates and code please refer to https://github.com/uzh-rpg/rpg_svo:

    @inproceedings{Forster2014ICRA,
      author = {Forster, Christian and Pizzoli, Matia and Scaramuzza, Davide},
      title = {{SVO}: Fast Semi-Direct Monocular Visual Odometry},
      booktitle = {IEEE International Conference on Robotics and Automation (ICRA)},
      year = {2014}
    }

### Contact

For any questions or comments: michael at meracontractors dot com or throught the repository.


![finkensito](https://scontent-nrt1-1.xx.fbcdn.net/v/t1.0-9/27973788_10156280732990625_1335094655292425729_n.jpg?oh=b035b4f3556601ede6245dc7f3395e71&oe=5B13C150)