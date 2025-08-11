# CSS Units of Measurement
CSS units of measurement are divided into two main categories: absolute units (fixed) and relative units (dynamic).

## Absolute Units
These units have a fixed size that doesn't change, regardless of the screen size or other elements.

- **px (Pixels)**. The most commonly used unit. One pixel represents one dot on the screen.

- **pt (Points)**. One point is equal to 1/72 of an inch. It's typically used in typography for print media.

- **in, cm, mm (Inches, Centimeters, Millimeters)**. Refer to real-world physical measurements. Rarely used for screens, but useful for print stylesheets.

## Relative Units
These units have a dynamic size that changes based on other factors, such as the size of a parent element or the viewport (the browser's visible area).

### Relative to Font Size
- **em**. Relative to the font size of its parent element. The size of em can vary throughout a page, depending on element nesting.

- **rem (Root em)**. Relative to the font size of the root element (<html>). This makes sizing more consistent and easier to manage.

### Relative to Viewport Size
- **vw (Viewport Width)**. One vw is equal to 1% of the viewport's width.

- **vh (Viewport Height)**. One vh is equal to 1% of the viewport's height.

- **vmin (Viewport Minimum)**. One vmin is equal to 1% of the viewport's smaller dimension (width or height).

- **vmax (Viewport Maximum)**. One vmax is equal to 1% of the viewport's larger dimension (width or height).

### Relative to a Parent Element
- **% (Percentage)**. Relative to the size of its parent element. For example, width: 50% will take up half of the parent's width.