## Log

#### This is the project log, where you can track the major and minor improvements. 

**01/15/2015** Found a list of datasets for pedestrians: <https://www.cs.utexas.edu/~chaoyeh/web_action_data/dataset_list.html>
**TODO** Download videos for testing of path detection.

**01/15/2015** Found the first open source full and upper body detector at <http://groups.inf.ed.ac.uk/calvin/articulated_human_pose_estimation_code/>. Needs matlab (at least matlab run-time) to run.

Found another open source human pose estimation software [here]<http://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/people-detection-pose-estimation-and-tracking/pictorial-structures-revisited-people-dectection-and-articulated-pose-estimation/>
**TODO:** Install Matlab

**01/13/2015** Started looking for a human pose estimation algorithms. Incentive: if we can track the limbs, the path can be estimated from the position of the legs/torso/head.

**01/12/2015** Built a sample program which is able to detect position of a bodies and draw rectangles around them. Negative aspects: 
* Not real-time performance. 
* Sometimes not accurate.

**TODO:** How to detect the path?

**01/07/2015** Read article about human body detection by Dalal, Navneet, and Bill Triggs "Histograms of oriented gradients for human detection". Hog descriptors and trained models are implemented in OpenCV libraries.
