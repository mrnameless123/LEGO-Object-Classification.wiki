Welcome to the LEGO-Object-Classification wiki!
For version May 4th, 2017 9 pm:
Debugging objects(fruit detection):
only 8 images is provided for training the network
![training image](https://lh3.ggpht.com/eXnzSC7Z1FN9qSRRSzUwYlVzT7vAtbIdluqk4sNI8sQ9uxaUHz0Ih_KjqiXuHmSjr8tX=h900)


the irrelevant images are added to make classifier work more efficiently![negative image](https://drive.google.com/file/d/0B1OklU3oL591WHhZajJQdzZ0eTA/view?usp=sharing)


Eventually, the F-RCNN is tested with some image to evaluate the performance![test image 1](https://drive.google.com/file/d/0B1OklU3oL591d19lQWNqMGxyWXc/view?usp=sharing)


![image test 2](https://drive.google.com/file/d/0B1OklU3oL591VHVUM0c0Y0N5UE0/view?usp=sharing)


Since the training set is very small, the performance is quite poor. 
To run this version please download the file frcn_py_150.model and drop it to the folder Output inside the 

project[https://www.dropbox.com/s/v0y3k2vbc5ziqoy/frcn_py_150.model?dl=0](frcn_py_150.model (to run object recognition))

alternative link: [https://drive.google.com/open?id=0B1OklU3oL591UFRJclYxbDltNTA](frcn_py_150.model (to run object recognition))

Note that there are some issues with the object's label

Avocado = Banana

Orange = Orange

Onion = Apple


