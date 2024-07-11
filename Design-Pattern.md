Ideally, all Logic code should be contained within its respective React component (with the exception of utility functions in /src/utils.ts).

## File Structure
We are using the Next.js App router, which treats directories and subdirectories as router endpoints.

```jsx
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