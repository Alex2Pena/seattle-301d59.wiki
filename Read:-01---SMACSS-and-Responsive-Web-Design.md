Responsive Web Design
Term was coined by Ethan Marcotte

Responsive vs Adaptive vs Mobile
Responsive generally means "react quickly & positively to change"
Adaptive is built to a group of preset factors
Mobile is normally built on its own domain specifically for mobile use
Flexible Layouts
broken down into 3 components: Flexible Layouts, Media Queries, & Flexible Media

Flexible Layouts - Practice of building layout with a flex grid
Flex grids are usually built with relative units (% or em)
Used to declare common grid properties (width, margin, padding)
Relative length units:
vw - Viewport width
vh - Viewport height
vmin - Minimum height & width
vmax - Maximum height & width
Flexible layouts do not use fixed measurements such as (px or in)
Use this formula to find proportions of layout: target ÷ context = result
Media Queries
Used to specify different styles for individual browsers and devices

Initializing

using the @media rule inside of an existing style sheet, importing a new style sheet using the @import rule, or by linking to a separate style sheet from within the HTML document. Generally speaking it is recommend to use the @media rule inside of an existing style sheet to avoid any additional HTTP requests.
Logical Operators and, not, & only

AND - allows an extra condition to be added, making sure that a browser or devices does both a, b, c, and so forth. Multiple individual media queries can be comma separated, acting as an unspoken or operator.
NOT - negates the query, specifying any query but the one identified.
ONLY - is a new operator and is not recognized by user agents using the HTML4 algorithm, thus hiding the styles from devices or browsers that don’t support media queries.
You have min & max for height and width prefixes that can be set for the viewport
The orientation feature can determine portrait or landscape view.
The aspect-ratio and device-aspect-ratio features specifies the width/height pixel ratio of the targeted rendering area or output device.
The pixel ratio feature is great for identifying high definition devices
The resolution media feature specifies the resolution of the output device in pixel density, also known as dots per inch or DPI.
Mobile First

One popular technique with using media queries is called mobile first. The mobile first approach includes using styles targeted at smaller viewports as the default styles for a website, then use media queries to add styles as the viewport grows.
Viewport

Using the viewport meta tag with either the height or width values will define the height or width of the viewport respectively.
The initial-scale of a website should be set to 1 as this defines the ratio between the device height, while in a portrait orientation, and the viewport size. Should a device be in landscape mode this would be the ratio between the device width and the viewport size.
The target-densitydpi viewport accepts a handful of values including device-dpi, high-dpi, medium-dpi, low-dpi, or an actual DPI number. Using the target-densitydpi viewport value is rare, but extremely helpful when pixel by pixel control is needed.
The viewport meta tag will accept individual values as well as multiple values, allowing multiple viewport properties to be set at once. Setting multiple values requires comma separating them within the content attribute value.
Flexible Media
To get embedded media to be fully responsive, the embedded element needs to be absolutely positioned within a parent element. The parent element needs to have a width of 100% so that it may scale based on the width of the viewport. The parent element also needs to have a height of 0 to trigger the hasLayout mechanism within Internet Explorer.