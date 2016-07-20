# Getting Started
## Contents
 - [Creating a Project](#creating-a-project)
 - [The Stage](#the-stage)
 - [Drawing](#drawing)
 - [Ticking](#ticking)
 - [Images](#images)
 - [Shadows](#shadows)

## <a name="creating-a-project"></a>Creating a project
To create a project, you should first download the canvaslib source from it's GitHub repository. [Click here to download it](https://raw.githubusercontent.com/Zac-Garby/canvaslib/master/engine/dist/canvaslib.js). Then, make a new folder and put that file into it. Add the files below so your folder looks like this:

```
.
├── canvaslib.js
├── index.html
├── js
|   └── main.js
└── assets
```

You could of course also include a stylesheet but that's not mandatory so I'm not going to put that in this one. In `index.html`, you only really need a canvas. Here's the simplest example possible:
```html
<!DOCTYPE html>
<html>
  <head>
    <script src="canvaslib.js"></script> <!-- Load canvaslib before any code -->
    <script src="js/main.js"></script>
  </head>
  <body onload="init();"> <!-- Call init() when the body is loaded -->
    <canvas id="canvas" width="600" height="400"></canvas>
  </body>
</html>
```
The ID on the canvas is necessary to reference it from the JavaScript.
For now, `main.js` will just be a very basic _outline_ of what it will be eventually. It should look something like this:

```javascript
var stage // Define stage globally

function init() { // Called when the body is loaded
  
}

function tick() {
  render();
}

function render() {
  
}
```

## <a name="the-stage"></a>The stage
The stage is a wrapper around a canvas, and allows for easy manipulation of one. It includes many methods for drawing onto the canvas's context and for receiving input events, as well as polling input.

It's very simple to create stage - you instantiate the `clib.Stage` class, passing the ID of the canvas you want to use and hash of options such as the background colour or whether coordinates should be automatically rounded.

```javascript
// In init()
stage = new clib.Stage('canvas', {
  // Options
  background: 'black'
});
```
The first argument is the ID of the canvas we created in the HTML document earlier. The `background` property of the second argument literally sets the `background-color` of the canvas's style to `'black'`.

## <a name="ticking"></a>Ticking
To update the stage every frame, there are a few ways of doing it. By far the worst and least accurate is using `window.setInterval`. The best way is to use `requestAnimationFrame`, which is what the stage does. You can listen for an event fired every frame using the `.addEventListener` or `.on` methods of the stage. I'm going to use the latter as it's shorter to type, however all it does is call the other one.
```javascript
// In init()
stage.on('tick', function() {
  tick();
});
```
This simply listens for the event and calls `tick()` when it needs to.

## <a name="drawing"></a>Drawing
Generally, you should do the drawing in `render()` and the updating of things in `tick()`. Drawing is an easier version of the normal canvas context path rendering. It supports a few useful features such as:

 - Automatic drawing-path opening
 - Method chaining (eg. `stage.circle(...).fill().closePath()`)
 - Methods for certain shapes (eg. Rectangle, Circle and Polygons/polylines)

One example would be drawing a red circle with a black 5-pixel-wide outline. This code would go in the render function.

```javascript
stage.clear() // Clears the canvas for redrawing
  .circle(300, 200, 50) // Adds a circle to the path at (300, 200) with radius 50px
  .fill({style: 'red'}) // Fills the current path red
  .stroke({style: 'black', width: 5}) // Draws a 5px wide black line around the path
  .closePath() // Closes the path
```
When the circle is added to the path, there is currently no path. You can begin a path using `stage.beginPath()`, but there's generally no point. With the circle, the path is begun and `stage.moveTo` is used to start the path at the center of the circle.

For a lot of the methods on a normal canvas context, there are bindings in canvaslib. Here are some of the most useful ones, as well as some only in canvaslib:
 - `beginPath()` - Begins a path
 - `closePath()` - Closes the path
 - `moveTo(x, y)` - Moves to (x, y) without adding a line to the path
 - `lineTo(x, y)` - Same as moveTo, but also draws a line between the current position and (x, y)
 - `circle(x, y, radius)` - Draws a circle at (x, y) with the given radius
 - `rect(x, y, width, height)` - Draws a _width_ wide and _height_ high rectangle at (x, y)
 - `polyline(verts)` - Takes an array of points (each is an object with an x and y property) and draws a poly line thorough them
 - `poly(verts)` - Does the same as polyline but joins the first and last point together, creating a solid shape

## <a name="images"></a>Images
To draw an image, you first have to load it. To do this, there's a function in canvaslib called `clib.loadImages(sources, finishedCallback, singleCallback = (img) = undefined)`. It takes an object containing some sources, like the following:

```javascript
{
  image1: 'assets/img1.png',
  thing: 'assets/coolpic.jpg'
}
```

It also takes two more arguments - finished callback, and single callback. The finished callback is mandatory and is fired when all the images are loaded. It can take one argument - an object containing the names of each image and the image it loaded. The single callback is fired for each image loaded, and takes one argument too, but this time only the image which was loaded that time is passed to it.

This function is best used by changing the entry point of the application from the init function to a new function called load. The load function will load the images and any other data you need, and once this is done it will call init and the program will continue as normal. Here's an example:

```javascript
var stage, images;
var imageSources = { // The sources to load
  player: 'assets/char/player.png',
  sword: 'assets/weapons/sword.png',
  gun: 'assets/weapons/gun.png'
};

function load() {
  clib.loadImages(imageSources, function(imgs) {
    images = imgs; // Save the newly loaded images into the global images variable
    init();
  });
}

function init() {
  . . .
}

function tick() {
  . . .
}

function render() {
  stage.clear()
    .drawImage(images.player, 50, 400) // Draw the player at (50, 400)
    .drawImage(images.sword, 70, 400) // Draw the sword next to the player
    .drawImage(images.gun, 500, 400, 100, 100); // Draw the gun at 100x100px
}
```

You'll also need to change the `onload` attribute of the body in your HTML document :-
```html
<body onload="load();">
.
.
.
</body>
```

## <a name="shadows"></a> Shadows
You can easily add shadows to shapes drawn with the fill or stroke method by adding a second argument - a hash containing the properties of the shadow, namely the colour, blur, and offset. Here's an example:

```javascript
stage.circle(300, 200, 100).fill(
  {
    style: 'red'
  }, {
    colour: 'black', // Black shadow
    blur: 3, // 3px blur
    offsetX: 5, // Offset of 5px on each axis
    offsetY: 5
  }).closePath();
```
This will draw a red circle at (300, 200) with a radius of 100px. It will have a black shadow with 3px blur and an offset of 5px on each axis.
