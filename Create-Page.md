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
