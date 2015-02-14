## This is the project log, where you can track the major and minor improvements.
**02/14/2015** Continue testing pose estimation on single images:


[T sticks_imgcoor] = PoseEstimStillImage(pwd, 'images', '%06d.jpg', 3, 'full', [120 25 115 125]', fghigh_params, parse_params_Buffy3and4andPascal, [], pm2segms_params, true);

 [T sticks_imgcoor] = PoseEstimStillImage(pwd, 'images', '%06d.jpg', 3, 'full', [120 25 115 125]', fghigh_params, parse_params_Buffy3and4andPascal, [], pm2segms_params, true);

[T sticks_imgcoor] = PoseEstimStillImage(pwd, 'images', '%06d.jpg', 5, 'full', [805 500 51 58]', fghigh_params, parse_params_Buffy3and4andPascal, [], pm2segms_params, true);

[T sticks_imgcoor] = PoseEstimStillImage(pwd, 'images', '%06d.png', 5, 'full', [1700 29 28 30]', fghigh_params, parse_params_Buffy3and4andPascal, [], pm2segms_params, true);


**01/27/2015 TODO:** Test this <http://www.iai.uni-bonn.de/~gall/projects/ARforPose/ARforPose.html>

**01/26/2015** Human pose detection software based on pictorial structures <https://github.com/leonid-pishchulin/partapp>. Paper: 

Leonid Pishchulin, Micha Andriluka, Peter Gehler and Bernt Schiele Strong Appearance and Expressive Spatial Models for Human Pose Estimation In IEEE International Conference on Computer Vision (ICCV'13), Sydney, Australia, December 2013


**01/25/2015** 

Modified path-detector. Now found rectangles are compared to those found on the prevous frame. If they are close enough, the detecter person is matched to closest person on the previous frame. Centers of the boxes are highlighted for several frames, so that the movement trajectory is visible. Example videos are available at <https://www.dropbox.com/sh/kr354vxf0xgpjlq/AADVXH-0H9IhEU8E_2-wHgPwa?dl=0>. Note: results of detection are still not accurate enough.

![Detected path](https://www.dropbox.com/s/99vdxipviyu5pqq/1.jpg?dl=0)

Some useful link on how to improve the accuracy of HOG descriptors and train SVM classifier for it by yourself: <http://stackoverflow.com/questions/26607418/improving-accuracy-opencv-hog-people-detector>

**01/22/2015** A good list of datasets for pedestrians: <https://www.cs.utexas.edu/~chaoyeh/web_action_data/dataset_list.html>

**TODO** Download videos for testing of path detection.

**01/22/2015** Found a list of datasets for pedestrians:  <
<https://www.cs.utexas.edu/~chaoyeh/web_action_data/dataset_list.html>

**TODO** Download videos for testing of path detection.

**01/15/2015** [This](http://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/people-detection-pose-estimation-and-tracking/pictorial-structures-revisited-people-dectection-and-articulated-pose-estimation/) does not work because it was built on of very old version of matlab & Google protocol buffers.

Found and read paper for the open source human pose estimation software [here](http://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/people-detection-pose-estimation-and-tracking/pictorial-structures-revisited-people-dectection-and-articulated-pose-estimation/)

**TODO:** Install Matlab

**01/13/2015** Started looking for a human pose estimation algorithms. Incentive: if we can track the limbs, the path can be estimated from the position of the legs/torso/head.

**01/12/2015** Built a sample program which is able to detect position of a bodies and draw rectangles around them. Negative aspects: 
* Not real-time performance. 
* Sometimes not accurate.

**TODO:** How to detect the path?

**01/07/2015** Read article about human body detection by Dalal, Navneet, and Bill Triggs "Histograms of oriented gradients for human detection". Hog descriptors and trained models are implemented in OpenCV libraries.