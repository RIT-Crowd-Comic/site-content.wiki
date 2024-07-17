# Common Classes
## Navbar 

Navbar is Bootstrap's responsive navigation header and includes support for branding, navigation, dropdown, support for the collapse plugin, and more. Navbar also has a width the same size as the screen size by default.

`.navbar` 
> Creates the base for the navigation bar. 

### Supported Content
`.navbar-brand` for your company, product, or project name.

`.navbar-nav` for a full-height and lightweight navigation (including support for dropdowns). Used on a `<ul>` container that contains the list items(pages) with links inside a navigation bar.

`.navbar-toggler` for use with our collapse plugin and other navigation toggling behavior. Styles the button that should open the navbar menu on small screens. Often indicated as a toggle-able hamburger menu icon.

`.form-inline` for any form controls and actions.

`.navbar-text` for adding vertically centered strings of text.

`.collapse.navbar-collapse` for grouping and hiding navbar contents by a parent breakpoint

## Footer
Footer is another navigation component in Bootstrap that often holds links, buttons, forms, company info, copyright, social media icons, and more elements.

## Buttons
You can put the `.btn` button on either a `<button>` element, `<a>` or `<input>` element.

## Flexbox

Flexbox is a one-dimensional layout model that allows for flexible and responsive layouts and you can place the components along the x-axis.
Focuses on the content-first
For multiline flexboxes, you would need to apply the `flex-wrap` property to the container to 'wrap' the content onto a second line when the screen becomes too small to hold all the items. The item's placement in the second row is independent of its position when it is on the first role.

## Grid  

Grid is a two-dimensional layout model system that places components into rows and columns (or along the x- and y-axis). This is ideal for larger layouts that contain several sections and dividers. Grid system gives developers more control over the exact position of the items in each row and column. Compared to Flexbox, grids focus on the layout-first.

Use sm, md, lg, etc. for default breakpoints, which tell you at what size the screen will change responsively. 


## Bootstrap Grid
It's important to note that Bootstrap's Grid system is made with Flexbox. The difference between Bootstrap and Flexbox/CSS Grid is that you can create a grid using only HTML, while you need both HTML and CSS for Flexbox and CSS Grid. Bootstrap spans 1-12 columns width-wise, which means there can be up to twelve grid columns on a single horizontal block. Bootstrap also has six default responsive breakpoints(sm, md, lg, etc.), Sass variables and mixins, and many more predefined classes.

### container vs container-fluid

The container class creates fixed-width containers whose width is dependent on the screen size with default margins.

*-fluid means that the container (or any element) spans the entire width of the screen.

### row

Container for responsive columns

### col

In grids, all content goes to columns. 


Example.
```html
 <div className="container"> 
  <div className="row"> 
    <div className="col-4 col-sm-2">Column 1</div>       // column spans 4 of the 12 columns or a third of the screen size
                                                         // when the viewport becomes greater than 576px, the column spans 2 out of 12 columns
    <div className="col-8">Column 2</div>                // column spans 8 of the 12 columns or two-thirds of the screen size
  </div>

  <div className="row"> 
    <div className="col">Column 3</div>                  // column automatically adjusts width for the center column
    <div className="col-6">Column 4</div>                // column spans 6 of the 12 columns or half of the screen size
    <div className="col">Column 5</div>                  // column automatically adjusts width for the center column
                                                         // Column 3 & 5 should have equal width
  </div>
</div>
```

##  Media Queries/Breakpoints 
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

https://bootstrapshuffle.com/classes
