#view port.
=============
Due to the way some device operating systems treat the content width of their browsers, there is one very important step you must take before your media queries will work their magic. In this lesson, you will learn the importance of the meta viewport tag in HTML. 

```
<meta name="viewport" content="width=device-width, initial-scale=1">

```

#Simplifying Designs for Print
Have you ever tried to print out a web page, only to discover that the page is entirely too complex to be printed out effectively? In this lesson, you’ll learn how to use media queries to create a simpler version of your styles for print.

```
<link rel="stylesheet" href="css/print.css" media="print">


```

#HTML and CSS Media Queries
Media queries can be defined in your HTML or your CSS documents. In this lesson you'll learn the basic syntax for media queries in both formats.

```
@import url("resets.css");
@import url("print.css") print;
```

#Introduction to Media Types
As we discovered in the previous lesson, you can use media queries to specify what types of media you want to apply certain styles to. In this lesson you’ll learn about other media types as well as what happens when you don’t specify a media type.

```

```

#Max-Width Media Queries
One of the most common uses of media queries involves changing the layout and positioning of content based on browser width. In this lesson you’ll learn how to use media queries to achieve this.

```
.main-content {
    box-sizing: border-box; // will make the final box to 600px even there is a padding-right 20px.
    width: 600px;
    padding-right: 20px;
}
@media (max-width: 960px) {
    .container {
        width: auto;
        max-width: 800px;
    }
    .main-content {
        width: 67%;
    }
    .sidebar {
        width: 33%;
    }
    .advertisement img {
        width: 100%;
    }
}
```