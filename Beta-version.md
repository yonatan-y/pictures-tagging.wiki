This version is an advanced version based on Alpha Version.  
A big advantage of this version is the grafical user interface:  
all of the cammands in Alpha version can be applied easily  
by anyone without programming knowledge or command line.  
It has modern look, and simple to use.  

In addition, there are extra features:  
1) Results of any detection type can be stored.  
2) There is an option to perform an advanced search with number  
of options.  

This is a local program consists of several windows that the user  
can navigate to each one of them through a main menu:

### Tag/Store window:  
Features:  
* Open an image from local memory and display it.  
* Run image proccesing on the selected image (choose from various  
detection types).  
* Store results after the image proccesing.  
* The results will be saved in Elasticsearch index in accordance  
to the selected detection type (each detection type has its own index).  

### Edit storage window:  
Features:  
Display each index in the storage as a separate frame in the window.  
Each frame that represents index has options to:  
* See the images that it contains (the images are represented by their  
unique name and suffix).  
* Choose and delete (both from window and storage) the chosen images.  
  
In order to save runtime and memory space, there is an option to load  
more content for each index (50 images at once).  
**Note:** same image (same id) can be found in all indices.  

### Search content window:  
Features:  
* Search image by the unique id.  
* Choose where to search (specific indices or all of the indices).  
* Results will show if the image is in storage or not.  
* If the image was found in storage, there is an option to see the  
processing results content.  
  
### Search images window:  
Features:  
* Search images by keywords.  
* Advanced search:  
1)Choose indices to search in.  
2)Choose results with a specific level of confidence (or higher).  
* The results will be displayed on screen.  
  
In order to save runtime and memory space, there is an option to load  
more results (10 images at once).  




