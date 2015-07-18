#important to know
to read.
https://webdesign.tutsplus.com/tutorials/quick-tip-how-to-use-html5-picture-for-responsive-images--cms-21015

code to be use:
```
<picture>
    <source srcset="smaller.jpg" media="(max-width: 768px)">
    <source srcset="default.jpg">
    <img srcset="default.jpg" alt="My default image">
</picture>


```

A polyfill, or polyfiller, is a piece of code (or plugin) that provides the technology that you, the developer, expect the browser to provide natively. Flattening the API landscape if you will.

https://remysharp.com/2010/10/08/what-is-a-polyfill

http://scottjehl.github.io/picturefill/

picturefill is a polyfill for no supported browser of picture element.