### Measurement of VGLUT1 in Images
The steps for this are fairly straight forward, but I will list each individual step and provide an image for direction using ImageJ. First, it's important to note that we don't want to take the fluorescence of the entire image selected. This would be meaningless. However, we do want to analyze our regions of interest (ROIs). For this tutorial, our ROIs are the VGLUT1 positive terminals. 

### Step-wise Overview
1. Select a clean image with minimal noise and background fluorescence & open it in ImageJ.
2. Image>Duplicate...
3. Over the duplicated image (make sure you select proper channel): 
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Image>Color>Split Channels
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Image>Adjust>Threshold
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Click Auto
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Click Apply to generate a binary image
4. Process > Binary > Watershed
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This will split any cells that are too close and were previously processed as a 
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;single particle. This ensures a proper N population during final calculations.
5. At this point, I like to draw a selection over my desired area. 
6. Analyze>Analyze Particles
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A.) Size: 0-Infinity
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;B.) Circularity 0.00-1.00
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;C.) Check the box: Add to Manager
7. Save the ROI Manager
8. Click over to original image (not the duplicated one)
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A.) Analyze>Set Measurements (Click any parameters of interest (Area, Density, Mean 
<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Grey Value, etc...))
9. In the ROI manager, click "Measure"
10. Repeat for different images.

### Image Walkthrough
1.
<img width="773" alt="Screenshot 2024-06-15 at 19 46 41" src="https://github.com/gavinkoma/wikidocs/assets/75688825/f905b360-3f8e-4679-a4ae-a1041d490fa3">
2.
<img width="768" alt="Screenshot 2024-06-15 at 19 47 02" src="https://github.com/gavinkoma/wikidocs/assets/75688825/abb71a3c-61f9-4feb-8c36-8aa49b71cade">
3.
<img width="769" alt="Screenshot 2024-06-15 at 19 47 25" src="https://github.com/gavinkoma/wikidocs/assets/75688825/f218dd28-bfb1-45a0-9f09-c14f7b86cc41">
4. 
<img width="767" alt="Screenshot 2024-06-15 at 19 48 20" src="https://github.com/gavinkoma/wikidocs/assets/75688825/19ab3f5b-e52f-4cff-9a43-69884ac77288">
5.
<img width="765" alt="Screenshot 2024-06-15 at 19 48 57" src="https://github.com/gavinkoma/wikidocs/assets/75688825/0eaab87a-0fe2-4685-b929-a0af6b568663">
6.
<img width="768" alt="Screenshot 2024-06-15 at 19 49 43" src="https://github.com/gavinkoma/wikidocs/assets/75688825/f42ab1f1-c74a-461b-bedf-763ed1c0ad15">
7. Save if you want. Not necessary. 
8.
<img width="763" alt="Screenshot 2024-06-15 at 19 53 46" src="https://github.com/gavinkoma/wikidocs/assets/75688825/705ba08d-0688-4e72-b6eb-36e604d1533c">
9.
<img width="768" alt="Screenshot 2024-06-15 at 19 54 02" src="https://github.com/gavinkoma/wikidocs/assets/75688825/7ead317b-29f4-4e25-a475-b5653e6118ee">
10. 
<img width="770" alt="Screenshot 2024-06-15 at 19 54 31" src="https://github.com/gavinkoma/wikidocs/assets/75688825/57b4f1aa-77f1-4c2f-a4d0-9abcf1c4e39f">


