Custom properties (sometimes referred to as CSS variables or cascading variables) are entities defined by CSS authors that contain specific values to be reused throughout a document.The same color might be used in hundreds of different places, requiring global search and replace if that color needs to change. Custom properties allow a value to be stored in one place, then referenced in multiple other places. These are the Custom properties I used for this project.

## Code

``` scss

$colors: (
     primary: #1e1e1e,
     secondary: black,
     tertiary: #08fdd8,
     quaternary: #FFFFFF,
     button: #2E9BD8,
     focus: #1B649C,
     hover: #0dd8e6,
     active: #0d35e6,
     indicator: red,
     highlight: #ccc,
);

```