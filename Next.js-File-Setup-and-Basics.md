## Next.js
Next.js is one of the most popular JavaScript frameworks for React for creating high-quality web applications. By default, Next.js is server-side. It supports server-side rendering (SSR), which is a technique that pre-renders the initial HTML on the server, resulting in faster page load times and improved search engine optimization (SEO). 

## React
React is a library for web and native user interfaces with reusable components made with JavaScript. It is especially useful for building user interfaces and single-page web applications.

## TypeScript
TypeScript is a superset of JavaScript. Designed for large-scale web application development, TypeScript introduces new object-oriented programming features such as static type and syntax, which enhance code quality and maintainability. Static type helps prevent errors by allowing TypeScript to check the types of variables and parameters at compile time. TypeScript also allows you to define types for your variables, function parameters, and return values, to catch type-related errors during development.

### TypeScript vs JavaScript 

As previously mentioned, TypeScript is a superset of JavaScript, which means that JavaScript code could be easily converted into TypeScript by changing the file extensions from .js to .ts. JavaScript libraries are also supported by TypeScript.

```html
Feature        | TypeScript                                      | JavaScript
Typing         | Provides static typing                          | Dynamically typed
Tooling        | Comes with IDEs and code editors                | Limited built-in tooling
Syntax         | Similar to JavaScript, with additional features | Standard JavaScript syntax
Compatibility  | Backward compatible with JavaScript             | Cannot run TypeScript in JavaScript files
Debugging      | Stronger typing can help identify errors        | May require more debugging and testing
Learning curve | Can take time to learn additional features      | Standard JavaScript syntax is familiar
```

## JSX/TSX 
JSX/TSX are the extensions of JavaScript/TypeScript used for React. .tsx files contain React components, which define the user interface and behavior of the web application.

## Components
Components are the building blocks of the user interface elements. They allow developers to create self-contained, reusable snippets of code and speed up development. All components should be organized into one folder for clear organization, maintainability, and scalability.

### Server Components
Server components are rendered on the server and sent to the client as a static HTML. All the work is done on the server, and the browser waits for a response. The site then loads instantly upon receiving the response.

### Client Components
Client components are rendered on the client side (on the browser), which means that the initial response is faster but the load time for the site takes longer on the browser. Interactivity such as React hooks (useState(), useEffect(), useContext()) and other browser-related things (onClick events, window, APIs) are only available on the client side. A client component is indicated with `'use client';` at the start of the file, above all code.

Using the server and client components for each use case can enhance load time and efficiency.

### Importing Files & Other Components

```tsx
/* Heading.tsx */
const Heading = () => {
   return(
      <h1>Sample Heading<h1>
   )
}

export default Heading
```

```tsx
/* Home.tsx */
import Heading from '../components/Heading'      // Variable should be named something similar to the imported file or component

export default function Home() {
  return (
    <main>
      <Heading />
    </main>
  );
}
```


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
React CSS modules have the benefit of component-specific ids and classes. This means that different components can reuse the same ids or class names without creating conflicts with each other. CSS modules MUST be named with the following pattern: `*.module.css`. Classes are used in React components by referencing the imported stylesheet module. If you want to chain several classes, you can do so using JS template strings.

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
`class` is a keyword reserved for JavaScript/TypeScript. To prevent conflicts with the language syntax, `className` is used instead for JSX/TSX.

### `<Link>` instead of `<a>`
`<Link>` is a React component used instead of `<a>` in HTML and is the primary way to navigate between routes in Nextjs. Since it is a component, it would need to be imported at the start of the file.
```tsx
import Link from "next/Link";
```

### `<Image>` instead of `<img>`
`<Image>` is also a React component that must have a default value for the width and height.

```tsx 
import Image from "next/image";
...
<Image src="../images/people/photos/Travis_Stodter" alt="Travis Stodter" width={300} height={300} /> 
```

`fill={true} // {true} | {false}` is a Boolean for the Image component that lets the image fill the entire parent element. This is especially helpful when the width and height are unknown. By default, the image would stretch if no styling was applied.

Alternatively, you may prefer to use `object-fit: "contain"` to fit the image in the container and preserve its aspect ratio or `object-fit: "cover"` to let the image fill the container while cropping the image to preserve its aspect ratio.

## Documentation
React: https://react.dev/reference/react

Next.js: https://nextjs.org/docs

TypeScript vs JavaScript: https://www.geeksforgeeks.org/difference-between-typescript-and-javascript/

Server & Client Components: https://nextjs.org/learn/react-foundations/server-and-client-components

CSS Modules: https://nextjs.org/docs/pages/building-your-application/styling/css-modules