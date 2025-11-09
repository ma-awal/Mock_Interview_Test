## CSS

##### 0.What is CSS?

CSS stands for Cascading Style Sheets. It is a style sheet language used to control the presentation of web pages.

##### 1.What are the different ways to include CSS in a web page?

we can include CSS in a web page using external stylesheets, internal styles within the < style > tag, or inline styles using the style attribute.

```cs
//internel
<style>
.custom-color{color:red}
</style>

//external
<link rel="stylesheet" href="styles.css">

// inline
 <h1 style="background-color:red"> hello </h1>

// import
 @import url("custom.css")
```

##### 2.Explain the difference between padding and margin.?

Padding is the space inside an element, between the content and the border. Margin is the space outside an element, between the border and adjacent elements.

##### 3.What is the box model in CSS?

The box model is the way in which elements on a web page are represented in terms of height, width, padding, border, and margin.

##### 4.Explain the difference between display: block, display: inline, and display: inline-block.?

- display: block makes an element a block-level element, taking up the full width available.
- display: inline makes an element an inline element, only taking up as much width as necessary.
- display: inline-block makes an element an inline-level block container, allowing other elements to sit beside it.

##### 5.What is the purpose of the z-index property?

The z-index property controls the stacking order of elements. Elements with a higher z-index value will appear on top of elements with a lower z-index value.

##### 6.Explain the difference between position: relative, position: absolute, and position: fixed.

- position: relative positions an element relative to its normal position.
- position: absolute positions an element relative to its nearest positioned ancestor.
- position: fixed positions an element relative to the viewport, so it stays in the same place even if the page is scrolled.

##### 7.What is a pseudo-class in CSS?

A pseudo-class is a keyword added to a selector that specifies a special state of the selected element(s).

```css
/* Styling links that haven't been visited */
a:link {
  color: blue;
}

/* Styling links that the user is currently hovering over */
a:hover {
  color: red;
}

/* Styling links that have been visited */
a:visited {
  color: purple;
}

/* Styling the first child of a <div> element */
div:first-child {
  font-weight: bold;
}
```

##### 8.Explain the difference between em and rem units in CSS.

em is a relative unit based on the font-size of its nearest parent or the element itself. rem is a relative unit based on the font-size of the root element (usually < html >).

##### 9.What is a media query in CSS?

A media query is a way to apply different styles based on the the device or viewport .

##### 10.What is the purpose of the flexbox layout in CSS?

Flexbox is a layout model that allows items within a container to be dynamically arranged based on available space.

##### 11.Explain the purpose of the grid layout in CSS

The grid layout is a two-dimensional layout system that allows you to create complex grid-based layouts.

##### 12.What is the difference between margin: auto and text-align: center for centering an element horizontally?

- margin: auto centers an element within its container by evenly distributing the available space on the left and right sides.
- text-align: center only centers the text content within an element.

##### 13.What is the pseudo-element and purpose of the ::before and ::after in CSS?

A pseudo-element in CSS is used to style specific parts of an element without adding extra HTML.

- ::before creates a pseudo-element that is the first child of the selected element
- ::after creates a pseudo-element that is the last child of the selected element.

##### 14.What is the purpose of the box-sizing property in CSS?

The box-sizing property controls how the total width and height of an element is calculated.

##### 15.What is the purpose of the object-fit property in CSS?

The object-fit property specifies how an element's content should be resized to fit within its container.

##### 16.Explain the purpose of the content property in CSS.

The content property is used with the ::before and ::after pseudo-elements to insert content before or after an element's content.

##### 17.Explain the purpose of the aspect-ratio property in CSS.

The aspect-ratio property sets the aspect ratio of an element, when its dimensions change.

#### 18. What is css specificity?

CSS specificity is a set of rules that determine which CSS styles are applied to an element when there are conflicting declarations.

```html
<h1 id="special-heading" class="special">Hello, world!</h1>
```

```css
h1 {
  color: blue;
}

#special-heading {
  color: red;
}

h1.special {
  color: green;
}
```

In this example:

- The h1 element has an ID (#special-heading) and a class (.special).
- There are three CSS rules targeting h1 elements.
- Each rule sets the color property to a different value.

Now, let's break down the specificity of each selector:

- h1: specificity is 0, 0, 1, 0 (one type selector).
- #special-heading: specificity is 1, 0, 0, 0 (one ID selector).
- h1.special: specificity is 0, 1, 1, 0 (one class selector and one type selector).

When the browser renders the page, it applies styles according to the specificity of the selectors. In this case:

- The color: green; rule from h1.special has the highest specificity, so it overrides the other rules.
- Thus, the text color of the < h1 > element will be green.

Understanding specificity helps you predict which styles will be applied when there are conflicting CSS rules targeting the same elements.

#### 20. What is clear-both in css?

In CSS, the clear: both property is used to clear floated elements.

```html
<div style="float: left; width: 100px; height: 100px; background: red;"></div>
<div style="float: right; width: 100px; height: 100px; background: blue;"></div>
<div style="clear: both; background: green;">
  This element is below the floated elements.
</div>
```
