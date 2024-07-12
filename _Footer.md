## Naming Conventions
### `className` instead of `class`
`class` is a keyword reserved for JavaScript/TypeScript and JSX/TSX is its extension used for React. To prevent conflicts with the language syntax, `className` is used instead.

### `<Link>` instead of `<a>`
`<Link>` is a React component used instead of `<a>` in HTML and is the primary way to navigate between routes in Nextjs. Since it is a component, it would need to be imported at the start of the file.

### `<Image>` instead of `<img>`
`<Image>` is also a React component that must have a default value for the width and height.
> Ex. `<Image src="../images/people/photos/Travis_Stodter" /> `

`fill={true} // {true} | {false}` is a Boolean for the Image component that lets the image fill the entire parent element. This is especially helpful when the width and height are unknown. By default, the image would stretch if no styling was applied.

Alternatively, you may prefer to use `object-fit: "contain"` to fit the image in the container and preserve its aspect ratio or `object-fit: "cover"` to let the image fill the container while cropping the image to preserve its aspect ratio.




