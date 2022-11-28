Here are some useful tips 


## General
### Understand the image sequence before performing drift correction

When the feature moves in the field of view, 

### Use multi-processing
Drift correction for large movie can take a long time.  The software has a default limit on the maximum number of processes 

## Template matching
### When in doubt, run the software to see the result

When the feature of interest is slowly changing, it is unclear how frequently one needs to break the image sequence to smaller parts. In this case, do initial run with a few templates, and let the result of template matching be your guide.

### Use Gaussian filter for images with slowly changing feature

Caution: Gaussian filter can blur away important details, hence making the drift correction worse. As mentioned in the first point, it is important to understand the images first.


## Drift correction
### Cut the fitting polynomials when there is abrupt change in the drift profile

When there is abrupt change in the detected drift, due to reasons such as a shift of stage position or change in experimental condition (e.g. heating, flow of liquid), the drift profile is not smooth, hence it cannot be well-fitted with polynomial. Add cutting points before and after the change happens, and fit each segment with a different polynomial.

### Sometimes, raw drift profile is more accurate than fitted drift

Always watch your image sequence and decide which drift profile best describes them.