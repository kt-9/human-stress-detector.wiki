## Bibliography

###### 1. Aggarwal, J.K.; Cai, Q., "Human motion analysis: a review," Nonrigid and Articulated Motion Workshop, 1997. Proceedings., IEEE , vol., no., pp.90,102, 16 Jun 1997 doi: 10.1109/NAMW.1997.609859 

A survey paper describing main approaches to modeling human motions from 2D images.

###### 2. Dalal, Navneet, and Bill Triggs. "Histograms of oriented gradients for human detection." Computer Vision and Pattern Recognition, 2005. CVPR 2005. IEEE Computer Society Conference on. Vol. 1. IEEE, 2005.

Paper describes method to track the position of human body in an image. Uses trained SVM for detection. Implemented in OpenCV library. <http://docs.opencv.org/modules/gpu/doc/object_detection.html>(**Checked**, implemented)

###### 3. Felzenszwalb, Pedro F., and Daniel P. Huttenlocher. "Pictorial structures for object recognition." International Journal of Computer Vision 61.1 (2005): 55-79.

Paper approach to the problem of object detection and specifically for human bodies. It considers the body as a collection of parts with some of them having connection between each other. This imposes addition constraint on the solution space and provides greater accuracy.

###### 4. Felzenszwalb, Pedro F., et al. "Object detection with discriminatively trained part-based models." Pattern Analysis and Machine Intelligence, IEEE Transactions on 32.9 (2010): 1627-1645.

Paper describes method to track the position of human body in an image. Authors add new term "latent SVM" which aims to handle hidden values. Code avaiable at <https://github.com/rbgirshick/voc-dpm> (**Not checked**)

###### 5. Yang, Yi, and Deva Ramanan. "Articulated human detection with flexible mixtures of parts." Pattern Analysis and Machine Intelligence, IEEE Transactions on 35.12 (2013): 2878-2890.

Continues work done in previos papers of Yang, Yi, and Deva Ramanan. Improves the algorithm based on pictorial structures by Felzenszwalb, Pedro F., and Daniel P. Huttenlocher. Garage Willow had an implementation located at <https://github.com/wg-perception/PartsBasedDetector> and at <http://ci2cv.net/software/> (**Not checked**)

###### 6. Eichner, Marcin, et al. "2d articulated human pose estimation and retrieval in (almost) unconstrained still images." International Journal of Computer Vision 99.2 (2012): 190-214.

Paper based on the algorithm developed by Yang, Yi, and Deva Ramanan with additional improvements. Has an open source implementation. Developed in Matlab and available at <http://groups.inf.ed.ac.uk/calvin/articulated_human_pose_estimation_code/> (**Checked**, working, although needs adaptation with newer versions of matlab)

###### 7. Andriluka, Mykhaylo, Stefan Roth, and Bernt Schiele. "Pictorial structures revisited: People detection and articulated pose estimation." Computer Vision and Pattern Recognition, 2009. CVPR 2009. IEEE Conference on. IEEE, 2009.

Paper desribes improved version of limbs detector based on pictorial structures. Also source code and training datasets are available [here](http://www.mpi-inf.mpg.de/departments/computer-vision-and-multimodal-computing/research/people-detection-pose-estimation-and-tracking/pictorial-structures-revisited-people-dectection-and-articulated-pose-estimation/) (**Checked**, not working, too old version of Matlab & Google protocol buffers)