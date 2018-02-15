FINken eYe - SVO in FINken Copters
==================================

Refer to our [presentation slides](https://www.slideshare.net/MichaelMera/finken-eye-visual-slambased-position-estimation) for a quick summary of the project.

Video demonstration: Coming soon.

## 1. Objectives

To build a hardware setup on the FINken copter to acquire and process camera vision.
Research and test existing vSLAM algorithms and use the best out of them on  the hardware. 
Evaluate the vSLAM algorithm for pose estimation and localization of the Finken quadcopter.


This project implements a semi-direct monocular visual odometry pipeline on FINken copters.

## 2. Related Work

The different vSLAM techniques and their comparison overview can be viewed in [[Background Work]]

Paper: http://rpg.ifi.uzh.ch/docs/ICRA14_Forster.pdf

## 3. FINken eYe: Technical Details

The Body: [Hardware] and interfaces with FINken.

The Mind: [Software Pipeline] and interface with the ground station `nest1` and flight control.

## 4. FINken eYe: Implementation

Circuit Diagram

[Set up Odroid

[Compiling

[Running

[Interface with pap

## 5. Test Results

Add some results

## 6. Conclusions, Recommendations and Future Work

Please see: [Future Work]

***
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

### Acknowledgements

We thank Dr. Christoph Steup and Prof. Dr. Sanaz Mostaghim for all the advise and support, it was key to the successful completion of our project. We also thank all the staff in the SwarmLab for precisely setting up the equipment and materials required for our work.

--------For any questions or comments: michael at meracontractors dot com or throught the repository--------