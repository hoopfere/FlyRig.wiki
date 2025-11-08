# Tracking and automated scoring instructions
---

## Part 1: Create Movies for Each Behavior Chamber

1. Launch **MATLAB**.
2. Ensure the `multiVideoCrop.m` function is in the **MATLAB Path**:
   - MATLAB can only run functions that are either:
     - in the current folder, or  
     - on the MATLAB path.
   - To check your path, type:
     ```matlab
     path
     ```
   - To add a folder to your path:
     ```matlab
     addpath('C:\path\to\your\folder')
     ```
3. In the Command Window, type:
   ```matlab
   multiVideoCrop
   ```
4. Select the folder containing the movies to process.  
   > ⚠️ The videos must all be the same format (same number of chambers in the same positions).
5. Drag a line across a known distance (e.g., diameter of a chamber) and enter the distance in **mm**.
6. Enter the configuration of the chambers:
   - **Number of chambers (total)**
   - **Size** (diameter in mm)
   - **Number of rows**
   - **Number of columns**
7. After clicking **OK**, MATLAB will compute a background image (this may take a moment).
8. A frame will appear with rectangles (ROIs) overlaid for each chamber. Adjust each ROI so it aligns with its chamber.  
   - The ROI number will be appended to the output movie filename.
9. Close the window to proceed to the next movie.
10. The output will be one `.mp4` movie per chamber, labeled with its ROI number.

---

## Part 2: Running FlyTracker

ℹ️ Official User Guide: <https://kristinbranson.github.io/FlyTracker/userguide.html>

1. Launch FlyTracker in MATLAB by typing:
   ```matlab
   tracker
   ```
2. Select the folder containing the movies to track.
3. **Calibrator recommendations:**
   - Works best with **"Automatically detect chamber"** selected.
   - Leave **"Fixed"** unchecked.
4. For speed, we usually track movies using **parallel processing**.  
   - If an error occurs during tracking, move the movie to a new folder and track it later using **only one core**.
5. Tracks can be visualized using the `visualizer` function.

---

## Part 3: JAABA Automated Behavior Detection

ℹ️ JAABA Documentation: <https://jaaba.sourceforge.net>

1. Download behavior classifiers for **lunging** and **wing extension** from the lab wiki.
2. Classify behaviors and visualize data using **JAABAPlot**:  
   <https://jaaba.sourceforge.net/PlottingResults.html>
