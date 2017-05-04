Welcome to the LEGO-Object-Classification wiki!
For version May 4th, 2017 9 pm:
Debugging objects(fruit detection):
only train with 8 images
![training image](https://www.dropbox.com/s/04tk13357yqwqwg/20170504_201059%5B1%5D.jpg?dl=0)
the irrelevant images are added to make classifier work more efficiently![negative image](https://www.dropbox.com/s/s0x6btt2hh7yo6i/20170504_201106%5B1%5D.jpg?dl=0)
Eventually, the F-RCNN is tested with some image to evaluate the performance![test image 1](https://www.dropbox.com/s/rmsd9h36vgqzt4p/20170504_201120%5B1%5D.jpg?dl=0)
![image test 2](https://www.dropbox.com/s/o1rly90zewj7266/20170504_201129%5B1%5D.jpg?dl=0)
Since the training set is very small, the performance is not very accurate. 
To run this version please download the file frcn_py_150.model and drop it to the folder Output inside the project[https://www.dropbox.com/s/v0y3k2vbc5ziqoy/frcn_py_150.model?dl=0](frcn_py_150.model (to run object recognition))

Note that there are some issues with the object's label
Avocado = Banana
Orange = Orange
Onion = Apple


