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

## Sprint 4 (26.7.2019)
### Plan
* Test different models with pass photos
* Test different models with twisted faces
* Create a load_model for saved models
* Create and apply a filter, which uses light / color intensities as mask
* Create a visualization for testing and comparing estimated value with ground truth
* Create a grayscale image dataset from given images
### Outcome
* Tested a couple of best performing models
* Created a filtered dataset, which masks images with color intensities
* Created a script, which loads existing model
* Created a visualization part for testing, which visualizes ground truth and estimated value
* Created a grayscale image dataset from given images

## Sprint 5 (9.8.2019)
### Plan
* Test grayscale models with pass photos
* Test grayscale models with twisted faces
* Create a couple of greyscale models with different parameters
* Modify parameters to improve performance
* Write a short report about things tried
* Write about data creation part
### Outcome
* Tested out and visualized grayscale and RBG networks
* Created a few new grayscale models and improved performance a bit
* Created a test_CNN.py file for large-scale testing
* Created read_pgm_files.py for making Yale (.pgm) dataset readable

## Sprint 6 (23.8.2019)
### Plan
* Finalize the code by commenting and creating instructions
* Create a Powerpoint about subject
* Write a short report about things tried
* Write about data creation part
### Outcome
* Commented most important code blocks and removed redundant code
* Created instructions and Powerpoint to summarize the subject
* Wrote a report about things tried in the past and possibilities of future
* Wrote about data creation and Keras CNN part (those are not yet in thesis)
* Created a predict tool for only predicting estimated angle