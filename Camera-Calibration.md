# ROS camera_calibration
Geometric camera calibration, also referred to as camera resectioning, estimates the parameters of a lens and image sensor of an image or video camera. You can use these parameters to correct for lens distortion, measure the size of an object in world units, or determine the location of the camera in the scene. 
## Installation 
```
rosdep install camera_calibration
sudo apt-get install ros-kinetic-cv-camera
```
## Run
```
roscore
rosparam set cv_camera/device_id 1
rosrun cv_camera cv_camera_node

rosrun camera_calibration cameracalibrator.py --size 9x6 --square 0.023 image:=/cv_camera/image_raw camera:=/cv_camera/
```
## Tips for calibration
* the goal is to get as many 3d -> 2d point correspondences as possible, filling as much as possible of the volume of space of interest that is observed by the camera. The size of the squares directly affects how many data points you get per image (larger squares implies less visible corners/points). 
* Should take images for calibration from different points of view and angles, with as big difference between angles as possible (all three Euler angles should vary). The more views are you using the better calibration will be.
* Make sure you have the largest possible calibration pattern and get a nice pattern professionally printed. Make sure each square is at least 8cm x 8cm. Also, make sure one side of the calibration pattern has an odd number of squares and the other side has an even number of squares (e.g 9×6 or 7×8). It’s important for detecting the pose of the target correctly. Larger is better as it minimizes the measurement error of the calibration pattern.
* Make sure your printed pattern has enough white border around it, otherwise it may not be easily detected by most toolboxes
* Make sure the camera does not move 
* One of stackoverflow user best calibration was obtained using 300 images, at distances as low as 0.5 meter to as far as 10 meters from the camera. Make sure you rotate the pattern around X, Y and Z axes. Also try to “tile” the view with images taken at the same distance: i.e take one image, move the target to the next tile in the field of view, take another one and repeat until you’ve “tiled” all of the current field of view. The goal is to cover the entire field of view at each distance as much as possible.

### Link to download pattern 
* 9cm square : [download](https://www.codefull.org/wp-content/uploads/2017/04/Checkerboard-9mm-6cm.pdf)
* 10cm square : [download](https://www.codefull.org/wp-content/uploads/2017/04/checkerboard-9x6x100mm.pdf)
* Aprilgrid 6x6 & Checkerboard 7x6 0.5x0.5 m (A0 page) : 
[download](https://drive.google.com/file/d/0B0T1sizOvRsUbl92ejdBeUd1Mk0/edit?usp=sharing), 
[checker-yaml](https://drive.google.com/file/d/0B0T1sizOvRsUcHJaUGtMR2dhTzQ/edit?usp=sharing), 
[april-yaml](https://drive.google.com/file/d/0B0T1sizOvRsUR3U2TWRndkR6T00/edit?usp=sharing)

References:
* http://wiki.ros.org/cv_camera
* http://wiki.ros.org/camera_calibration
* https://dsp.stackexchange.com/questions/1567/how-do-i-get-the-most-accurate-camera-calibration?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
* https://dsp.stackexchange.com/questions/19347/how-does-chessboard-configuration-affect-camera-calibration?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa
* https://www.mathworks.com/help/vision/ug/camera-calibration.html