This is an example workflow for calculating a hurricane footprint.  This should confirm that everything is working as expected, and dependencies are working correctly.

### Step 1: Load Catalog
Navigate to the hurricane file load page, and click "Load Default Hurdat File".  This will load the NOAA HURDAT Historical catalog.  If this doesn't work for some reason, use the "Browse" button to select `Path\To\FlaPyDisaster\Documentation\Hurricane\HURDAT\hurdat2-1851-2015-070616.txt` and click the "Load File" button.

![Load Catalog](https://github.com/cliftbar/FlaPyDisaster/tree/master/FlaPyDisaster/Documentation/WorkflowGifs/DefaultHurdatLoad.gif)

### Step 2: Calculate Footprint
The next step is to calculate a hurricane.  Select an event from the dropdown and click "Calculate Event Grid", using default settings.  *1851_3_UNNAMED_AL* is recommended, since it is very small and will calculate quickly, but any event can be selected here.  Click "Save To Raster" to save the event files (located in `Path\To\FlaPyDisaster\users\events\hurricane`), and click "To Map V2" to proceed to the visualization.

![Calculate Footprint](https://github.com/cliftbar/FlaPyDisaster/tree/master/FlaPyDisaster/Documentation/WorkflowGifs/CalculateHurricane.gif)

### Step 3: View Event On Map
The next step is to show the event on the map.  The onscreen slider above the map/data table will adjust the split view between the two.  Open the "Event" modal to select what to display, and zoom into the map to see the event.  The "Display" modal has a menu to adjust the color scheme.  Color schemes can be created and saved for future use (the are stored `Path\To\FlaPyDisaster\users\user_config\user_config.ini`

![View Event](https://github.com/cliftbar/FlaPyDisaster/tree/master/FlaPyDisaster/Documentation/WorkflowGifs/	ViewMap.gif)