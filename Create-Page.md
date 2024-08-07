**The Create Page is where the user will create 3 panels that will then be passed on to the Publish Page**

# CreateToolsCanvasPaperJS
This component is the parent component that contains everything needed to create the full drawing application.  
 
## PaperJS
This component utilizes the PaperJS library in order to accomplish drawing to a layered canvas.  The documentation for that library can be found here: [http://paperjs.org/](http://paperjs.org/)  
The team experimented with alternative libraries, such as FabricJS, however we could not find any other library that supported layering like this one does. 

## useEffect - setup
* The `useEffect `function is used in order to setup the project.  It is here that we set any necessary references as well as initialize the PaperJS project
* `useEffect(() => {}, [])` runs only once, after the initial page render, as specified by the empty square brackets ([]).

**Variables:**
* `view`: A reference to the PaperJS project's view on the user's screen
* `canvasProject`: The currently active PaperJS project
* `backgroundLayerReference`: Reference object for the background layer
* `layer1Reference`: Reference object for the 1st layer
* `layer2Reference`: Reference object for the 2nd layer

## Tools
* The Tool() class is a container that holds all of the necessary mouse/touch event handlers to make our various paint program tools work. Whenever we want to implement a new paint tool, we use a Tool class.
* Only one tool is active at a time. When it is necessary to switch tools, we call the activate() method that is on the Tool we want to use.

<details>
<summary>Pen Tool</summary>

**Variables:**
* `penTool` - paperJS tool object that handles canvas interactions
* `penOptionsEnabled` - boolean used to determine if pen tool selection is displayed and interactable (used in findSelected() function that handles activating tools)
* `penPath` - a paper.Path object that holds point data of where the user's mouse moves to when using the pen
* `penSize` - integer used to specify the size of the pen brush
* `penColor` - string used to specify the color of the pen brush

**How it Works:** 
* `penTool.current.onMouseDown()`
  * Creates a new penPath and sets it's drawing attributes to what has been specified in the penOptions component
* `penTool.current.onMouseDrag()`
  * Adds the user's current mouse position to penPath in order to continue drawing

</details>

<details>
<summary>Eraser Tool</summary>

**Variables (NOTE THAT SOME VARIABLES ARE REACT HOOKS AKA useState SO THEY PERSIST AMONG DIFFERENT MOUSE FUNCTIONS):**
* `eraserPath` - a Path() object that holds the drawn user path that is to be erased
* `eraserSize` - determines the radius of the erased path
* `tmpGroup` - a Group() that holds the current active layer to be masked over
* `mask` - a Group() with eraserPath as the clip mask and tmpGroup as the base


**How It Works (NOTE THAT IF STATEMENT IS USED AT TOP OF ALL MOUSE FUNCTIONS TO MAKE SURE NOTHING HAPPENS WHEN ACTIVE LAYER IS LOCKED):**
* onMouseDown 
  * Instantiates the tmpGroup, making the entire active layer a child of it
  * Creates the mask object and assigns [eraserPath,tmpGroup] as children
* onMouseDrag 
  * Adds points from the mouseMove event to the eraserPath
* onMouseUp
  * Rasterizes the layer
  * Clears TmpGroup and Mask

**Additional Notes:**
* This tool rasterizes the entire layer for optimization purposes. Once you erase, you can't further edit any vector objects you had in that layer.


</details>

<details>
<summary>Fill Tool (WIP)</summary>

**Variables:**
* `fillTool` - paperJS tool object that handles canvas interactions
* `fillOptionsEnabled` - boolean used to determine if the fill tools section is displayed and interactable
* `fillColor` - string used to specify the color of the fill tool

**How It Works**
* `fillTool.current.onMouseDown()`
  * Creates a rectangle the size of the canvas and fills it with the color specified by the user in the fillOptions component

</details>


<details>
<summary>Shape Tool</summary>

**Variables (NOTE THAT SOME VARIABLES ARE REACT HOOKS AKA useState SO THEY PERSIST AMONG DIFFERENT MOUSE FUNCTIONS):**
* `shapeOptionsEnabled` - boolean used to determine if shape tool selection is displayed and interactable (used in findSelected() function that handles activating tools)
* `shapeBorderColor` - string used to specify the color of the shape border
* `shapeFillColor` - string used to specify fill color of the shape
* `shapeBorderWidth` - integer used to specify how thick the border surrounding the shape is
* `dashedBorder` - boolean used to determine if the shape should have a dashed border
* `startPoint` - point where user first clicks their mouse (beginning of shape creation)
* `endPoint` - point where user releases their mouse (end of shape creation)
* `shapeStates` - enum with all different possible shape options (rect, line, ellipse)
* `shapeSelected` - integer used with above enum to find which shape option user has selected
* `currentShape` - current potential shape being created
* `mouseDragged` - boolean to check if user dragged their mouse (created shape)
* `shapeTool` - the tool itself (used to run mouse functions) 

**Functions:**
* `clearStates()` - resets shape states back to their initial values
* `drawShape()` - draws created shape to the screen based on shape options selected
* Finds which shape the user has chosen and creates a path that matches
* Sets the path’s style to the user’s chosen style (fillColor, strokeColor, strokeWidth, dashedBorder)

**How It Works (NOTE THAT IF STATEMENT IS USED AT TOP OF ALL MOUSE FUNCTIONS TO MAKE SURE NOTHING HAPPENS WHEN ACTIVE LAYER IS LOCKED):**
* onMouseDown
  * Sets where user clicks as start and end point of selection
  * Defines and draws currentShape to screen
* onMouseDrag
  * Removes last child of active layer (otherwise dragging mouse shows multiple shapes)
  * Updates created shape according to where user drags their mouse
  * Defines and draws currentShape to screen
  * setsMouseDragged to true
* onMouseUp
  * AND mouse was dragged
    * Gets rid of previous temporary shape using canvasProject.activeLayer.lastChild.remove()
    * Finishes drawing shape (with final endPoint)
  * Resets shape states (regardless of if mouse was dragged)

</details>


<details>
<summary>Text Tool</summary>

**Variables:**
* `textOptionsEnabled` - boolean used to determine if the text tools section is displayed and interactible
* `textFont` - string that determines the font family of the text being printed to the layer (supports default fonts as well as any imported fonts
* `textSize` - integer that determines the size of the text
* `textFontWeight` - string that determines the font weight of the text being printed to the layer (can only be normal, bold, or italic)
* `textAlign` - string that determines the justification/alignment of the text being printed to the layer (can only be left, center, or right)
* `textColor` - string that determines the color of the text being printed to the layer
* `textTool` - the tool itself (used to run mouse functions)
* `textPath` - text drawn to the canvas (PointText)
* `textToolTyperReference` - reference to the textarea element (used to show an editable text form to the screen)
* `isWriting` - boolean that determines what state writing is in
* `startTextPoint` - point to draw the text starting at

**How It Works**
* onMouseDown
  * First click (or !isWriting)
    * Starts writing process (sets `isWriting` to true)
    * Sets up textarea and points for the writing process
    * Creates a textarea element for the user to write in and sets up a ref to it
    * Adds that textarea element to the DOM
  * Second click (or isWriting)
    * Hides the textarea element
    * Sets the content written inside the textarea element as the text to draw to the screen (`textPath`) and then removes the textarea element
    * Draws the user's writing to the layer using `textPath`
    * Resets `isWriting` to false as the user is no longer writing

</details>

<details>
<summary>Selection Tool</summary>

**Variables (NOTE THAT SOME VARIABLES ARE REACT HOOKS AKA useState SO THEY PERSIST AMONG DIFFERENT MOUSE FUNCTIONS):**
* `startSelectPoint` - point where user begins selection (first clicks their mouse)
* `endSelectPoint` - point where user ends selection (releases their mouse)
* `selectionInfo` - array of information about selection to be passed onto the transform tool (shown bounds/rect + selectedArea)
* `rasterInfo` - array of information about rasters to be passed onto the transform tool (in this case the rasterized canvas layer itself)
* `selectMouseDragged` - boolean to check if user dragged mouse (aka selected an area)
* `areaSelected` - boolean to check if user has already selected an area (helps with errors when reselecting an area)
* `selectTool` - the tool itself (used to run mouse functions) 

**Functions:**
* `resetSelectStates()` - resets all select state variables after selection is done (note that this doesn’t include areaSelected as it needs to persist in the transform tool)
* `drawSelectedArea()` - creates rect that shows the area selected and draws it to the screen
* Also sets up rect to remove on next mouse release (so it does not persist upon reselecting or changing tools)

**How It Works (NOTE THAT IF STATEMENT IS USED AT TOP OF ALL MOUSE FUNCTIONS TO MAKE SURE NOTHING HAPPENS WHEN ACTIVE LAYER IS LOCKED):**
* onMouseDown
  * Sets where user clicks as start and end point of selection
* onMouseDrag
  * If an area had been previously selected, removes last child of active layer (otherwise dragging selection shows multiple rects)
  * Updates selected area of canvas according to where user drags their mouse and draws that to the screen (updates necessary booleans as well)
* onMouseUp
  * If user has selected an area (`selectMouseDragged` is true)
    * AND active layer is not empty
      * Finishes drawing rect of selected area (with final `endSelectPoint`)
      * Gets selected area through translations from canvas coordinates to pixel coordinates (needed for subraster function)
      * Updates `selectionInfo` array with info needed to pass onto transform tool
    * AND active layer is empty
      * Doesn’t get selected area, instead resets areaSelected and selectionInfo
    * FOR BOTH
      * Resets selection states

**Additional Notes:**
* Upon first activation of the select tool (in select else if of findSelected() function which can be found under the FUNCTIONS section)
  * Rasterize is called when select tool (done so canvas does not need to be rasterized again upon transforming)
  * Clears previous selection and sets selected property to false if user has been transforming and new area has been selected
  * Resets any previous states (selectionInfo & areaSelected)
* `setAreaSelected(false)` is called upon multiple times when changing tools and clearing layer
* `getSubRaster(rect)` copies the specified area of the raster as a new raster placed in the same place as the original raster. (find more info on Rasters here: http://paperjs.org/reference/raster/)
</details>

<details>
<summary>Transform Tool</summary>

**Variables (NOTE THAT SOME VARIABLES ARE REACT HOOKS AKA useState SO THEY PERSIST AMONG DIFFERENT MOUSE FUNCTIONS):**
* `selectionInfo` - array of information about selection (shown bounds/rect + selectedArea)
* `rasterInfo` - array of information about rasters 
* `isTransforming` -  boolean to check if user has already been transforming (only runs on first activation of transform tool, used for selected area set up)
* `transformInfo` - array of information needed for transform (shown bounds of selected area)
* `transformAction` - string describing action the user is doing (moving, resizing, rotating, etc.)
* `oppositeCorner` - point the selected area is scaled from
* `prevOppCornerName` - name of previous corner opposite to one clicked (used for flipping selection)
* `oppCornerName` - name of current corner opposite to one clicked (used for flipping selection)
* `transformMouseDragged` - boolean to check if user dragged mouse
* `scaleFactorX` - number the selection is multiplied by horizontally when resizing
* `scaleFactorY` - number the selection is multiplied by vertically when resizing
* `hitOptions` - object containing specifics of the hit-test (what to check for, the tolerance, etc.)
* `transformTool` - the tool itself (used to run mouse functions) 

**Functions:**
* `clearSelection()` - checks if previously was transforming and resets rasterInfo and any other states accordingly
* `clearAreaSelected(selection: paper.Path.Rectangle)` - gets the area selected and erases that area from the original rasterized canvas layer
* `findOppositeCorner(pointHit: paper.Point, rectToCheck: paper.Path.Rectangle)` - checks which corner was hit, then returns the name and point of the opposite corner

**How It Works (NOTE THAT IF STATEMENT IS USED AT TOP OF ALL MOUSE FUNCTIONS TO MAKE SURE NOTHING HAPPENS WHEN ACTIVE LAYER IS LOCKED):**
* onMouseDown (only runs if area has been selected, otherwise nothing happens)
  * Runs a hit test to check if point clicked is on the area selected
  * If the hit test returns a HitResult object (selected area was hit)
    * AND segment or bounds of selected area was hit
      * Sets transform action to resizing
      * Resets scale factors
      * Finds and sets opposite corner info (`prevOppCornerName` and `oppositeCorner`)
    * AND fill (inside) of the selected area was hit
      * Sets transform action to moving
  * ELSE (if the hit test returns null aka selected area was not hit)
    * Sets transform action to rotating
* onMouseDrag (only runs if area has been selected, otherwise nothing happens)
  * If user is moving (aka transformAction == “moving”)
    * Moves bounds and selected area position to where the user moves their mouse (with event.point)
  * If user is resizing (aka transformAction == "resizing")
    * Sets necessary booleans as true (`transformMouseDragged`)
    * Calculates and sets scale factors
    * Adjusts selection box and sets current opposite corner name
  * If user is rotating (aka transformAction == "rotating")
    * Sets necessary booleans as true (`transformMouseDragged`)
    * Calculates angle for rotating based on user mouse drag
    * Rotates selected area based on calculated angle
* onMouseUp
  * If previously resizing (aka transformAction == "resizing" && transformMouseDragged)
    * Scales selected area size
    * Handles flipping selection
      * Only changes bounds if the user has not flipped the selection (prevOppCornerName == oppCornerName)
      * Changes both raster and bounds if user has flipped the selection (does nothing if no corner was found aka rotated before scaling)
        * Compares the strings of the current and previous opposite corner and flips accordingly depending on what changed (top vs bottom, left vs right)
    * Resets states used when resizing
  * If previously rotating (aka transformAction == "rotating" && transformMouseDragged)
    * Resets `transformMouseDragged` to false
  * Resets transform action back to “none”

**Additional Notes:**
* Upon first activation of the transform tool (in transform else if of `findSelected()` function which can be found under the FUNCTIONS section)
   * Clears previous selection and sets selected property to false if user has selected new area
   * Resets any previous states (`transformInfo`
  * On first time transforming (`!isTransforming`)
    * Gets rid of shown selection bounds (dashed rect used for selecting an area)
    * Erases selected area from original rasterized canvas layer then readds selected area to active layer
    * Defines temp bounds and selected area variables based on selection info and then updates transform info and raster info with those variables (for future transforming)
    * Sets `isTransforming` to true 
* `clearSelection()` is called upon multiple times when changing tools and clearing layer
* `setIsTransforming(false)` is called upon clearing layer


</details>

## Layers
* Layers are implemented through paperJS in an array of Layer objects. In this project, we keep a named reference to each layer instead of iterating through the array for ease of use.
* Only one Layer can be active at a time. When a layer is active. any draw functions called will apply to that layer only. You can activate a layer by calling the activate() function on whichever layer you want to make active.

## Layer Masks
* Layer masks are a key piece of this project, as several of our tools require their use (I.e. Shader tool, Erase tool). Masks are created by instantiating a Group() object. The first child of that Group will be the object you want to use as a clip mask, and any object you want to be subject to the clip coming after. You then set the blendMode property to be 'source-over', and you're done!
* One of the major quirks about layer masks include that you can only use closed paths as masks, so if you draw a mask with an open path (i.e. drawing a path using a pen) PaperJS will automatically close it into a polygon for you. In order to maintain the desired shape of the pen mask, you need to create an actual path that traces along the edges of the pen tool. Some examples of this in the project are the Eraser tool and the Shader tool.