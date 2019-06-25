Welcome to the CNN_Source_of_Light wiki!
Releases are listed over here with most important tasks.

# Releases

## Sprint 1 (7.6.2019)
### Plan
* Prepare working environment for R&D.
* Have meetings with important persons
* Create training and testing data
* Begin to write and structure thesis
* Read articles about finding the source of light and direction of a light source
### Outcome
* Working environment works as expected
* Created exif-extractor for possible gathering of image GPS data
* Created a working Face3D model used for creating training and testing data for CNN. (not pushed)
* Created color_space_checker to analyze RGB color format intensities and mask images
* Thesis is structured and each section has a TODO list of contents
* At least a dozen of articles were read

## Sprint 2 (21.6.2019)
### Plan
* Create a draft version of CNN
* Finalize and validate training and testing data
* Read articles about CNN implementations and light source detection
### Outcome
* Began to implement (classification) CNN for the problem
* Created compute_angles.py to compute real angles for training and test sets.
* 3D_rotator.js is used to visualize and understand light source in a 3D environment.
* At least a dozen more articles were read.

## Sprint 3 (5.7.2019)
### Plan
* Create a regression based CNN, which works
* Create a release of a working regression CNN
* Test the software with real data
* Fix possible issues with data predictions and data range
* Improve statistical measures of what the script does
### Outcome
* Changed the CNN to regression, as the classification had issues with single values, which had high probability.
* Improved the CNN structure and made minor optimizations, such as changed input size to 64x64x3.
* A couple of statistical methods were implemented
* The network provides useful information about itself (summary, weights, etc.)
