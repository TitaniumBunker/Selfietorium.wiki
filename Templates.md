A template for the Selfietorium project is simply a inkscape SVG file. This SVG will contain links images, which will be loaded by the python based SVG library http://cairographics.org/pyrsvg/.

Here is some sample code for SVG / PNG production.





```python
import cairo
import rsvg

img = cairo.ImageSurface(cairo.FORMAT_ARGB32, 640,480)

ctx = cairo.Context(img)

## handle = rsvg.Handle(<svg filename>)
# or, for in memory SVG data:
handle= rsvg.Handle(None, str(<svg data>))

handle.render_cairo(ctx)

img.write_to_png("svg.png")
```

In addition the SVG XML format also contains Descriptions for each photo, meaning that the prompt to the user can be stored within the template....  A Halloween template could ask the subject to pull their scariest face - whereas a party template may ask he subject to smile.