# Overview

Visit our YouTube page for tutorial video.

![](https://github.com/yanhw/MultiTemplateDriftCorrection/blob/main/app/src/main/resources/images/Empty%20Input.png)

1. Menu bar for more setting options
2. Setting panel for user input. Use ">>" and "<<" buttons to navigate between different steps. ">>" option will becomes enabled once necessary requirements are met.
3. Input image sequence is displayed here.
4. Intermediate and final output images are displayed here.
5. Status panel for useful information.

# Input-Output Step

![](https://github.com/yanhw/MultiTemplateDriftCorrection/blob/main/app/src/main/resources/images/IO%20Option.png)

1. Select the location of input images. Alternatively, user can also drag and drop the folder to the setting panel. There must be at least two files
2. Select the location of output images.
3. This should be chosen before setting input directory.
4. If selected, existing files in the output directory might be overwritten. See file structure for more details
5. The input image sequence is displayed here.
6. Use this panel to adjust magnification level of the image
7. Use the panel to navigate to different frames of the input image sequence

# Template Matching
![Template Matching](https://github.com/yanhw/MultiTemplateDriftCorrection/blob/main/app/src/main/resources/images/Template%20Matching.png)

1. Details of movie segments.
2. Select rectangle area here as template. The template will be added to the segment that includes the current frame. (For example, if the image sequence is divided to two parts: frame 0-199 and frame 100-300. The template selected at frame 150 will be added to the second segment.
3. The template selected at 2 will be confirmed.
4. Select a row in the table and press this button, the template at the selected segment will be removed.
5. A new segment starting from the current frame in 2 will be created. (Note: Each segment must have at least 2 frames)
6. Select a row in the table and press this button, the selected segment will be merged with the previous segment. (Note: The first segment cannot be removed.)
7. When selected, a Gaussian filter will be applied to both templates and input images before template matching. Later during drift correction step, raw input images will be used. Use "Advanced Setting" to adjust parameters for the Gaussian filter.
8. Press this button to start template matching. This button is activated only if templates are set for all segments. When template matching is running, press this button to cancel the process.
9. Press this button to load an existing drift file from previous sessions (hence skip the template matching). Alternatively, drag the drift file to the top part of interface can achieve the same effect.
10. Selected templates can be viewed here.

# Drift Editing

![Drift Editing](https://github.com/yanhw/MultiTemplateDriftCorrection/blob/main/app/src/main/resources/images/Drift%20Editing.png)

1. View detected drift here. Drift can be edited by editing the numbers in this table.
2. View the polynomial fitting parameters here. The degree of polynomial can be edited by editing the numbers in this table.
3. The drift is plotted here.
4. Select a row in 1 and press this button, a new segment starting from the selected row will be created.
5. Select a row in 2 and press this button, the selected segment will be merged with the previous segment. (Note: The first segment cannot be removed.)
6. When selected, fitted drift (red points in the plot) will be used for drift correction. When unselected, raw drifts (the numbers in 1, blue points in the plot) will be used for drift correction.
7. If selected, existing files in the output directory might be overwritten. See file structure for more details. (This button is synchronized with the overwrite button in Input-Output Step.)
8. Run drift correction.
9. Drift correction result can be viewed from this tab. 