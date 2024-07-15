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

## Layers
* Layers are implemented through paperJS in an array of Layer objects. In this project, we keep a named reference to each layer instead of iterating through the array for ease of use.
* Only one Layer can be active at a time. When a layer is active. any draw functions called will apply to that layer only. You can activate a layer by calling the activate() function on whichever layer you want to make active.

## Layer Masks
* Layer masks are a key piece of this project, as several of our tools require their use (I.e. Shader tool, Erase tool). Masks are created by instantiating a Group() object. The first child of that Group will be the object you want to use as a clip mask, and any object you want to be subject to the clip coming after. You then set the blendMode property to be 'source-over', and you're done!
* One of the major quirks about layer masks include that you can only use closed paths as masks, so if you draw a mask with an open path (i.e. drawing a path using a pen) PaperJS will automatically close it into a polygon for you. In order to maintain the desired shape of the pen mask, you need to create an actual path that traces along the edges of the pen tool. Some examples of this in the project are the Eraser tool and the Shader tool.