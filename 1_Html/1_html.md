# Html

##### 1. What is HTML?

HTML stands for HyperText Markup Language. It is the standard language for creating web pages.

##### 2. What is the basic structure of an HTML document?

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Title of the Document</title>
  </head>
  <body>
    <h1>This is a Heading</h1>
    <p>This is a paragraph.</p>
  </body>
</html>
```

##### 3. What is an HTML tag?

An HTML tag is a special element that you use to mark up or define the structure of a web page.

##### 4.What is an HTML element?

An HTML element is a fundamental building block of a web page and consists of a start tag, content, and an end tag (if applicable).

```html
<p>This is a paragraph</p>
```

##### 5.What are HTML Attributes?

An HTML attribute provides additional information about an element within an HTML document.

```html
<a href="www.facebook.com" target="_blank"></a>
```

##### 6.What is the purpose of the < !DOCTYPE html > declaration?

It defines the document type and version of HTML being used.

##### 7.What is the alt attribute in an img tag used for?

It provides alternative text for an image, which is displayed if the image cannot be loaded.

##### 8.How do you create a hyperlink in HTML?

Using the < a > tag. For example

```html
<a href="https//smart.com">Visite site</a>
```

##### 9.What is the purpose of the < head > section in an HTML document??

It contains meta-information about the document such as its title, character set, and links to external resources.

##### 10.Explain the purpose of the < meta charset='UTF-8' > tag

It specifies the character encoding for the HTML document. UTF-8 is a widely used character encoding that supports a wide range of characters.

##### 11.What is the difference between < div > and < span >

< div > is a block-level element used for grouping and applying styles, while < span > is an inline element used for applying styles to a portion of text.

##### 12.What are semantic HTML elements?

Semantic HTML elements are tags that convey meaning to both the browser and the developer.

- < header > is used to define introductory content, often containing navigation links or headings.
- < main > defines the main content of the document.
- < article > defines a self-contained piece of content that could be distributed and reused independently.
- < nav > represents a section of navigation links.
- < footer > defines the footer of a page, often containing copyright information or contact details.
- < time > is used to represent dates and times in a machine-readable format.

##### 13.What is the purpose of the id and class attributes in HTML?

`id` is used to uniquely identify an element, while `class` is used to apply styles or group multiple elements together.

##### 14 .What is the purpose of the < iframe > tag?

It is used to embed another document or webpage within the current document.

##### 15.What is a self-closing tag?

A self-closing tag is a tag that doesn't require an end tag. For example, < img >.

##### 16.What < ol > and < ul > in HTML?

< ol > is for ordered lists (with numbers), while < ul > is for unordered lists (with bullets).

##### 17.What is the purpose of the < meta name='viewport'> tag?

It sets the initial width and scale of the viewport, which is essential for responsive web design.

##### 18.What is the significance of the rel attribute in the < link > tag?

It defines the relationship between the current document and the linked document

##### 19.Explain the purpose of the < canvas > element in HTML5?

It provides a space to draw graphics using JavaScript.

##### 20.What are data attributes in HTML5?

They are custom attributes that can be used to store extra information about an element, which can be accessed through JavaScript.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Data Attributes Example</title>
    <style>
      /* CSS for highlighting on hover */
      [data-info]:hover {
        background-color: lightblue;
        cursor: pointer;
      }
    </style>
  </head>
  <body>
    <!-- Example usage of data attributes -->
    <p data-info="important" data-id="123">
      This is a paragraph with custom data.
    </p>
    <script>
      // JavaScript to access data attributes
      const paragraph = document.querySelector('p');
      const info = paragraph.dataset.info; // accessing data-info attribute
      const id = paragraph.dataset.id; // accessing data-id attribute
      console.log(`Info: ${info}, ID: ${id}`);
    </script>
  </body>
</html>
```

##### 21.What is the purpose of the < abbr > element?

It is used to define an abbreviation

##### 22.How do you create a link that opens in a new tab or window?

By adding target='\_blank' to the < a > tag.

##### 23.What is the purpose of the < audio > and < video > elements in HTML5?

They are used for embedding audio and video content on web pages.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Audio and Video Example</title>
  </head>
  <body>
    <!-- Audio Example -->
    <audio controls>
      <source src="example.mp3" type="audio/mpeg" />
      Your browser does not support the audio element.
    </audio>
    <!-- Video Example -->
    <video controls width="400" height="300">
      <source src="example.mp4" type="video/mp4" />
      Your browser does not support the video element.
    </video>
  </body>
</html>
```
