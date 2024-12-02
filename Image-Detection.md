# Strategy

Search for blobs with correct diameter, shape and temperature.

These 3 parameters are known, we can check if there are any spots on the image that match these rules.
But we don't want to check for 100% hits, there must be a margin for error. We can calculate the physical
size of one Pixel using the height and the camera field of View.

# Possible Functions from OpenCV

## Template Matching

https://docs.opencv.org/4.x/d4/dc6/tutorial_py_template_matching.html

## Circle Detection

https://docs.opencv.org/4.x/da/d53/tutorial_py_houghcircles.html

## Blob detection

https://www.scaler.com/topics/blob-detection-opencv/

