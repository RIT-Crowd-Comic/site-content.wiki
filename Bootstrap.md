# Common Classes

Component Classes
## Navbar 

`.navbar` 
Creates the base for the navigation bar. 

`.nav .navbar-nav`
Used on a <ul> container that contains the list items(pages) with links inside a navigation bar.

`.navbar-toggle` 
Styles the button that should open the navbar menu on small screens. Often indicated as a toggle-able hamburger menu icon.


## Footer


## Buttons
You can put the `.btn` button on either a `<button>` element, `<a>` or `<input>` element.

## Utility Classes


## Flex boxes 

## Grid Classes 
Layout multiple columns that will scale smoothly and responsively
The grid system spans from 1-12 columns.

Use sm, md, lg , etc. for breakpoints according to screen size. It tells you at what size the screen will change responsively. 

### container vs container-fluid

Fixed width container whose width is dependent on the screen size with default margins.

Container-fluid means that the container spans the entire width of the screen.

### row

Container for responsive columns

### .col-*-*	

Responsive grid (span 1-12 column)


##  Breakpoints 
Bootstrap has 6 default breakpoints that help build website responsiveness. Each breakpoint represents a subset of commonly used dimensions for electronic devices and viewport sizes.
```html
Breakpoint        | Class infix  | Dimensions       // No media query for `xs` since this is the default

X-Small           | None         | <576px>          // Smartphone devices

Small             | sm           | ≥576px           // Landscape Smartphone devices

Medium            | md           | ≥768px           // Tablets

Large             | lg           | ≥992px           // Laptops or Desktop

Extra large       | xl           | ≥1200px          // Large Desktop

Extra extra large | xxl          | ≥1400px          // Larger Desktop
```

## Documentation
https://getbootstrap.com/docs/5.0/getting-started/introduction/
