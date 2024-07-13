Ideally, all Logic code should be contained within its respective React component (with the exception of utility functions in /src/utils.ts).

## File Structure
We are using the Next.js App router, which treats directories and subdirectories as router endpoints.

```jsx

public/                                  // Contains all the static assets accessible with a base URL 
                                         // (ex: ../images/logo.png)
  images/
    logo.png
    _people/                             // Files with an underscore prefix indicates a private 
                                         // file/folder that cannot be routed or publicly accessed 


src/
  app/                                   // Contains all server-side rendered components.
                                         // SSR cannot have events/interactions (i.e. buttons)

    layout.tsx                           // Exports a react component containing a typical page layout
    page.tsx                             // all endpoints have a lowercase 'page.tsx'

    example/
      page.tsx

  components/                            // Contains all client-side rendered components
                                         // CSR allows for events/interactions

      ExampleButton.tsx                  // All components must be upper camel case
```

## CSS Modules
React CSS modules have the benefit of component-specific ids and classes. This means that different componets can re-use the same ids or class names without creating conflicts with each other. CSS modules MUST be named with the following pattern: `*.module.css`. Classes are used in React components by referencing the imported styleheet module. If you want to chain several classes, you can do so using JS template strings.

### Example
```css
/* Panel.module.css */
.style1 { /* ... */ }
.style2 { /* ... */ }
.hidden { /* ... */ }
```
```tsx
import styles from './Panel.module.css';

const hidden = isItemHidden ? styles.hidden : ''; // assume isItemHidden is an existing boolean
const Panel = (props) => {
    return (
        <div>
            <div src="/path/to/image" className={styles.style1}></div>

            { /* Multiple classes can be specified using templated strings */ }
            <svg className={`${styles.style2} ${hidden}`}>...</svg>
        </div>
    );
}

```
## Naming Conventions
### `className` instead of `class`
`class` is a keyword reserved for JavaScript/TypeScript and JSX/TSX is its extension used for React. To prevent conflicts with the language syntax, `className` is used instead.

### `<Link>` instead of `<a>`
`<Link>` is a React component used instead of `<a>` in HTML and is the primary way to navigate between routes in Nextjs. Since it is a component, it would need to be imported at the start of the file.

### `<Image>` instead of `<img>`
`<Image>` is also a React component that must have a default value for the width and height.

```tsx 
// Example
<Image src="../images/people/photos/Travis_Stodter" alt="Travis Stodter" width={300} height={300} /> 
```

`fill={true} // {true} | {false}` is a Boolean for the Image component that lets the image fill the entire parent element. This is especially helpful when the width and height are unknown. By default, the image would stretch if no styling was applied.

Alternatively, you may prefer to use `object-fit: "contain"` to fit the image in the container and preserve its aspect ratio or `object-fit: "cover"` to let the image fill the container while cropping the image to preserve its aspect ratio.




