The project will be split into two main parts, the first one is based on **raytracing**, while the last and second part is based on **rasterization**. The book is written using psuedocode and intuitive explanations, so the code is original. 

Most of the math in this book is based on linear algebra, which i am currently not formally trained in (funnily next semester, but can't be bothered to wait), so i will try to learn as much as possible along the way. The book features a basic appendix of linear algebra, so i will mainly be using that as my source of knowlegde. 

# Framework
*Canvas_old.py, Canvas.py* 

The book focuses on simplicity, so the everything we do will be based on simply updating pixels at an idividual level. 
```psuedocode
canvas.PutPixel(x, y, color)
```

I will therefore start with creating a framework for plotting based on matplotlib.imshow as i am most familiar with it. I know it might not be a very elegant solution, but we can always come back to this later. 

After a good while of figuring things out i have now got a working (although probably grosly inefficient) implementation of the canvas class with the most important methods as described in the book. We can initialize a canvas instance, update individual pixels, and most importanly draw and update it easily. 

Turns out i had my cordinate system the wrong way around the first time, meaning i had switched around the x and y axes. Both Numpy and Imshow interprets rows as vertical and colums as horisontal, which i had to learn the hard way. 
```python
#Example of use
from Canvas_old import Canvas #notice this will be outdated in the next segment 
canvas = Canvas(2, 2)
canvas.PutPixel(0, 0, ('red')) #or (1, 0, 0)
canvas.PutPixel(1, 0, ('green'))
canvas.PutPixel(0, 1, ('yellow'))
canvas.PutPixel(1, 1, ('blue'))

while canvas: #or canvas.plot()
    canvas.update() 
```
<p align="center">
  <img src="images/image1.png", width="300" height="320" />
</p>
Currently the coordinate system is left to right, top to bottom, but as the book explains the concepts in the book will *intuitively* be much simpler if we use a centered cordinate system like the one we commonly use to plot graphs. Our PlotPoint method therefore needs to be modified to convert the canvas cordinates back into our screen cordinates used for plotting.
$$S_x=\frac{C_w}{2}+C_x$$
$$S_y=\frac{C_h}{2}-C_x$$
The formulas are simple, but for some reason it was a pain in the ass to implement... For my small 2x2 test nothing made sense, and i couldnt reproduce the same image with good logic...

This is was my first intuitive/intelectual "surrender", and after scratching my head for a while i consulted with Claude. It turns out a small flaw the book dosent mention is that our center actually gets sqewed a bit, so the new center (0,0) is actually the blue square from the example above, but for bigger frames it is almost unnoticable. This was a rather annoying discovery, but Claude adviced me to simply ignore it, and as the book says we assume that PutPixel-calls outside of the range should simply be ignored. I implemented this by wrapping the contents of the put pixel method inside a try: except: that just prints when it ignores a pixel. If this becomes a common occurrence we will proboably have to remove the print statement. The asymmetry is unpleasant, but i will trust the author and continue like this. 

Plotting our cute little 2x2 from earlier now looks like this
```python
#Example of use
from Canvas import Canvas

canvas = Canvas(2, 2)
canvas.PutPixel(-1, 1, ('red'))
canvas.PutPixel( 0, 1, ('green'))
canvas.PutPixel(-1, 0, ('yellow'))
canvas.PutPixel( 0, 0, ('blue'))
while canvas:
    canvas.update()
```
Phew... our framework is done. Time for some actual raytracing.

# Part One: Raytracing
*Raytracing_1.py*

For this first part i will not be generalizing a whole lot, as i am quite keen to get my first raytraced image going. I will probably create a class based scene or something later.

The basic algorithm looks like this
``` psuedocode
Place camera and viewport
For every pixel in canvas
	Determine its corresponding viewport coordinate
	Draw a line from camera to viewport and advance through scene
	Draw pixel to canvas
```

### Placing camera and viewport
We will simply place the camera at cordinate (0, 0, 0) and the viewport will be centered along the $Z_+$ axis.
