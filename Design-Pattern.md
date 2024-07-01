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