# 1. INTRODUCTION

## 1.1. Purpose
The purpose of this project is to deliver a system that will allow a researcher to upload images and videos, and allow users to apply labels to these images and videos.

## 1.2. Scope
Our system is a data labeling system. It allows for objects in images and videos to be labelled. The images and videos are uploaded by a researcher and are labelled by users. These labels will be stored in a database and will be rated according to their percentage accuracy.

## 1.3. References
Please refer to this video  [Vatic](http://www.cs.columbia.edu/~vondrick/vatic/)  

# 2. OVERALL DESCRIPTION

## 2.1. Product Functions
The main function of our system is to label objects found in images and videos. Other functions include: uploading images and videos, rating a label, viewing the ratings of labels for an image or video and viewing an average of the ratings.

## 2.2. User Characteristics
An administrator may upload images and videos.
A user may apply labels to objects in the images and videos.

## 2.3. Constraints, Assumptions and Dependencies
Our assumptions:
* The researcher is the only user able to upload images and videos.
* Only images will be uploaded for the first sprint.


# 3. SPECIFIC REQUIREMENTS

## 3.1. Functions
The main function of our system is to label objects found in images and videos. Other functions include: uploading images and videos, rating a label, viewing the ratings of labels for an image or video and viewing an average of the ratings.

## 3.2. Performance Requirements

Req-1: The system should allows users to register.

Req-2: The system should allow users to log in.

Req-3: The system should allow the product owner to log in.

Req-4: The system should give the product owner an option to upload images with a list of labels.

Req-5: The system should be able to load random images for users to label.

Req-6: The system should rate labels according to percentage accuracy.

Req-7: The system should calculate an average of the ratings.

Req-8: The researcher should be able to view the ratings and the average of the ratings.

## 3.3. Design Constraints
* Time
* Only the researcher may upload images and videos.
* The user interface will be designed for ease-of-use.

# 4. QUALITY

## 4.1. Validity Checks
* Consistency check
* Realism check
* Verifiability check
* Completeness check
## 4.2. Quality Requirements
* The user interface of the data labeling will be designed  for ease-of-use and will be appropriate for a computer-literate user community with no additional training required.

# 5. DIAGRAMS

## 5.1. Deployment Diagram

![Deployment Diagram](https://github.com/Rovholo/datalabel/blob/master/Deployment%20Diagram.png)

## 5.2. Component Diagram

![Component Diagram](https://github.com/Rovholo/datalabel/blob/master/componentdiagram(1).png)

## 5.3. Use Case Diagram

The use case diagram provides an overview of the set of use cases and the actors that interact with them. Our system has two actors: the administrator (Richard) and the user. The administrator is responsible for uploading images and managing labels. The user labels images uploaded by the administrator.
![Use Case Diagram](https://github.com/Rovholo/datalabel/blob/master/usecasediagram(1).png)

## 5.4. ERD

![Entity Relationship Diagram](https://github.com/Rovholo/datalabel/blob/master/SDProjectERD.png)