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

https://github.com/teleject/hisrc
A simple jQuery plugin for adaptive images in responsive web design

A twist on the old school LOWSRC IMG attribute, which would render a lower file size image first while a larger file size image would appears in its place later.

Back to the future, we set in the markup and leave the lower file size image.

However, if the HiSRC plugin detects fast network or high resolution, then a high resolution image takes the image's place.

https://www.resrc.it/
The Responsive Image Service that delivers brilliantly optimized, pixel perfect images to any device.

https://responsive.io/
responsive.io is a service that optimizes and delivers perfect images for every screen.


http://adaptive-images.com/
Adaptive Images detects your visitor's screen size and automatically creates, caches, and delivers device appropriate re-scaled versions of your web page's embeded HTML images. No mark-up changes needed. It is intended for use with Responsive Designs and to be combined with Fluid Image techniques.
Why? Because your site is being increasingly viewed on smaller, slower, low bandwidth devices. On those devices your desktop-centric images load slowly, cause UI lag, and cost you and your visitors un-necessary bandwidth and money. Adaptive Images fixes that.

#compressing images
https://tinypng.com/

https://www.filamentgroup.com/lab/compressive-images.html

http://afarkas.github.io/lazysizes/

