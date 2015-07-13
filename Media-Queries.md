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

@media (max-width: 500px) {
    body {
        padding: 0 5px;
    }
    dt {
        width: 30px;
        height: 30px;
        font-size: 26px;
        line-height: 30px;
    }
    dd {
        margin-left: 45px;
    }
    .main-menu {
        position: fixed;
        top: 0;
        left: 0;
        background-color: #999;
        width: 200px;
        border: none;
        margin: 0;
        margin-bottom: 0;
        padding: 10px;
        height: 100%;
        margin-left: -100%;
        transition: .5s margin-left ease;
    }
    body.active .main-menu {
        margin-left: 0;
    }
    .main-menu ul {
        margin: 0;
        margin-top: 20px;
    }
    .main-menu ul li {
        float: none;
        margin-right: 0;
        margin-bottom: 20px;
    }
    .main-menu ul li a {
        color: #fff;
    }
    .main-menu ul li a.active {
        color: #000;
    }
    nav.small-menu {
        display: block;
        background-color: #777;
        color: white;
        width: 100%;
        box-sizing: content-box;
        padding: 10px 5px;
        position: relative;
        left: -5px;
        text-align: right;
    }
    .nav-activate {
        cursor: pointer;
    }
}
```

#Resolution Features
With the proliferation of high-resolution devices, web designers are faced with a new challenge in trying to get their content to look good across all devices. In this lesson you'll learn how to use resolution-based media features to approach this challenge.

```
 .display {
    background-color: green;
    color: #fff;
    font-family: Helvetica, Arial, sans-serif;
    font-size: 30px;
    text-align: center;
    width: 400px;
    height: 200px;
    margin: 40px auto;
    padding: 20px;
}
.portrait,
.landscape {
    line-height: 200px;
}
.portrait {
    display: none;
}
/*@media (orientation: portrait) {
    .landscape {
        display: none;
    }
    .portrait {
        display: block;
    }
    .display {
        background-color: blue;
    }
}*/

@media (max-aspect-ratio: 1/1) {
    .landscape {
        display: none;
    }
    .portrait {
        display: block;
    }
    .display {
        background-color: blue;
    }
}
```
#future of media queries.

```
@media (light-level: dim | normal | washed) {}

@media (update-frequency: none | slow | normal) { }

@media (overflow-block: none | scroll | optional-paged | paged) { }

@media (overflow-inline: none | scroll) { }

@media (pointer: none | coarse | fine) { }

@media (hover: none | on-demand | hover) { }

@media (scripting: none | initial-only | enabled) { }
```