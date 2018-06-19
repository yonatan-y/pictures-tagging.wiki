In this section you can read all about the course of the project, from the beginnning till the end.  
This includes meetings contents, noteworthy events, work progress, etc.  
  
* [October 2017](#october-2017)  
* [November 2017](#november-2017)  
* [December 2017](#december-2017)
* [January 2018](#january-2018)
* [February 2018](#february-2018)
* [March 2018](#march-2018)
* [April 2018](#april-2018)
* [May 2018](#may-2018)
* [June 2018](#june-2018)
  

## October 2017  
    
### 1/10/2017      

**<u>Meeting</u>**    
**Attendees:** Miriam Allalouf, Royi Itzhak, Hadar Miller, Sergei Levine, Yonatan Yadid.  
**Location:** The National Library of Israel, Givat Ram.  
**Content:** This is the first meeting with head of information systems department, Hadar Miller.  
Hadar told us that the national library possess a very large amount of images.  
Hadar described to us one of the final goals from our collaboration: the national library would like  
to have sort of search engine free for users, that allows to search images by names (tags).  
In order to reach this goal, in general, first we need the system to identify each image by its content and 
classify the images by tags.  
Second, we need the system to identify similar images in order to reduce the total amount of the images.  
Then, we need to build database for the images and tags.  
We decided to to work on 2 projects: Sergei will work on similar images, and i will work on tags.  
For the beginning of my project there will be use of python language and google vision api.  
  
### 22/10/2017 - 31/10/2017
I learned python language and google vision api.  


## November 2017  

### 2/11/2017  
**<u>Meeting</u>**  
**Attendees:** Miriam Allalouf, Yonatan Yadid.  
**Location:** Miriam's office, JCE.  
**Content:** We discussed mainly about google vision api.  
I explained to Miriam how this api works in terms of programming.  
Miriam guided me to start writing code that makes use of the api.  
In addition, i should learn more about the structure of the data received by the api,  
and what is important/relevant about the data.  

### 3/11/2017 - 16/11/2017  
1) I wrote the proposal report and conducted a market survey.  
   The market survey is also written as a chapter in the report.  
2) I implemented the first python program for picture tagging (issue #1).  
   The program gets a picture and returns tags by using google vision api.  

### 19/11/2017  
**<u>Meeting</u>**  
**Attendees:** Miriam Allalouf, Yonatan Yadid.  
**Location:** Miriam's office, JCE.  
**Content:** In the first part of the meeting Miriam reviewed the proposal report  
that i wrote and gave me a feedback.  
In the second part of the meeting i showed Miriam my python program for picture tagging.  
I also updated Miriam about several things that i found out during the work:  
- There are different features for tagging in the vision api that can be used like  
logos detection, labels datection, landmarks detection etc.  
Each feature can be used seperately for a specific picture.  
The current program supports in labels datection.  
- There are two important limitations about the vision api: it supports some specific  
picture pormats, and it supports pictures with maximum size of 4MB.  
  
Hence, we should ask the contact person of the national library about their pictures repository.  
In the third part of the meeting we discussed about the destinations for alpha version  
and beta version.  
Also, we decided to use Elasticsearch as a database and a search engine for the project.  

### 20/11/2017 - 28/11/2017  
1) I learned about [Elasticsearch](https://www.elastic.co/products/elasticsearch), and read the documentation of it.  
2) I added more detection options to the program (isuue #2).  

### 30/11/2017  
**<u>Meeting</u>**  
**Attendees:** Hadar Miller, Elishai Cohen, Miriam Allalouf, Yonatan Yadid.  
**Location:** The National Library of Israel, Givat Ram.  
**Content:** At this meeting i first met my contact person (Elishai).  
The purposes of the meeting were:  
* To update everyone about my progress so far.  
* To ask questions that are necessary to proceed.  
* To discuss about the continuation of the project.  
  
I told about my implementation for the detection options and explained about the  
received data for each option.  
My questions:  
* How many tags should be stored for each image?  
* What other information should be stored except from the tag description?  
* Is there a need to redefine and merge tags with common words?  
* What detection type should be used for each image?  
* What are the different sizes and formats of the images?  
* What is the unique ID of an image?  
  
My notes:  
* All of the data is represented in english.  
There is an option to use Google Translate API in order to translate to hebrew.  
* Each detection type can be used separately, and the structure of the data depends  
on the detection type.  
  
Answers summarization and project continuation:  
For the beginning there should be stored as much data as possible.  
This includes the number of tags, additional information except from the tag  
description, tags with common words, and any other detection type data.  
All of the given images will meet the limitations of the vision api.  
A unique ID is the name of the image.  
I should add text detection (for images like maps or posters), and 2 options to change  
an image (in case of faces detection there should be an option to draw a frame  
around the faces and an option to cut the faces from the image).  
I will get an access to a server of the national library and a small repository  
of images to run different tests.  
  

## December 2017  

### 5/12/2017 - 8/12/2017  
1) I added text detection option and learned about the response from the vision api  
for this type of detection.  
I tried to conclude what information in the response may be useful for the needs of  
the national library.  
One important conclusion it that there are possibilities to find the location of the  
text in the image and extract the text fron the image.  
In this way it will allow to mark the text appearance in the image, or search images  
by the actual text - a big advantage for a search engine.  
2) I implemented the options to mark or cut faces in images (issue #4).  

### 14/12/2017 - 20/12/2017  
Except for the alpha version implementation we decided on, at the last meeting  
Hadar and Elishai described another task they want to accomplish :  
they would like to take a pretty massive amount of images and run a labels detection  
and data storing on all of these images by a single command, meaning continuous program.  
My goal was to log all needed details when running a command like that.  
I also tried to measure and estimate the scalability depending on several criteria  
e.g. the amount of images, size of images, type of detection, and type of storage.  

### 22/12/2017 - 31/12/2017  
I worked on the code for data storing (issue #5).  
After implementing the basic needed functions such as indexing, deleting and  
getting documents from storage, i did the first checks without resources of the  
national library (neither server for the storage, nor images repository).  
My elasticsearch database was installed locally on my computer, and the images  
repository was a collection i gathered from different places.  
When everything will be checked and ready for use, it is just a decision of how  
to configurate the real database depending on the real repository and wanted  
processing (in terms of storage size).  
During this work i found that the range of the data to save for each detection  
type for a single image is between 0.1MB - 2MB.  
After reading the elasticsearch documentation i found that there is a possibility  
to store documents of at least 100MB, which is enough for all detection types  
together, but it will be more efficient to create a different index for each  
detection type.  
Therefore i opened issue #7.  

## January 2018  

### 2/1/2018 - 8/1/2018  
1) I improved the code for data storing.  
I added more useful functions for statistics description, and handled  
errors in the code.  
2) I created the UML diagrams for the alpha version report.  
You can find the final diagrams in the repository.  

### 10/1/2018 - 15/1/2018  
1) I started working on the interactive terminal menu  
for the alpha version (issue #6).  
During the work, because of time constraints, i decided to implement the storage  
part in alpha version only for the detection type of labels.  
There is a pretty long work to do in order to change storage functionality  
for all detection types, so i will do that for the beta version.  
2) I worked on the alpha version report.  
I completed all of the new chapters that were added (in addition to the proposal  
report chapters), and updated the content of the existing chapters such as  
URD and table of risks.  

### 16/1/2018  
**<u>Meeting</u>**  
**Attendees:** Miriam Allalouf, Yonatan Yadid.  
**Location:** Miriam's office, JCE.  
**Content:** At this meeting i showed Miriam my progression so far.  
I showed her the updated alpha version report and described what work  
is stil need to be done about the report until the submission of the  
alpha version.  
Next, i showed her the current interactive terminal menu and its functionality  
by running the program and testing some examples e.g. tagging a new image,  
storing a new image, searching images related to a specific tag etc.  
Next, i showed her the code architecture and explained her about the  
files/modules, functions, variables and the collaboration in the system.  
At the end of the meeting we created a contact with Elishai and updated him  
about the incoming completion of the alpha version.  
Elishai told us that he added money (200$) to my google account,  
so i can keep using the google vision api.  
We agreed to set a meeting at the national library in order to get access  
to their sever and images repository.  

### 20/1/2018 - 28/1/2018  
1) I completed the interactive terminal menu for alpha version.  
2) I made a powerpoint presentation and a short video for alpha version submission.  
3) I completed the alpha version report.  
  
## February 2018  

### 1/2/2018 - 9/2/2018  
1) I added the option to create index for each detection type, so it is  
stored separately.  
2) I learned about python gui programming.  
I decided to use TKinter, which is the python interface to the TK GUI  
toolkit shipped with python.  

### 20/2/2018  
**<u>Meeting</u>**  
**Attendees:** Miriam Allalouf, Royi Itzhak, Sergei Levine, Yonatan Yadid.  
**Location:** Mevaseret mall  
**Content:** At this meeting Sergei and I described what we have accomplished  
so far and what are the final goals (basically, what is the alpha version  
and what will be in the beta version).  
The four of us talked about the two projects and how we can integrate them.  
The main idea: I will store all images that contain faces in a single index,  
and Sergei will be able to get access to the index in order to run his  
face recognition on the images.  
After that we can store his results in the same storage.  

## March 2018  

### 4/3/2018 - 9/3/2018  
1) I fixed some of the chapters in the alpha version report, according to  
the notes i received after the submission.  
2) I drew a sketch of each window in beta version and decided about a general  
functionality for each window.  
Full description for beta version can be found [here](https://github.com/yonatan-y/pictures-tagging/wiki/Beta-version).  

### 13/3/2018 - 25/3/2018  
1) I implemented the main window and the 'Tag/Store' window of beta version.
2) I added description and explanation to the uml diagrams in the report and wiki.  

### 27/3/2018  
**<u>Meeting</u>**  
**Attendees:** Elishai Cohen, Mickael Czarny, Sergei Levine, Yonatan Yadid.  
**Location:** The National Library of Israel, Givat Ram.  
**Content:** At this meeting Sergei and i got a short guidance about the research  
platform of the national library.  
Also, each one of us received a user name and a password in order to connect  
to the platform.  
The platform provides us an images repository and allows us to create virtual  
machines for testing our projects on the repository.  

## April 2018  

### 4/4/2018 - 13/4/2018  
1) I added functionality to the 'Tag/Store' window, including all GUI commands  
(like commands for buttons) and integration with the modules (tagging.py, storage.py).  
2) I implemented the 'Edit storage' window.  

### 16/4/2018 - 27/4/2018  
1) I updated the 'Tag/Store' window:  
one of the final goals in the project is to provide a search options and display images  
that represent the results of a given search.  
In order to do that, there is a need to save the path of any image along with its  
processing results, in the Elasticsearch.  
2) I added functionality to the 'Edit storage' window.  
3) I implemented the 'Search content' window.  

## May 2018  

### 1/5/2018 - 13/5/2018  
1) I added functionality to the 'Search content' window.  
2) I signed in to the platform of the national library, and created a virtual machine.  
I intsalled my system in the virtual machine in order to be able to run the system  
in the virtual machine, where i can find the images repository that i need to work on.  
3) I updated alpha.py.  
While working on beta version, i needed to change the code of some existing modules  
from alpha version (changes like functions parameters and return values).  
Therefore, i changed the code of alpha.py to support the changes of the used modules.  
The alpha version will be used for working on the virtual machine because it is easier  
than a GUI version for that purpose.  
4) I implemented bulk_processing.py.  
This file implements the process of tagging and storing a massive amount of images  
automatically and as fast as possible.  
It will be used for the images repository provided by the national library.  

### 16/5/2018 - 24/5/2018  
1) I worked on the images repository of the national library in the virtual machine.  
I used my system to run image processing with labels detection and faces detection  
for each image and save the results for each type (total of 5,000 so far).  
The results of the faces detection can be beneficial for the project of Sergei.  
2) I implemented the 'Search images' window.  
This window should simulate a search engine for all of the images that has been  
processed already and the results of the images are stored.  
3) I converted the code of the main module (beta.py) to be represented by class  
like all other windows in beta version.  

### 27/5/2018 - 31/5/2018  
1) I implemented functionality to the 'Search images' window.  
2) I documented the code of all files of beta version.  

## June 2018  

### 3/6/2018 - 7/6/2018  
1) I did minor changes in the code of some files.  
2) I updated the tests program and ran it on the latest system's version.  
3) I updated UML diagrams.  
4) I completed the final report.  

### 10/6/2018  
**<u>Meeting</u>**  
**Attendees:** Miriam Allalouf, Yonatan Yadid.  
**Location:** Miriam's office.  
**Content:** At this meeting I presented to Miriam the latest version of the  
implemented system and the final report.  
Miriam gave me some comments about the report, and we also talked about setting  
a meeting with Elishai at the national library to show him the progress and  
the results of the work on their images repository.  

### 11/6/2018 - 13/6/2018  
1) I fixed some parts of the final report according to Miriam's comments.  
2) I made a short presentation and a video for the final submission.  







 









 






 

 
 






  
 



