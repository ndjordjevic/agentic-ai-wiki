# schemdraw.readthedocs.io

## Fetch log
- Inbox URL: https://schemdraw.readthedocs.io/
- Final URL: https://schemdraw.readthedocs.io/en/stable/ (redirected from https://schemdraw.readthedocs.io/ to the `/en/stable/` Read the Docs version path)
- Fetched: 2026-12-02
- Pages: 10
- Mode: standard

(No `/llms.txt` — Read the Docs returned a 404 "Page not found" page, so llms.txt is absent. No GitHub repo link appears on the landing page; the repo URL `github.com/cdelker/schemdraw` appears only on the Development page below, so no companion repo was fetched.)

## Landing page — https://schemdraw.readthedocs.io/en/stable/
Schemdraw is a Python package for producing high-quality electrical circuit schematic diagrams. Circuit elements are added, one at a time, similar to how you might draw them by hand, using Python methods.

For example,

with schemdraw.Drawing():
    elm.Resistor().right().label('1Ω')

creates a new schemdraw drawing with a resistor going to the right with a label of “1Ω”. The next element added to the drawing will start at the endpoint of the resistor.

with schemdraw.Drawing():
    elm.Resistor().right().label('1Ω')
    elm.Capacitor().down().label('10μF')
    elm.Line().left()
    elm.SourceSin().up().label('10V')

![Image 1: _images/index_1_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/index_1_0.svg)

Contents:

*   [Getting Started](https://schemdraw.readthedocs.io/en/stable/usage/start.html)
    *   [Installation](https://schemdraw.readthedocs.io/en/stable/usage/start.html#installation)
    *   [Overview](https://schemdraw.readthedocs.io/en/stable/usage/start.html#overview)
    *   [Viewing the Drawing](https://schemdraw.readthedocs.io/en/stable/usage/start.html#viewing-the-drawing)
    *   [Saving Drawings](https://schemdraw.readthedocs.io/en/stable/usage/start.html#saving-drawings)

*   [Usage](https://schemdraw.readthedocs.io/en/stable/usage/index.html)
    *   [Placing Elements](https://schemdraw.readthedocs.io/en/stable/usage/placement.html)
    *   [Labels](https://schemdraw.readthedocs.io/en/stable/usage/labels.html)
    *   [Styling](https://schemdraw.readthedocs.io/en/stable/usage/styles.html)
    *   [Backends](https://schemdraw.readthedocs.io/en/stable/usage/backends.html)

*   [Circuit Elements](https://schemdraw.readthedocs.io/en/stable/elements/elements.html)
    *   [Basic Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html)
    *   [Integrated Circuits](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html)
    *   [Connectors](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html)
    *   [Compound Elements](https://schemdraw.readthedocs.io/en/stable/elements/compound.html)
    *   [Digital Logic](https://schemdraw.readthedocs.io/en/stable/elements/logic.html)
    *   [Timing Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/timing.html)
    *   [Signal Processing](https://schemdraw.readthedocs.io/en/stable/elements/dsp.html)
    *   [Image-based Elements](https://schemdraw.readthedocs.io/en/stable/elements/images.html)
    *   [Pictorial Elements](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html)
    *   [Flowcharts and Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/flow.html)

*   [Circuit Gallery](https://schemdraw.readthedocs.io/en/stable/gallery/index.html)
    *   [Analog Circuits](https://schemdraw.readthedocs.io/en/stable/gallery/analog.html)
    *   [Opamp Circuits](https://schemdraw.readthedocs.io/en/stable/gallery/opamp.html)
    *   [Digital Logic](https://schemdraw.readthedocs.io/en/stable/gallery/logicgate.html)
    *   [Timing Diagrams](https://schemdraw.readthedocs.io/en/stable/gallery/timing.html)
    *   [Solid State](https://schemdraw.readthedocs.io/en/stable/gallery/solidstate.html)
    *   [Integrated Circuits](https://schemdraw.readthedocs.io/en/stable/gallery/ic.html)
    *   [Signal Processing](https://schemdraw.readthedocs.io/en/stable/gallery/signalproc.html)
    *   [Pictorial Schematics](https://schemdraw.readthedocs.io/en/stable/gallery/pictorial.html)
    *   [Flowcharting](https://schemdraw.readthedocs.io/en/stable/gallery/flowcharting.html)
    *   [Styles](https://schemdraw.readthedocs.io/en/stable/gallery/styles.html)

*   [Customizing Elements](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html)
    *   [Grouping Elements](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#grouping-elements)
    *   [Defining custom elements](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#defining-custom-elements)
    *   [Segment objects](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#segment-objects)
    *   [Matplotlib axis](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#matplotlib-axis)

*   [Class Definitions](https://schemdraw.readthedocs.io/en/stable/classes/index.html)
    *   [Drawing](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html)
    *   [Element](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#element)
    *   [Element2Term](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#element2term)
    *   [ElementDrawing](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#elementdrawing)
    *   [ElementImage](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#elementimage)
    *   [Element Style](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#element-style)
    *   [Segment Drawing Primitives](https://schemdraw.readthedocs.io/en/stable/classes/segments.html)
    *   [Electrical Elements](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html)
    *   [Logic Gates](https://schemdraw.readthedocs.io/en/stable/classes/logic.html)
    *   [Digital Signal Processing](https://schemdraw.readthedocs.io/en/stable/classes/dsp.html)
    *   [Pictorial Elements](https://schemdraw.readthedocs.io/en/stable/classes/pictorial.html)
    *   [Flowcharting](https://schemdraw.readthedocs.io/en/stable/classes/flow.html)

*   [Change Log](https://schemdraw.readthedocs.io/en/stable/changes.html)
*   [Development](https://schemdraw.readthedocs.io/en/stable/contributing.html)
    *   [Guidelines](https://schemdraw.readthedocs.io/en/stable/contributing.html#guidelines)
    *   [Citing Schemdraw](https://schemdraw.readthedocs.io/en/stable/contributing.html#citing-schemdraw)

* * *

Want to support Schemdraw development? Need more circuit examples? Pick up the Schemdraw Examples Pack on buymeacoffee.com:

[![Image 2: Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/cdelker/e/55648)

## Docs — https://schemdraw.readthedocs.io/en/stable/
The landing page above is the docs index (Sphinx table of contents; see its "Contents" list). Key pages follow.

## Getting Started — https://schemdraw.readthedocs.io/en/stable/usage/start.html
## Installation[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#installation "Link to this heading")

schemdraw can be installed from pip using

pip install schemdraw

or to include optional `matplotlib` backend dependencies:

pip install schemdraw[matplotlib]

To allow the SVG drawing [Backends](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#backends) to render math expressions, install the optional [ziamath](https://ziamath.readthedocs.io/) dependency with:

pip install schemdraw[svgmath]

Alternatively, schemdraw can be installed directly by downloading the source and running

pip install ./

Schemdraw requires Python 3.9 or higher.

## Overview[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#overview "Link to this heading")

The `schemdraw` module allows for drawing circuit elements. `schemdraw.elements` contains [Basic Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#electrical) pre-defined for use in a drawing. A common import structure is:

import schemdraw
import schemdraw.elements as elm

To make a circuit diagram, use a context manager (with statement) on a [`schemdraw.Drawing`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing "schemdraw.Drawing"). Then any [`schemdraw.elements.Element`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element "schemdraw.elements.Element") instances created within the with block added to the drawing:

with schemdraw.Drawing():
    elm.Resistor()
    elm.Capacitor()
    elm.Diode()

![Image 1: ../_images/start_2_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/start_2_0.svg)

Element placement and other properties are set using a chained method interface, for example:

with schemdraw.Drawing():
    elm.Resistor().label('100KΩ')
    elm.Capacitor().down().label('0.1μF', loc='bottom')
    elm.Line().left()
    elm.Ground()
    elm.SourceV().up().label('10V')

![Image 2: ../_images/start_3_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/start_3_0.svg)

Methods up, down, left, right specify the drawing direction, and label adds text to the element. If not specified, elements reuse the same direction from the previous element, and begin where the previous element ended.

Using the with context manager is a convenience, letting the drawing be displayed and saved upon exiting the with block. Schematics may also be created by assinging the new Drawing instance to a variable and adding elements to the drawing with d.add or d +=, then calling draw() and/or save() to show the drawing:

d = schemdraw.Drawing()
d += elm.Resistor()
...
d.draw()
d.save('my_circuit.svg')

For full details of placing and stylizing elements, see [Placing Elements](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#placement). and [`schemdraw.elements.Element`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element "schemdraw.elements.Element").

In general, parameters that control **what** is drawn are passed to the element itself, and parameters that control **how** things are drawn are set using chained Element methods. For example, to make a polarized Capacitor, pass polar=True as an argument to Capacitor, but to change the Capacitor’s color, use the .color() method: elm.Capacitor(polar=True).color(‘red’).

## Viewing the Drawing[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#viewing-the-drawing "Link to this heading")

### Jupyter[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#jupyter "Link to this heading")

When run in a Jupyter notebook, the schematic will be drawn to the cell output after the with block is exited. If your schematics pop up in an external window, and you are using the Matplotlib backend, set Matplotlib to inline mode before importing schemdraw:

%matplotlib inline

For best results when viewing circuits in the notebook, use a vector figure format, such as svg before importing schemdraw:

%config InlineBackend.figure_format = 'svg'

### Python Scripts and GUI/Web apps[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#python-scripts-and-gui-web-apps "Link to this heading")

If run as a Python script, the schematic will be opened in a pop-up window after the with block exits. Add the show=False option when creating the Drawing to suppress the window from appearing.

with schemdraw.Drawing(show=False) as d:
    ...

The raw image data as a bytes array can be obtained by calling .get_imagedata() with the after the with block exits. This can be useful for integrating schemdraw into an existing GUI or web application.

with schemdraw.Drawing() as drawing:
    ...
image_bytes = drawing.get_imagedata('svg')

### Headless Servers[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#headless-servers "Link to this heading")

When running on a server, sometimes there is no display available. The code may attempt to open the GUI preview window and fail. In these cases, try setting the Matplotlib backend to a non-GUI option. Before importing schemdraw, add these lines to use the Agg backend which does not have a GUI. Then get the drawing using d.get_imagedata(), or d.save() to get the image.

import matplotlib
matplotlib.use('Agg') # Set Matplotlib's backend here

Alternatively, use Schemdraw’s SVG backend (see [Backends](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#backends)).

## Saving Drawings[¶](https://schemdraw.readthedocs.io/en/stable/usage/start.html#saving-drawings "Link to this heading")

To save the schematic to a file, add the file parameter when setting up the Drawing. The image type is determined from the file extension. Options include svg, eps, png, pdf, and jpg when using the Matplotlib backend, and svg when using the SVG backend. A vector format such as svg is recommended for best image quality.

with schemdraw.Drawing(file='my_circuit.svg') as d:
    ...

The Drawing may also be saved using with the [`schemdraw.Drawing.save()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.save "schemdraw.Drawing.save") method.

## Placing Elements — https://schemdraw.readthedocs.io/en/stable/usage/placement.html
Elements instantiated insde a with block are automatically added to the Drawing. The Drawing maintains a current position and direction, such that the default placement of the next element will start at the end of the previous element, going in the same direction.

with schemdraw.Drawing():
    elm.Capacitor()
    elm.Resistor()
    elm.Diode()

![Image 1: ../_images/placement_1_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_1_0.svg)

If a direction method (up, down, left, right) is added to an element, the element is rotated in that direction, and future elements take the same direction:

with schemdraw.Drawing():
    elm.Capacitor()
    elm.Resistor().up()
    elm.Diode()

![Image 2: ../_images/placement_2_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_2_0.svg)

The theta method can be used to specify any rotation angle in degrees.

with schemdraw.Drawing():
    elm.Resistor().theta(20).label('R1')
    elm.Resistor().label('R2')  # Takes position and direction from R1

![Image 3: ../_images/placement_3_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_3_0.svg)

## Anchors and Positioning[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#anchors-and-positioning "Link to this heading")

All elements have a set of predefined anchor positions within the element. For example, a bipolar transistor has base, emitter, and collector anchors. All two-terminal elements have anchors named start, center, and end. Anchor names are shown for each element in [Circuit Elements](https://schemdraw.readthedocs.io/en/stable/elements/elements.html#elements). They are also listed in the docstring for each element.

![Image 4: ../_images/placement_4_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_4_0.svg)

Once an element is added to the drawing, all its anchor positions will be added as attributes to the element object, so the base position of transistor assigned to variable Q may be accessed via Q.base. Alternatively, anchor positions may be accessed using brackets: Q[‘base’]. This option is useful when anchors are generated that are not valid Python identifiers, for example when the anchor name may contain a dot or other symbol. The returned position is relative to the drawing origin, and will only be accessible once an element is placed in a drawing.

The element’s anchors attribute contains a dictionary of all anchors relative to the element’s origin and can be accessed before placement.

### At Method[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#at-method "Link to this heading")

To place an element at a specific location connected to another element, use the at method. For example, to draw an opamp and place a resistor on its output, store the Opamp instance to a variable. Then call the at method of the new element passing the Opamp.out anchor. After the resistor is drawn, the current drawing position is moved to the endpoint of the resistor.

with schemdraw.Drawing():
    opamp = elm.Opamp()
    elm.Resistor().right().at(opamp.out)

![Image 5: ../_images/placement_5_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_5_0.svg)

### Alignment[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#alignment "Link to this heading")

Anchors are also used to align new elements with respect to existing elements.

Suppose a resistor has just been placed, and now an Opamp should be connected to the resistor. The [`schemdraw.elements.Element.anchor()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element.anchor "schemdraw.elements.Element.anchor") method tells the Drawing which anchor on the Opamp should align with resistor. Here, an Opamp is placed at the end of a resistor, connected to the opamp’s in1 anchor (the inverting input).

with schemdraw.Drawing():
    elm.Resistor().label('R1')
    elm.Opamp().anchor('in1')  # Place the `in1` anchor at the current drawing position

![Image 6: ../_images/placement_6_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_6_0.svg)

Compared to anchoring the opamp at in2 (the noninverting input):

with schemdraw.Drawing():
    elm.Resistor().label('R2')
    elm.Opamp().anchor('in2')  # Place the `in2` anchor at the current drawing position

![Image 7: ../_images/placement_7_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_7_0.svg)

### Hold method[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#hold-method "Link to this heading")

To place an element without moving the drawing position, use the element’s [`schemdraw.elements.Element.hold()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element.hold "schemdraw.elements.Element.hold") method. The element will be placed without changing the drawing state.

with schemdraw.Drawing() as d:
    elm.Diode()  # Normal placement: drawing position moves to end of element
    elm.Dot().color('red')

    d.move(dx=-d.unit, dy=-1)
 elm.Diode().hold() # Hold method prevents position from changing    elm.Dot().color('blue')

![Image 8: ../_images/placement_8_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_8_0.svg)

### Drop Method[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#drop-method "Link to this heading")

Some elements, especially those with more than 2 terminals, do not necessarily leave the drawing position where desired, so after drawing an element, the current drawing position can be set using the [`schemdraw.elements.Element.drop()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element.drop "schemdraw.elements.Element.drop") method to specify the anchor at which to leave the drawing cursor.

with schemdraw.Drawing() as d:
    bjt1 = elm.BjtNpn()
    elm.Resistor().label('R1')  # Default cursor placement after placing BJT

    d.move_from(bjt1.base, dx=5)
 bjt2 = elm.BjtNpn().drop('emitter') # Leave the cursor on the emitter after placing BJT    elm.Resistor().label('R2')

![Image 9: ../_images/placement_9_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_9_0.svg)

### Drawing State[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#drawing-state "Link to this heading")

The [`schemdraw.Drawing`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing "schemdraw.Drawing") maintains a drawing state that includes the current x, y position, stored in the Drawing.here attribute as a (x, y) tuple, and drawing direction stored in the Drawing.theta attribute. The [`schemdraw.Drawing.hold()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.hold "schemdraw.Drawing.hold") method returns a context manager that saves the drawing state to a LIFO stack, with the state restored when the context manager exits.

with schemdraw.Drawing() as d:
    elm.Inductor()
    elm.Dot()
    print('d.here:', d.here)
 with d.hold(): # Save this drawing position/direction for later        elm.Capacitor().down(1.5)  # Go off in another direction temporarily
        elm.Ground(lead=False)
        print('d.here:', d.here)

    print('d.here:', d.here)   # Drawing state restored when the with-block exits
    elm.Diode()

d.here: Point(3.0,0.0)
d.here: Point(2.9999999999999996,-1.5)
d.here: Point(3.0,0.0)

![Image 10: ../_images/placement_10_1.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_10_1.svg)

Alternatively, the [`schemdraw.Drawing.push()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.push "schemdraw.Drawing.push") and [`schemdraw.Drawing.pop()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.pop "schemdraw.Drawing.pop") methods work in the same way without the context manager.

Changing the drawing position can be accomplished by calling [`schemdraw.Drawing.move()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.move "schemdraw.Drawing.move") or [`schemdraw.Drawing.move_from()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.move_from "schemdraw.Drawing.move_from").

## Dimensions[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#dimensions "Link to this heading")

The inner zig-zag portion of a resistor has length of 1 unit, while the default lead extensions are 1 unit on each side, making the default total resistor length 3 units. Placement methods such as at and to accept a tuple of (x, y) position in these units.

![Image 11: ../_images/placement_11_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_11_0.svg)

This default 2-terminal length can be changed using the unit parameter to the [`schemdraw.Drawing.config()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.config "schemdraw.Drawing.config") method:

with schemdraw.Drawing() as d:
    d.config(unit=2)
    ...

![Image 12: ../_images/placement_12_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_12_0.svg)

## Two-Terminal Elements[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#two-terminal-elements "Link to this heading")

In Schemdraw, a “Two-Terminal Element” is any element that can grow to fill a given length (this includes elements such as the Potentiometer, even though it electrically has three terminals). All two-terminal elements subclass [`schemdraw.elements.Element2Term`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element2Term "schemdraw.elements.Element2Term"). They have some additional methods for setting placement and length.

The length method sets an exact length for a two-terminal element. Alternatively, the up, down, left, and right methods on two-terminal elements take a length parameter.

with schemdraw.Drawing() as d:
    elm.Dot()
    elm.Resistor()
    elm.Dot()
 elm.Diode().length(6)    elm.Dot()

![Image 13: ../_images/placement_13_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_13_0.svg)

The to method will set an exact endpoint for a 2-terminal element. The starting point is still the ending location of the previous element. Notice the Diode is stretched longer than the standard element length in order to fill the diagonal distance.

with schemdraw.Drawing() as d:
    R = elm.Resistor()
    C = elm.Capacitor().up()
 Q = elm.Diode().to(R.start)

![Image 14: ../_images/placement_14_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_14_0.svg)

The tox and toy methods are useful for placing 2-terminal elements to “close the loop”, without requiring an exact length. They extend the element horizontally or vertically to the x- or y- coordinate of the anchor given as the argument. These methods automatically change the drawing direction. Here, the Line element does not need to specify an exact length to fill the space and connect back with the Source.

with schemdraw.Drawing():
    C = elm.Capacitor()
    elm.Diode()
    elm.Line().down()

    # Now we want to close the loop, but can use `tox`
    # to avoid having to know exactly how far to go.
    # The Line will extend horizontally to the same x-position
    # as the Capacitor's `start` anchor.
 elm.Line().tox(C.start)
    # Now close the loop by relying on the fact that all
    # two-terminal elements (including Source and Line)
    # are the same length by default
    elm.Source().up()

![Image 15: ../_images/placement_15_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_15_0.svg)

Finally, exact endpoints can also be specified using the endpoints method.

with schemdraw.Drawing():
    R = elm.Resistor()
    Q = elm.Diode().down(6)
    elm.Line().tox(R.start)
    elm.Capacitor().toy(R.start)
 elm.SourceV().endpoints(Q.end, R.start)

![Image 16: ../_images/placement_16_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_16_0.svg)

Two-terminal elements are centered between their endpoints. Occasionally, it is useful to place them off-center. Use the shift method with a value between -1 and 1 to shift the element to one side.

with schemdraw.Drawing():
    elm.Resistor().shift(-0.4).dot()
    elm.Resistor().shift(0.75)

![Image 17: ../_images/placement_17_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_17_0.svg)

## Orientation[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#orientation "Link to this heading")

The flip and reverse methods change orientation of directional elements such as Diodes, but they do not affect the drawing direction.

with schemdraw.Drawing():
    elm.Zener().label('Normal')
    elm.Zener().flip().label('Flip')
    elm.Zener().reverse().label('Reverse')

![Image 18: ../_images/placement_18_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_18_0.svg)

## Connecting Elements[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#connecting-elements "Link to this heading")

Typically, the [`schemdraw.elements.lines.Line`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Line "schemdraw.elements.lines.Line") element is used to connect elements together. More complex line routing requires multiple Line elements. The [`schemdraw.elements.lines.Wire`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Wire "schemdraw.elements.lines.Wire") element is used as a shortcut for placing multiple connecting lines at once. The Wire element connects the start and end points based on its shape parameter. The k parameter is used to set the distance before the wire first changes direction.

Wire Shape Parameters[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#id1 "Link to this table")
| Shape Parameter | Description |
| --- | --- |
| `-` | Direct Line |
| `-|` | Horizontal then vertical |
| `|-` | Vertical then horizontal |
| `|-|` or `n` | Vertical-horizontal-vertical (like an n or u) |
| `-|-` or `c` | Horizontal-vertical-horizontal (like a c or ↄ) |
| `-/-` or `z` | Horizontal-diagonal-horizontal |
| `|/|` or `N` | Vertical-diagonal-vertical |

elm.Wire('-', arrow='->').at(A.center).to(B.center).color('deeppink').label('"-"')
elm.Wire('|-', arrow='->').at(A.center).to(B.center).color('mediumblue').label('"|-"')
elm.Wire('-|', arrow='->').at(A.center).to(B.center).color('darkseagreen').label('"-|"')
elm.Wire('c', k=-1, arrow='->').at(C.center).to(D.center).color('darkorange').label('"c"', halign='left')
elm.Wire('n', arrow='->').at(C.center).to(D.center).color('orchid').label('"n"')
elm.Wire('N', arrow='->').at(E.center).to(F.center).color('darkred').label('"N"', 'start', ofst=(-.1, -.75))
elm.Wire('z', k=.5, arrow='->').at(E.center).to(F.center).color('teal').label('"z"', halign='left', ofst=(0, .5))

![Image 19: ../_images/placement_20_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_20_0.svg)

Both Line and Wire elements take an arrow parameter, a string specification of arrowhead types at the start and end of the wire. The arrow string may contain “<”, “>”, for arrowheads, “|” for an endcap, and “o” for a dot. Some examples are shown below:

with schemdraw.Drawing():
    elm.Line(arrow='->').label('"->"', 'right')
    elm.Line(arrow='<-').at((0, -.75)).label('"<-"', 'right')
    elm.Line(arrow='<->').at((0, -1.5)).label('"<->"', 'right')
    elm.Line(arrow='|->').at((0, -2.25)).label('"|->"', 'right')
    elm.Line(arrow='|-o').at((0, -3.0)).label('"|-o"', 'right')

![Image 20: ../_images/placement_21_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_21_0.svg)

Because dots are used to show connected wires, all two-terminal elements have dot and idot methods for quickly adding a dot at the end or beginning of the element, respectively.

elm.Resistor().dot()

![Image 21: ../_images/placement_22_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/placement_22_0.svg)

## Keyword Arguments[¶](https://schemdraw.readthedocs.io/en/stable/usage/placement.html#keyword-arguments "Link to this heading")

All [`schemdraw.elements.Element`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element "schemdraw.elements.Element") types take keyword arguments that can also be used to set element properties, partly for historical reasons but also for easy element setup via dictionary unpacking. The keyword arguments are equivalent to calling the Element setup methods. The keyword arguments are not validated or type checked, so the chained method interface described above is recommended for configuring elements.

| Keyword Argument | Method Equivalent |
| --- | --- |
| d=’up’ | .up() |
| d=’down’ | .down() |
| d=’left’ | .left() |
| d=’right’ | .right() |
| theta=X | .theta(X) |
| at=X or xy=X | .at(X) |
| flip=True | .flip() |
| reverse=True | .reverse() |
| anchor=X | .anchor(X) |
| zoom=X | .scale(X) |
| color=X | .color(X) |
| fill=X | .fill(X) |
| ls=X | .linestyle(X) |
| lw=X | .linewidth(X) |
| zorder=X | .zorder(X) |
| move_cur=False | .hold() |
| label=X | .label(X) |
| botlabel=X | .label(X, loc=’bottom’) |
| lftlabel=X | .label(X, loc=’left’) |
| rgtlabel=X | .label(X, loc=’right’) |
| toplabel=X | .label(X, loc=’top’) |
| lblloc=X | .label(…, loc=X) |

## Labels — https://schemdraw.readthedocs.io/en/stable/usage/labels.html
Labels are added to elements using the [`schemdraw.elements.Element.label()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element.label "schemdraw.elements.Element.label") method. Some unicode utf-8 characters are allowed, such as `'1μF'` and `'1MΩ'` if the character is included in your font set. Alternatively, full LaTeX math expressions can be rendered when enclosed in $..$ For a description of supported math expressions, in the Matplotlib backend see [Matplotlib Mathtext](https://matplotlib.org/stable/tutorials/text/mathtext.html), and the SVG backend refer to the [Ziamath](https://ziamath.readthedocs.io/) package. Subscripts and superscripts are also added using LaTeX math mode, enclosed in $..$:

with schemdraw.Drawing():
    elm.Resistor().label('1MΩ')
    elm.Capacitor().label('1μF')
    elm.Capacitor().label(r'$v = \frac{1}{C} \int i dt$')
    elm.Resistor().at((0, -2)).label('$R_0$')
    elm.Capacitor().label('$x^2$')

![Image 1: ../_images/labels_1_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_1_0.svg)

## Location[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#location "Link to this heading")

The label location is specified with the loc parameter to the label method. It can be left, right, top, bottom, or the name of a defined anchor within the element. These directions do not depend on rotation. A label with loc=’left’ is always on the leftmost terminal of the element.

with schemdraw.Drawing():
    (elm.Resistor()
        .label('Label')  # 'top' is default
        .label('Bottom', loc='bottom')
        .label('Right', loc='right')
        .label('Left', loc='left'))

![Image 2: ../_images/labels_2_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_2_0.svg)

Labels may also be placed near an element anchor by giving the anchor name as the loc parameter.

with schemdraw.Drawing():
    (elm.BjtNpn()
        .label('b', loc='base')
        .label('c', loc='collector')
        .label('e', loc='emitter'))

![Image 3: ../_images/labels_3_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_3_0.svg)

The [`schemdraw.elements.Element.label()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element.label "schemdraw.elements.Element.label") method also takes parameters that control the label’s rotation, offset, font, alignment, and color. Label text stays horizontal by default, but may be rotated to the same angle as the element using rotate=True, or any angle X in degrees with rotate=X. Offsets apply vertically if a float value is given, or in both x and y if a tuple is given.

with schemdraw.Drawing():
    elm.Resistor().label('no offset')
    elm.Resistor().label('offset', ofst=1)
    elm.Resistor().label('offset (x, y)', ofst=(-.6, .2))
    elm.Resistor().theta(-45).label('no rotate')
    elm.Resistor().theta(-45).label('rotate', rotate=True)
    elm.Resistor().theta(45).label('90°', rotate=90)

![Image 4: ../_images/labels_4_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_4_0.svg)

Labels may also be added anywhere using the [`schemdraw.elements.lines.Label`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Label "schemdraw.elements.lines.Label") element. The element itself draws nothing, but labels can be added to it:

elm.Label().label('Hello')

## Voltage Labels[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#voltage-labels "Link to this heading")

A label may also be a list/tuple of strings, which will be evenly-spaced along the length of the element. This allows for labeling positive and negative along with a component name, for example:

elm.Resistor().label(('–','$V_1$','+'))  # Note: using endash U+2013 character

![Image 5: ../_images/labels_5_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_5_0.svg)

Use the Gap element to label voltage across a terminal:

with schemdraw.Drawing():
    elm.Line().dot(open=True)
    elm.Gap().label(('–','$V_o$','+'))
    elm.Line().idot(open=True)

![Image 6: ../_images/labels_6_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_6_0.svg)

A voltage label drawn as an arc over the element may be added using [`schemdraw.elements.lines.VoltageLabelArc`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.VoltageLabelArc "schemdraw.elements.lines.VoltageLabelArc").

with schemdraw.Drawing():
    R1 = elm.Resistor()
    elm.VoltageLabelArc().at(R1).label('V1')

![Image 7: ../_images/labels_7_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_7_0.svg)

## Current Arrow Labels[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#current-arrow-labels "Link to this heading")

### Current Arrow[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#current-arrow "Link to this heading")

To label the current through an element, the [`schemdraw.elements.lines.CurrentLabel`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.CurrentLabel "schemdraw.elements.lines.CurrentLabel") element can be added. The at method of this element can take an Element instance to label, and the arrow will be placed over the center of that Element.

with schemdraw.Drawing():
    R1 = elm.Resistor()
    elm.CurrentLabel().at(R1).label('10 mA')

![Image 8: ../_images/labels_8_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_8_0.svg)

For transistors, the label will follow sensible bias currents by default.

with schemdraw.Drawing() as d:
    Q1 = elm.AnalogNFet()
    elm.CurrentLabel().at(Q1).label('10 µA')
    d.move(3)
    Q2 = elm.AnalogNFet().flip().reverse()
    elm.CurrentLabel().at(Q2).label('10 µA')

![Image 9: ../_images/labels_9_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_9_0.svg)

### Inline Current Arrow[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#inline-current-arrow "Link to this heading")

Alternatively, current labels can be drawn inline as arrowheads on the leads of 2-terminal elements using [`schemdraw.elements.lines.CurrentLabelInline`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.CurrentLabelInline "schemdraw.elements.lines.CurrentLabelInline"). Parameters direction and start control whether the arrow is shown pointing into or out of the element, and which end to place the arrowhead on.

with schemdraw.Drawing():
    R1 = elm.Resistor()
    elm.CurrentLabelInline(direction='in').at(R1).label('10 mA')

![Image 10: ../_images/labels_10_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_10_0.svg)

### Loop Current[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#loop-current "Link to this heading")

Loop currents can be added using [`schemdraw.elements.lines.LoopCurrent`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.LoopCurrent "schemdraw.elements.lines.LoopCurrent"), given a list of 4 existing elements surrounding the loop.

with schemdraw.Drawing():
    R1 = elm.Resistor()
    C1 = elm.Capacitor().down()
    D1 = elm.Diode().fill(True).left()
    L1 = elm.Inductor().up()
    elm.LoopCurrent([R1, C1, D1, L1], direction='cw').label('$I_1$')

![Image 11: ../_images/labels_11_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_11_0.svg)

Alternatively, loop current arrows can be added anywhere with any size using [`schemdraw.elements.lines.LoopArrow`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.LoopArrow "schemdraw.elements.lines.LoopArrow").

with schemdraw.Drawing():
    a = elm.Line().dot()
    elm.LoopArrow(width=.75, height=.75).at(a.end)

![Image 12: ../_images/labels_12_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_12_0.svg)

### Impedance Arrow Label[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#impedance-arrow-label "Link to this heading")

A right-angle arrow label, often used to indicate impedance looking into a node, is added using [`schemdraw.elements.lines.ZLabel`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.ZLabel "schemdraw.elements.lines.ZLabel").

with schemdraw.Drawing():
    R = elm.RBox().right()
    elm.ZLabel().at(R).label('$Z_{in}$')

![Image 13: ../_images/labels_13_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_13_0.svg)

## Annotations[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#annotations "Link to this heading")

To make text and arrow annotations to a schematic, the [`schemdraw.elements.lines.Annotate`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Annotate "schemdraw.elements.lines.Annotate") element draws a curvy arrow with label placed at it’s end. It is based on the [`schemdraw.elements.lines.Arc3`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Arc3 "schemdraw.elements.lines.Arc3") element.

The [`schemdraw.elements.lines.Encircle`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.Encircle "schemdraw.elements.lines.Encircle") and [`schemdraw.elements.lines.EncircleBox`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.lines.EncircleBox "schemdraw.elements.lines.EncircleBox") elements draw an ellipse, or rounded rectangle, surrounding a list of elements.

parallel = elm.Encircle([R1, R2], padx=.8).linestyle('--').linewidth(1).color('red')
series = elm.Encircle([R3, R4], padx=.8).linestyle('--').linewidth(1).color('blue')

elm.Annotate().at(parallel.NNE).delta(dx=1, dy=1).label('Parallel').color('red')
elm.Annotate(th1=0).at(series.ENE).delta(dx=1.5, dy=1).label('Series').color('blue')

![Image 14: ../_images/labels_15_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_15_0.svg)

## Links[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#links "Link to this heading")

In the SVG backend and text mode, hyperlinks may be added to labels using the href attribute. This example adds a hyperlink to the top of this page.

schemdraw.use('svg')
schemdraw.svgconfig.text = 'text'

with schemdraw.Drawing() as d:
    elm.Resistor().label(r'Link to Top', href="#top", color="blue")

Due to browser restrictions, SVG images having links used in HTML files must be included inline as <svg> tags in the html, not embedded as images with <img src=”figure.svg”>.

## Decoration[¶](https://schemdraw.readthedocs.io/en/stable/usage/labels.html#decoration "Link to this heading")

Text decoration (underline, overline, and strike-through) may also be added in the SVG backend:

schemdraw.use('svg')
schemdraw.svgconfig.text = 'text'

with schemdraw.Drawing():
    elm.Resistor().label('Underline', decoration='underline')
    elm.Resistor().label('Overline', decoration='overline')
    elm.Resistor().label('Strike Through', decoration='line-through')

![Image 15: ../_images/labels_16_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/labels_16_0.svg)

## Backends — https://schemdraw.readthedocs.io/en/stable/usage/backends.html
The backend is the “canvas” on which a schematic is drawn. Schemdraw supports two backends: Matplotlib, and SVG.

## Matplotlib Backend[¶](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#matplotlib-backend "Link to this heading")

By default, all schematics are drawn on a Matplotlib axis if Matplotlib is installed and importable. A new Matplotlib Figure and Axis will be created, with no frame or borders. A schematic may be added to an existing Axis by using the [`schemdraw.Drawing.draw()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.draw "schemdraw.Drawing.draw") method and setting the canvas parameter to an existing Axis instance.

The Matplotlib backend renders text labels as primative lines and arcs rather than text elements by default. This has the downside that SVG editors, such as Inkscape, cannot perform textual searches on the SVGs. The upside is that there is no dependence on installed fonts on the hosts that open the SVGs.

To configure Matplotlib to render labels as SVG text elements:

import matplotlib
matplotlib.rcParams['svg.fonttype'] = 'none'

## SVG Backend[¶](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#svg-backend "Link to this heading")

Schematics can also be drawn on directly to an SVG image backend. The SVG backend can be enabled for all drawings by calling:

schemdraw.use('svg')

The backend can be changed at any time. Alternatively, the backend can be set individually on each Drawing using the canvas parameter:

with schemdraw.Drawing(canvas='svg') as d:
    ...

Use additional Python libraries, such as [pycairo](https://cairosvg.org/), to convert the SVG output into other image formats.

### Math Text[¶](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#math-text "Link to this heading")

The SVG backend has basic math text support, including greek symbols, subscripts, and superscripts. However, if [ziamath](https://ziamath.readthedocs.io/) and [latex2mathml](https://pypi.org/project/latex2mathml/) packages are installed, they will be used for full Latex math support.

The SVG backend can produce searchable-text SVGs by setting:

schemdraw.svgconfig.text = 'text'

However, text mode does not support full Latex compatibility. To switch back to rendering text as SVG paths:

schemdraw.svgconfig.text = 'path'

Some SVG renderers are not fully compatible with SVG2.0. For better compatibility with SVG1.x, use

schemdraw.svgconfig.svg2 = False

The decimal precision of SVG elements can be set using

schemdraw.svgconfig.precision = 2

## Backend Comparison[¶](https://schemdraw.readthedocs.io/en/stable/usage/backends.html#backend-comparison "Link to this heading")

Reasons to choose the SVG backend include:

> *   No Matplotlib/Numpy dependency required (huge file size savings if bundling an executable).
> 
> *   Speed. The SVG backend draws 4-10x faster than Matplotlib, depending on the circuit complexity.

Reasons to use Matplotlib backend:

> *   To customize the schematic after drawing it by using other Matplotlib functionality.
> 
> *   To render directly in other, non-SVG, image formats, with no additional code.

## Circuit Elements — https://schemdraw.readthedocs.io/en/stable/elements/elements.html
# Circuit Elements[¶](https://schemdraw.readthedocs.io/en/stable/elements/elements.html#circuit-elements "Link to this heading")

*   [Basic Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html)
    *   [Two-terminal](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#two-terminal)
    *   [Single-Terminal](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#single-terminal)
    *   [Switches](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#id1)
    *   [Audio Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#audio-elements)
    *   [Labels](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#labels)
    *   [Operational Amplifiers](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#operational-amplifiers)
    *   [Transistors](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#transistors)
    *   [Vacuum Tubes](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#vacuum-tubes)
    *   [Cables](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#cables)
    *   [Transformers](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html#transformers)

*   [Integrated Circuits](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html)
    *   [Multiplexers](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html#multiplexers)
    *   [Seven-Segment Display](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html#seven-segment-display)
    *   [DIP Integrated Circuits](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html#dip-integrated-circuits)
    *   [Predefined ICs](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html#predefined-ics)

*   [Connectors](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html)
    *   [Headers](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html#headers)
    *   [D-Sub Connectors](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html#d-sub-connectors)
    *   [Multiple Lines](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html#multiple-lines)
    *   [Data Busses](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html#data-busses)
    *   [Outlets](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html#outlets)

*   [Compound Elements](https://schemdraw.readthedocs.io/en/stable/elements/compound.html)
    *   [Optocoupler](https://schemdraw.readthedocs.io/en/stable/elements/compound.html#optocoupler)
    *   [Relay](https://schemdraw.readthedocs.io/en/stable/elements/compound.html#relay)
    *   [Wheatstone](https://schemdraw.readthedocs.io/en/stable/elements/compound.html#wheatstone)
    *   [Rectifier](https://schemdraw.readthedocs.io/en/stable/elements/compound.html#rectifier)
    *   [Two-ports](https://schemdraw.readthedocs.io/en/stable/elements/compound.html#two-ports)

*   [Digital Logic](https://schemdraw.readthedocs.io/en/stable/elements/logic.html)
    *   [Logic Parser](https://schemdraw.readthedocs.io/en/stable/elements/logic.html#logic-parser)
    *   [Truth Tables](https://schemdraw.readthedocs.io/en/stable/elements/logic.html#truth-tables)
    *   [Karnaugh Maps](https://schemdraw.readthedocs.io/en/stable/elements/logic.html#karnaugh-maps)

*   [Timing Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/timing.html)
    *   [Timing Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/timing.html#id1)
    *   [Bit Field Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/timing.html#bit-field-diagrams)

*   [Signal Processing](https://schemdraw.readthedocs.io/en/stable/elements/dsp.html)
*   [Image-based Elements](https://schemdraw.readthedocs.io/en/stable/elements/images.html)
*   [Pictorial Elements](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html)
    *   [Breadboard](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#breadboard)
    *   [Resistors](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#resistors)
    *   [Dual-inline Packages (DIP)](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#dual-inline-packages-dip)
    *   [Colors](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#colors)
    *   [Dimensions](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#dimensions)
    *   [Example](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#example)
    *   [Fritzing Part Files](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html#fritzing-part-files)

*   [Flowcharts and Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/flow.html)
    *   [Connecting Lines](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#connecting-lines)
    *   [Decisions](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#decisions)
    *   [Layout and Flow](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#layout-and-flow)
    *   [Containers](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#containers)
    *   [Examples](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#examples)

# [Schemdraw](https://schemdraw.readthedocs.io/en/stable/index.html)

### Navigation

Contents:

*   [Getting Started](https://schemdraw.readthedocs.io/en/stable/usage/start.html)
*   [Usage](https://schemdraw.readthedocs.io/en/stable/usage/index.html)
*   [Circuit Elements](https://schemdraw.readthedocs.io/en/stable/elements/elements.html#)
    *   [Basic Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html)
    *   [Integrated Circuits](https://schemdraw.readthedocs.io/en/stable/elements/intcircuits.html)
    *   [Connectors](https://schemdraw.readthedocs.io/en/stable/elements/connectors.html)
    *   [Compound Elements](https://schemdraw.readthedocs.io/en/stable/elements/compound.html)
    *   [Digital Logic](https://schemdraw.readthedocs.io/en/stable/elements/logic.html)
    *   [Timing Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/timing.html)
    *   [Signal Processing](https://schemdraw.readthedocs.io/en/stable/elements/dsp.html)
    *   [Image-based Elements](https://schemdraw.readthedocs.io/en/stable/elements/images.html)
    *   [Pictorial Elements](https://schemdraw.readthedocs.io/en/stable/elements/pictorial.html)
    *   [Flowcharts and Diagrams](https://schemdraw.readthedocs.io/en/stable/elements/flow.html)

*   [Circuit Gallery](https://schemdraw.readthedocs.io/en/stable/gallery/index.html)
*   [Customizing Elements](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html)
*   [Class Definitions](https://schemdraw.readthedocs.io/en/stable/classes/index.html)
*   [Change Log](https://schemdraw.readthedocs.io/en/stable/changes.html)
*   [Development](https://schemdraw.readthedocs.io/en/stable/contributing.html)

### Related Topics

*   [Documentation overview](https://schemdraw.readthedocs.io/en/stable/index.html)
    *   Previous: [Backends](https://schemdraw.readthedocs.io/en/stable/usage/backends.html "previous chapter")
    *   Next: [Basic Elements](https://schemdraw.readthedocs.io/en/stable/elements/electrical.html "next chapter")

### Quick search

[![Image 1: Sponsored: Bruno](https://media.ethicalads.io/images/2026/07/Ethical_240x180-3.jpg)](https://server.ethicalads.io/proxy/click/11070/01a23846-069e-7c63-913d-dda0563c4462/)

[**Test APIs. Commit them.**Bruno works with Git, your IDE, and your agents.**Try Bruno**](https://server.ethicalads.io/proxy/click/11070/01a23846-069e-7c63-913d-dda0563c4462/)

_[Ad by EthicalAds](https://www.ethicalads.io/?ref=rtd-sidebar)_ · [ℹ️](https://www.ethicalads.io/advertisers/?ref=rtd-sidebar-buy-ads)

![Image 2](https://server.ethicalads.io/proxy/view/11070/01a23846-069e-7c63-913d-dda0563c4462/)

 ©2026, Collin J. Delker. | Powered by [Sphinx 7.4.7](https://www.sphinx-doc.org/)&[Alabaster 0.7.16](https://alabaster.readthedocs.io/) | [Page source](https://schemdraw.readthedocs.io/en/stable/_sources/elements/elements.rst.txt)

## Flowcharts and Diagrams — https://schemdraw.readthedocs.io/en/stable/elements/flow.html
Schemdraw provides basic symbols for flowcharting and state diagrams. The [`schemdraw.flow.flow`](https://schemdraw.readthedocs.io/en/stable/classes/flow.html#module-schemdraw.flow.flow "schemdraw.flow.flow") module contains a set of functions for defining flowchart blocks and connecting lines that can be added to schemdraw Drawings.

from schemdraw import flow

Flowchart blocks:

![Image 1: ../_images/flow_1_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_1_0.svg)

Some elements have been defined with multiple names, which can be used depending on the context or user preference:

![Image 2: ../_images/flow_2_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_2_0.svg)

All flowchart symbols have 16 anchor positions named for the compass directions: ‘N’, ‘S’, ‘E’, ‘W’, ‘NE’, ‘SE, ‘NNE’, etc., plus a ‘center’ anchor.

The [`schemdraw.elements.intcircuits.Ic`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.intcircuits.Ic "schemdraw.elements.intcircuits.Ic") element can be used with the flowchart elements to create blocks with other inputs/outputs per side if needed.

The size of each block must be specified manually using w and h or r parameters to size each block to fit any labels.

## Connecting Lines[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#connecting-lines "Link to this heading")

Typical flowcharts will use Line or Arrow elements to connect the boxes. The line and arrow elements have been included in the flow module for convenience.

with schemdraw.Drawing() as d:
    d.config(fontsize=10, unit=.5)
    flow.Terminal().label('Start')
    flow.Arrow()
    flow.Process().label('Do something').drop('E')
    flow.Arrow().right()
    flow.Process().label('Do something\nelse')

![Image 3: ../_images/flow_3_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_3_0.svg)

Some flow diagrams, such as State Machine diagrams, often use curved connectors between states. Several Arc connectors are available. Each Arc element takes an arrow parameter, which may be ‘->’, ‘<-’, or ‘<->’, to define the end(s) on which to draw arrowheads.

### Arc2[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#arc2 "Link to this heading")

Arc2 draws a symmetric quadratic Bezier curve between the endpoints, with curvature controlled by parameter k. Endpoints of the arc should be specified using at() and to() methods.

with schemdraw.Drawing(fontsize=12, unit=1):
    a = flow.State().label('A')
    b = flow.State(arrow='->').label('B').at((4, 0))
    flow.Arc2(arrow='->').at(a.NE).to(b.NW).color('deeppink').label('Arc2')
    flow.Arc2(k=.2, arrow='<->').at(b.SW).to(a.SE).color('mediumblue').label('Arc2')

![Image 4: ../_images/flow_4_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_4_0.svg)

### ArcZ and ArcN[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#arcz-and-arcn "Link to this heading")

These draw symmetric cubic Bezier curves between the endpoints. The ArcZ curve approaches the endpoints horizontally, and ArcN approaches them vertically.

with schemdraw.Drawing(fontsize=12, unit=1):
    a = flow.State().label('A')
    b = flow.State().label('B').at((4, 4))
    c = flow.State().label('C').at((8, 0))
    flow.ArcN(arrow='<->').at(a.N).to(b.S).color('deeppink').label('ArcN')
    flow.ArcZ(arrow='<->').at(b.E).to(c.W).color('mediumblue').label('ArcZ')

![Image 5: ../_images/flow_5_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_5_0.svg)

### Arc3[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#arc3 "Link to this heading")

The Arc3 curve is an arbitrary cubic Bezier curve, defined by endpoints and angle of approach to each endpoint. ArcZ and ArcN are simply Arc3 defined with the angles as 0 and 180, or 90 and 270, respectively.

with schemdraw.Drawing(fontsize=12, unit=1):
    a = flow.State().label('A')
    b = flow.State().label('B').at((3, 3))
    flow.Arc3(th1=75, th2=-45, arrow='<->').at(a.N).to(b.SE).color('deeppink').label('Arc3')

![Image 6: ../_images/flow_6_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_6_0.svg)

### ArcLoop[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#arcloop "Link to this heading")

The ArcLoop curve draws a partial circle that intersects the two endpoints, with the given radius. Often used in state machine diagrams to indicate cases where the state does not change.

with schemdraw.Drawing(fontsize=12, unit=1):
    a = flow.State().label('A')
    flow.ArcLoop(arrow='<-').at(a.NW).to(a.NNE).color('mediumblue').label('ArcLoop', halign='center')

![Image 7: ../_images/flow_7_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_7_0.svg)

## Decisions[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#decisions "Link to this heading")

To label the decision branches, the [`schemdraw.flow.flow.Decision`](https://schemdraw.readthedocs.io/en/stable/classes/flow.html#schemdraw.flow.flow.Decision "schemdraw.flow.flow.Decision") element takes keyword arguments for each cardinal direction. For example:

decision = flow.Decision(W='Yes', E='No', S='Maybe').label('Question?')

![Image 8: ../_images/flow_10_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_10_0.svg)

## Layout and Flow[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#layout-and-flow "Link to this heading")

Without any directions specified, boxes flow top to bottom (see left image). If a direction is specified (right image), the flow will continue in that direction, starting the next arrow at an appropriate anchor. Otherwise, the drop method is useful for specifing where to begin the next arrow.

with schemdraw.Drawing() as d:
    d.config(fontsize=10, unit=.5)
    flow.Terminal().label('Start')
    flow.Arrow()
    flow.Process().label('Step 1')
    flow.Arrow()
    flow.Process().label('Step 2').drop('E')
    flow.Arrow().right()
    flow.Connect().label('Next')

    flow.Terminal().label('Start').at((4, 0))
    flow.Arrow().theta(-45)
    flow.Process().label('Step 1')
    flow.Arrow()
    flow.Process().label('Step 2').drop('E')
    flow.Arrow().right()
    flow.Connect().label('Next')

![Image 9: ../_images/flow_11_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_11_0.svg)

## Containers[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#containers "Link to this heading")

Use [`schemdraw.Drawing.container()`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.Drawing.container "schemdraw.Drawing.container") as a context manager to add elements to be enclosed in a box. The elements in the container are added to the outer drawing too; the container just draws the box around them when it exits the with.

with schemdraw.Drawing(unit=1) as d:
    flow.Start().label('Start')
    flow.Arrow().down(1.5)
    with d.container() as c:
        flow.Box().label('Step 1').drop('E')
        flow.Arrow().right()
        flow.Box().label('Step 2')
        c.color('red')
        c.label('Subprocess', loc='N', halign='center', valign='top')
    flow.Arrow().right()
    flow.Start().label('End').anchor('W')

![Image 10: ../_images/flow_12_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/flow_12_0.svg)

Containers may be nested, calling container() on either a Drawing, or another Container.

## Examples[¶](https://schemdraw.readthedocs.io/en/stable/elements/flow.html#examples "Link to this heading")

See the [Flowcharting](https://schemdraw.readthedocs.io/en/stable/gallery/flowcharting.html#galleryflow) Gallery for more examples.

## Customizing Elements — https://schemdraw.readthedocs.io/en/stable/usage/customizing.html
## Grouping Elements[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#grouping-elements "Link to this heading")

There are two ways to combine multiple elements into a single reusable element. [`schemdraw.elements.ElementDrawing`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.ElementDrawing "schemdraw.elements.ElementDrawing") transforms another Drawing into a single element. [`schemdraw.elements.compound.ElementCompound`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.compound.ElementCompound "schemdraw.elements.compound.ElementCompound") creates a new element from multiple elements.

### ElementDrawing[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#elementdrawing "Link to this heading")

If a set of circuit elements are to be reused multiple times, they can be grouped into a single element. Create and populate a drawing, but set show=False. Instead, use the Drawing to create a new [`schemdraw.elements.ElementDrawing`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.ElementDrawing "schemdraw.elements.ElementDrawing"), which converts the drawing into an element instance to add to other drawings.

with schemdraw.Drawing(show=False) as d1:
    d1 += elm.Resistor()
    d1.push()
    d1 += elm.Capacitor().down()
    d1 += elm.Line().left()
    d1.pop()

with schemdraw.Drawing() as d2: # Add a second drawing for i in range(3): d2 += elm.ElementDrawing(d1) # Add the first drawing to it 3 times

![Image 1: ../_images/customizing_1_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/customizing_1_0.svg)

### ElementCompound[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#elementcompound "Link to this heading")

An [`schemdraw.elements.compound.ElementCompound`](https://schemdraw.readthedocs.io/en/stable/classes/electrical.html#schemdraw.elements.compound.ElementCompound "schemdraw.elements.compound.ElementCompound") acts like a Drawing on which other elements may be added. Elements are added in the setup method.

class RC(elm.ElementCompound):
    def setup(self):
        self.r = self.add(elm.Resistor().length(1).scale(.5))
        self.c = self.add(elm.Capacitor().length(1).scale(.5))
        self.elmparams['drop'] = self.c.end

with schemdraw.Drawing():
    r1 = RC()
    r2 = RC()

![Image 2: ../_images/customizing_2_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/customizing_2_0.svg)

Elements assigned to an attribute of the class will have absolute anchor positions accessible via the index. For example, to get the ending position of the resistor in the second RC:

r2['r.end']

Point(3.0,0.0)

## Defining custom elements[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#defining-custom-elements "Link to this heading")

All elements are subclasses of [`schemdraw.elements.Element`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element "schemdraw.elements.Element") or [`schemdraw.elements.Element2Term`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element2Term "schemdraw.elements.Element2Term"). Subclasses only need to define the  __init__  method in order to add lines, shapes, and text to the new element, all of which are defined using [`schemdraw.segments.Segment`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.Segment "schemdraw.segments.Segment") classes. New Segments should be appended to the Element.segments attribute list.

Coordinates are all defined in element cooridnates, where the element begins at (0, 0) and is drawn from left to right. The drawing engine will rotate and translate the element to its final position, and for two-terminal elements deriving from Element2Term, will add lead extensions to the correct length depending on the element’s placement parameters. Therefore elements deriving from Element2Term should not define the lead extensions (e.g. a Resistor only defines the zig-zag portion). A standard resistor is 1 drawing unit long, and with default lead extension will become 3 units long.

Segments include [`schemdraw.segments.Segment`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.Segment "schemdraw.segments.Segment"), [`schemdraw.segments.SegmentPoly`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.SegmentPoly "schemdraw.segments.SegmentPoly"), [`schemdraw.segments.SegmentCircle`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.SegmentCircle "schemdraw.segments.SegmentCircle"), [`schemdraw.segments.SegmentArc`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.SegmentArc "schemdraw.segments.SegmentArc"), [`schemdraw.segments.SegmentText`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.SegmentText "schemdraw.segments.SegmentText"), and [`schemdraw.segments.SegmentBezier`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.SegmentBezier "schemdraw.segments.SegmentBezier").

As an example, here’s the definition of our favorite element, the resistor:

class Resistor(Element2Term):
    def  __init__ (self, **kwargs):
        super(). __init__ (**kwargs)
        self.segments.append(Segment([(0, 0),
                                      (0.5*reswidth, resheight),
                                      (1.5*reswidth, -resheight),
                                      (2.5*reswidth, resheight),
                                      (3.5*reswidth, -resheight),
                                      (4.5*reswidth, resheight),
                                      (5.5*reswidth, -resheight),
                                      (6*reswidth, 0)]))

The resistor is made of one path. reswidth and resheight are constants that define the height and width of the resistor zigzag (and are referenced by several other elements too). Browse the source code in the Schemdraw.elements submodule to see the definitions of the other built-in elements.

In addition to the list of Segments, any named anchors and other parameters should be specified. Anchors should be added to the Element.anchors dictionary as {name: (x, y)} key/value pairs.

### Parameters and Defaults[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#parameters-and-defaults "Link to this heading")

Element subclasses may have an _element_defaults class attribute dictionary to specify default parameters used for drawing the element. This dictionary will be ChainMapped with the _element_defaults from all its parent classes into the Element.defaults dictionary the user may change to modify default behaviors.

To access any of these parameters when defining the element, use the self.params dictionary, which ensures the correct parameter, whether a default value, a default from a parent class, or a parameter overriden by the user, is obtained. Any non-None named arguments provided to the Element will be inserted into self.params automatically (by the Element.__new__ method).

Parameters that need to be set dynamically during instantiation should be set in the self.elmparams dictionary, so they may still be overriden by the user.

For example, consider the Dot element:

class Dot(Element):
 ''' Connection Dot

 Keyword Args:
 radius: Radius of dot [default: 0.075]
 open: Draw as an open circle [default: False]
 '''
    _element_defaults = {
        'radius': 0.075,
        'open': False}
    def  __init__ (self,
                radius: Optional[float] = None,
                open: Optional[bool] = None,
                **kwargs):
        super(). __init__ (**kwargs)
        fill = 'bg' if self.params['open'] else True
        self.elmparams['fill'] = fill
        self.segments.append(SegmentCircle((0, 0), self.params['radius']))
        self.anchors['center'] = (0, 0)

It contains two default parameters, radius, and open. The user may override these for every new Dot by setting Dot.defaults[‘radius’] = value. Or to override the defaults for a single instance of Dot, provide the parameter at instantiation: Dot(radius=value).

Inside the Dot.__init__ method, the fill parameter is determined based on the value of the open parameter, read from self.params[‘open’]. The Dot is filled when the dot is not open, but filled with background color (‘bg’) when the dot is open. Because the fill value was added to self.elmparams, the user may sitll specify their own fill color using Dot(fill=color).

Next, a SegmentCircle is added with radius taken from self.params[‘radius’], so that the default radius will be used unless overridden. Finally, an anchor named center is defined at the center of the dot.

When drawn, the parameters for the element are obtained from a ChainMap of the parameters in this order of preference:

1.   Setter methods like .fill() or .color() called after the element is instantiated

2.   Named arguments provided to Element instantiation

3.   Defaults set by the user in Element.defaults (inheriting from parent classes)

4.   Parameters defined in the Element attribute self.elmparams

5.   Parameters defined by Drawing.config

6.   Parameters defined by Schemdraw.config

### Flux Capacitor Example[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#flux-capacitor-example "Link to this heading")

For an example, let’s make a flux capacitor circuit element.

Since everyone knows a flux-capacitor has three branches, we should subclass the standard [`schemdraw.elements.Element`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element "schemdraw.elements.Element") class instead of [`schemdraw.elements.Element2Term`](https://schemdraw.readthedocs.io/en/stable/classes/drawing.html#schemdraw.elements.Element2Term "schemdraw.elements.Element2Term"). Start by importing the Segments and define the class name and  __init__  function:

from schemdraw.segments import *

class FluxCapacitor(Element):
    def  __init__ (self, **kwargs):
        super(). __init__ (**kwargs)

The kwargs are passed to super to initialize the Element.

We want a dot in the center of our flux capacitor, so start by adding a SegmentCircle. The fclen and radius variables could be set as arguments to the __init__ and/or added to _element_defaults for the user to adjust, if desired, but here they are defined as constants in the __init__.

fclen = 0.5
radius = 0.075
self.segments.append(SegmentCircle((0, 0), radius))

Next, add the paths as Segment instances, which are drawn as lines. The flux capacitor will have three paths, all extending from the center dot:

self.segments.append(Segment([(0, 0), (0, -fclen*1.41)]))
self.segments.append(Segment([(0, 0), (fclen, fclen)]))
self.segments.append(Segment([(0, 0), (-fclen, fclen)]))

And at the end of each path is an open circle. Append three more SegmentCircle instances. By specifying fill=None the SegmentCircle will always remain unfilled regardless of any fill arguments provided to Drawing or FluxCapacitor.

self.segments.append(SegmentCircle((0, -fclen*1.41), 0.2, fill=None))
self.segments.append(SegmentCircle((fclen, fclen), 0.2, fill=None))
self.segments.append(SegmentCircle((-fclen, fclen), 0.2, fill=None))

Finally, we need to define anchor points so that other elements can be connected to the right places. Here, they’re called p1, p2, and p3 for lack of better names (what do you call the inputs to a flux capacitor?) Add these to the self.anchors dictionary.

self.anchors['p1'] = (-fclen, fclen)
self.anchors['p2'] = (fclen, fclen)
self.anchors['p3'] = (0, -fclen*1.41)

Here’s the Flux Capacitor class all in one:

class FluxCapacitor(elm.Element):
    def  __init__ (self, **kwargs):
        super(). __init__ (**kwargs)
        radius = 0.075
        fclen = 0.5
        self.segments.append(SegmentCircle((0, 0), radius))
        self.segments.append(Segment([(0, 0), (0, -fclen*1.41)]))
        self.segments.append(Segment([(0, 0), (fclen, fclen)]))
        self.segments.append(Segment([(0, 0), (-fclen, fclen)]))
        self.segments.append(SegmentCircle((0, -fclen*1.41), 0.2, fill=None))
        self.segments.append(SegmentCircle((fclen, fclen), 0.2, fill=None))
        self.segments.append(SegmentCircle((-fclen, fclen), 0.2, fill=None))
        self.anchors['p1'] = (-fclen, fclen)
        self.anchors['p2'] = (fclen, fclen)
        self.anchors['p3'] = (0, -fclen*1.41)

Try it out:

FluxCapacitor()

![Image 3: ../_images/customizing_5_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/customizing_5_0.svg)

## Segment objects[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#segment-objects "Link to this heading")

After an element is added to a drawing, the [`schemdraw.segments.Segment`](https://schemdraw.readthedocs.io/en/stable/classes/segments.html#schemdraw.segments.Segment "schemdraw.segments.Segment") objects defining it are accessible in the segments attribute list of the Element. For even more control over customizing individual pieces of an element, the parameters of a Segment can be changed.

d += (n := logic.Nand())
n.segments[1].color = 'red'
n.segments[1].zorder = 5  # Put the bubble on top

![Image 4: ../_images/customizing_8_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/customizing_8_0.svg)

## Matplotlib axis[¶](https://schemdraw.readthedocs.io/en/stable/usage/customizing.html#matplotlib-axis "Link to this heading")

When using the Matplotlib backend (the default), a final customization option is to use the Matplotlib figure and add to it. A `schemdraw.Figure` is returned from the draw method, which contains fig and ax attributes holding the Matplotlib figure.

schemdraw.use('matplotlib')
d = schemdraw.Drawing()
d.add(elm.Resistor())
schemfig = d.draw()schemfig.ax.axvline(.5, color='purple', ls='--')schemfig.ax.axvline(2.5, color='orange', ls='-', lw=3);
display(schemfig)

![Image 5: ../_images/customizing_9_0.svg](https://schemdraw.readthedocs.io/en/stable/_images/customizing_9_0.svg)

## Change Log — https://schemdraw.readthedocs.io/en/stable/changes.html
v0.23 - 2026-05-29

> *   Added BitField register diagrams compatible with WaveDROM syntax
> 
> *   Fixed label alignment on flipped and/or reversed IC elements
> 
> *   SVG backend implements rounding of coordinates to n (default 3) significant figures
> 
> *   Prevent matplotlib window when show is False
> 
> *   Renamed AnalogNFet and AnalogPFet arrow parameter to source_arrow to prevent naming clash
> 
> *   Added ground anchors to OutletF.
> 
> *   Enhancements to TimingDiagram:
>     *   Implement variable-height signals using level parameter
> 
>     *   Added nodealign parameter to align nodes to clock instead of risetime
> 
>     *   Added fontsize parameter to each signal
> 
>     *   Added differential clock Q waveform type
> 
>     *   Added half-period bit b waveform type
> 
>     *   Define shading of periods
> 
>     *   Allow signal with no wave, for drawing data text only
> 
>     *   Improve alignment of edge text and arrows

v0.22 - 2025-11-30

> Enhancements:
> *   Added vacuum tube elements
> 
> *   Added box-style meters
> 
> *   Added parameter to remove contact circles from switches
> 
> *   Added Voltage label as an arc over an element
> 
> *   Added shift method to offset a 2-terminal element toward one end or the other
> 
> *   Updated tox and toy methods to work with diagonal placement
> 
> *   Updated Transformer to allow multi-phase connections
> 
> *   Option to draw core lines on Inductor and Inductor2, and defined NE, NW, SE, SW anchors for placing mutual inductance dots.
> 
> *   Elements can define label position hints for fine-tuned placement of labels on anchor positions
> 
> *   Added Drawing.hold() to create context manager that saves and restores the drawing state
> 
> 
> New Elements:
> *   VacuumTube
> 
> *   Triode
> 
> *   Tetrode
> 
> *   Pentode
> 
> *   DualVacuumTube
> 
> *   TubeDiode
> 
> *   BatteryDouble
> 
> *   MeterArrow
> 
> *   VoltageLabelArc
> 
> *   MeterAnalog
> 
> *   MeterDigital
> 
> *   Oscilloscope

v0.21 - 2025-07-27

> Enhancements:
> *   Improved documentation to make elements searchable
> 
> *   Fixed SVG namespaces when importing Fritzing files
> 
> *   Renamed DB9 connector to DE9, with DB9 as alias (see [https://news.sparkfun.com/14298](https://news.sparkfun.com/14298))
> 
> *   Absolute anchor positions (relative to drawing coordinates) may be accessed using index notation on the element (e.g. mybjt[‘base’])
> 
> *   Added gradient fill method
> 
> *   Support hyperlink labels in SVG output (thanks to masa300V)
> 
> 
> New Elements:
> *   Hemt
> 
> *   DiodeTVS
> 
> *   NpnSchottky
> 
> *   PnpSchottky
> 
> *   NpnPhoto
> 
> *   PnpPhoto
> 
> *   IgbtN
> 
> *   IgbtP
> 
> *   DA15
> 
> *   DC37
> 
> *   DD50

v0.20 - 2025-03-08

> Enhancements:
> *   Added transparent and dpi parameters to Drawing constructor, to be used when saving to a file from the context manager
> 
> *   Validate colors and linestyles when set instead of waiting for matplotlib to draw, or SVG to silently fail
> 
> *   Implemented head and foot parameters of wavedrom TimingDiagrams
> 
> *   Added box parameter to Josephson element
> 
> 
> Fixes:
> *   Gate anchor position on Pmos2
> 
> *   Updated Arrow docstring with correct arrowwidth and arrowlength parameters
> 
> *   Fixed Arc arrowheads post-transformation
> 
> *   Fixed CurrentLabel arrow offset
> 
> *   Fix user-supplied label rotation angles when going upside-down
> 
> *   Clear the figure when calling draw to prevent double-drawing
> 
> *   Fix arrow direction in timing diagrams
> 
> *   Adjust label position along Arcs

v0.19 - 2024-04-27

> Enhancements:
> *   Added scalex and scaley for asymmetric zooming/scaling of Elements
> 
> *   Added ElementImage for placing PNG and SVG images as an Element
> 
> *   Added pictorial elements
> 
> *   Load Fritzing Part files (breadboard view)
> 
> *   Added .pin and .side methods to Ic Element
> 
> *   Added mathfont parameter to drawing config method
> 
> 
> Fixes:
> *   Fixed tox and toy methods when the Elemnet defines a theta
> 
> *   Fixed vertical offset of labels below an Element
> 
> *   Fixed reversing of CurrentLabel.
> 
> *   Update Ic Element to respect pinspacing when size is also provided
> 
> *   SVG backend accepts color tuples (r, g, b) in the range 0-1, mirroring Matplotlib
> 
> *   Tighten bounding box around text elements (when using ziamath)

v0.18 - 2023-12-29

> Enhancements:
> *   Automatically increase size of flowchart boxes to fit the text
> 
> *   Added Container element to automatically draw a box around a group of elements
> 
> *   Internally track drawing state so that d.add or d += is no longer necessary when adding elements inside a context manager
> 
> *   Default element attributes may be set using Element.defaults dictionary. For example, to fill all Diodes, set elm.Diode.defaults[‘fill’] = True.
> 
> 
> New Elements:
> *   Lamp2
> 
> *   Terminal
> 
> 
> Other changes:
> *   BREAKING: Subclasses of ElementCompound must add Segments inside a setup method instead of in  __init__ . The inner_element and outer_element parameters of TwoPort now accept classes instead of instances of those classes.

v0.17 - 2023-06-03

> New Elements:
> *   Tristate inverter (credit: Jan Genoe)
> 
> *   NMos and PMos elements (credit: dtmaidenmueller)
> 
> *   AnalogNFet, AnalogPFet, AnalogBiasedFet
> 
> *   DataBusLine
> 
> *   CurrentMirror, VoltageMirror
> 
> *   Nullator, Norator, VMCMPair
> 
> *   Compound twoport elements (ElementTwoport base class):
>     *   TwoPort
> 
>     *   VoltageTransactor
> 
>     *   TransimpedanceTransactor
> 
>     *   CurrentTransactor
> 
>     *   TransadmittanceTransactor
> 
>     *   Nullor
> 
> 
> 
> Enhancements:
> *   Added arguments for length/width of CurrentLabel arrows (credit: Christian Seigel)
> 
> *   Added config option for setting whitespace margins
> 
> 
> Bug fixes:
> *   Fixed regression bug in logicparse where labels were not drawn on inputs/outputs
> 
> *   Fix timing diagrams when async times are longer than the wave
> 
> *   Fixed default style hierarchy on segments
> 
> *   Fixed CurrentLabel placement with transistor elements, now follows biasing current
> 
> *   Fixed CurrentLabel positioning for elements with no center anchor
> 
> 
> Other changes:
> *   Deprecated positional direction parameter to Element class.
> 
> *   Add nonglobal rotation mode attribute to SegmentText

v0.16 - 25-Mar-2023

> *   Added canvas parameter to Drawing and draw method, and deprecated backend parameter.
> 
> *   Removed elements argument from Drawing. Use Drawing.add_elements.
> 
> *   Added Drawing.set_anchor to define anchor points, useful for ElementDrawing instances.
> 
> *   Added shunt resistor symbol Rshunt
> 
> *   Fixed lead length of XOR gates to align with OR gates
> 
> *   Fixed greater and less than symbols in SVG backend
> 
> *   Fixed some anchor positions on flowchart symbols
> 
> *   Allow font parameter to be the path of a TTF file
> 
> *   Removed old deprecations
> 
> *   Replaced setup.py with setup.cfg

v0.15 - 20-Jun-2022

> *   Added DSP elements Circulator, Isolator, VGA
> 
> *   Added ZLabel element for right-angle impedance arrow labels
> 
> *   Changed DSP anchor names from ‘in’ to ‘input’ to avoid conflict with ‘in’ keyword
> 
> *   Fixed styles with nested ElementDrawing elements
> 
> *   Fixed zorder of filled elements in Matplotlib backend
> 
> *   Added mathfont parameter to labels for specifying different font on math labels
> 
> *   Added padx and pady parameters to Encircle elements
> 
> *   Moved SVG backend configuration to svgconfig object and deprecated ‘settextmode’.
> 
> *   Added ‘visible’ parameter to Segment objects

v0.14 - 09-Jan-2022

> *   Added context manager to Drawing class.
> 
> *   Added Wire element for quick 90-degree connections
> 
> *   Added Encircle, EncircleBox, and Annotate elements
> 
> *   Added Wheatstone, Rectifier, SparkGap elements
> 
> *   Added “2T” version of transistor elements for placement as as two-terminal elements
> 
> *   tox and toy methods automatically change drawing direction, removing need to specify right() and tox(), for example.
> 
> *   Added istart and iend anchors to 2-Terminal elements for defining inner start and end points before lead extensions
> 
> *   Added dot and idot methods to two-terminal elements
> 
> *   Added ‘-o’ and ‘-|’ arrow types to draw dot or endcap instead of arrow at the end of lines
> 
> *   Added leads parameter to OpAmp for adding lead extensions
> 
> *   Added lead parameter to Grounds, Vss, and Vdd
> 
> *   Added optional dx and dy parameters to to and at methods for quick fine-tuning of placement
> 
> *   Added optional length parameter to up, down, left, and right on two-terminal elements
> 
> *   Improved placement of CurrentLabel arrows
> 
> *   Fix default label position on Vss element
> 
> *   Fix positioning of switch contact bubbles
> 
> *   Fix text rotation in svg backend and path mode
> 
> *   The scale method now maintains the length of two-terminal elements

v0.13 - 19-Dec-2021

> *   Added Digital Timing Diagram elements
> 
> *   Added Table and Kmap elements
> 
> *   Added Arc2, Arc3, ArcN, ArcZ, ArcLoop elements, useful for state machine diagrams
> 
> *   Added drop method to Element class to specify where to leave the drawing position
> 
> *   Added move_from method to Drawing class to move relative to another element anchor
> 
> *   Added more anchors to all flowchart elements
> 
> *   Improved layout of flowchart elements. **May affect layout of some existing flowchart diagrams.**
> 
> *   Added SegmentBezier for creating elements with curves
> 
> *   Deprecated SegmentArrow in favor of Segment with arrow parameter

v0.12 - 05-Nov-2021

> *   Fixed Arrow and LineDot element placement when placed with anchor
> 
> *   Fixed copy/pickle of Element class
> 
> *   Fixed importing * from schemdraw.elements

v0.11 - 10-Jul-2021

> *   Fixed placing elements by anchor when anchors were defined using a tuple rather than Point
> 
> *   SVG backend adds option for SVG1.x format for better compatibility with SVG renderers
> 
> *   Restore compabitliiby with Python 3.7 via conditional import of typing_extensions.

v0.10 - 30-Apr-2021

> *   Added options to place labels inside Mixer elements
> 
> *   Fixed arrowhead overshoot
> 
> *   Fixed get_imagedata function
> 
> *   Update pip install to include optional dependencies
> 
> *   Added ziamath optional dependency for rendering math in SVG backend
> 
> *   Added LoopArrow as superclass of LoopCurrent, for placing a loop anywhere

v0.9.1 - 30-Jan-2021

> *   Fixed missing module in setup.py.

v0.9 - 30-Jan-2021

> *   Added optional SVG backend for drawing directly to an SVG image
> 
> *   Implemented method-chaining “fluent” interface for building elements
> 
> *   Added elements.style method for setting U.S. or European/IEC resistor style
> 
> *   Added parameter for drawing schematic on existing matplotlib axis
> 
> *   Added string parser for creating logic diagrams from expressions like “A or B”
> 
> *   Fixed zooming of arc segments
> 
> *   Added type annotations
> 
> *   Added Drawing.move method for moving cursor by dx and dy.
> 
> *   Drawing class implements += operator, so elements can be added by Drawing += Element()
> 
> *   Removed dependency on Numpy
> 
> *   Added Drawing.interactive` to allow element-by-element drawing with Matplotlib’s plt.ion().
> 
> *   Now requires Python 3.8+
> 
> *   New Elements:
>     *   CPE (Constant Phase Element)
> 
>     *   Varactor
> 
>     *   FuseIEEE
> 
>     *   FuseIEC
> 
>     *   SwitchRotary
> 
>     *   SwitchReed
> 
>     *   Jack
> 
>     *   Plug
> 
>     *   Ic555
> 
>     *   IcDIP
> 
>     *   SevenSegment
> 
>     *   Outlet Elements
> 
> 
> *   Deprecations:
>     *   Element.add_label is deprecated (use Element.label)
> 
>     *   Drawing.loopI is deprecated (add a LoopCurrent element)
> 
>     *   Drawing.labelI is deprecated (add a CurrentLabel element)
> 
>     *   Drawing.labelI_inline is deprecated (add a CurrentLabelInline element)

v0.8 - 15-Aug-2020

> *   Changed Header anchors to pinN for consistency with Ic.
> 
> *   Improved label placement with respect to anchor positions.
> 
> *   Prevent duplicate figures from showing in Jupyter Element representation
> 
> *   Improvements for headless server operation to prevent popup window
> 
> *   Added some undocumented features to documentation
> 
> *   Added Drawing.get_imagedata function for returning raw image bytes
> 
> *   Fixed pip installation issue with module capitalization. Must import lowercase schemdraw.

v0.7.1 - 26-Jun-2020

> *   Bug fix: restore usage outside of Jupyter, so that Matplotlib window is shown when calling Drawing.draw().

v0.7 - 21-Jun-2020

> *   Dropped support for Python 2. Now requires 3.7+.
> 
> *   Elements are now subclasses of Element. Previous (dict) element names are translated into new class names. Any user-defined elements will need to be converted to classes. The group_elements function is replaced with ElementDrawing class.
> 
> *   Allow fontsize or size keyword arguments interchangeably in Drawing and add_label
> 
> *   Updated flow.Decision to use keyword arguments for labeling decision branches
> 
> *   The Ic element label offset parameter changed from lblofst to lofst to avoid conflict with the main element label.
> 
> *   Direct access to Drawing.fig and Drawing.ax are no longer available. Instead, Drawing.draw() returns a schemdraw.Figure instance with fig and ax attributes.
> 
> *   Implemented Jupyter representation functions for both Drawing and Element classes.
> 
> *   New Elements:
>     *   Coax
> 
>     *   Triax
> 
>     *   SwitchDpst
> 
>     *   SwitchDpdt
> 
>     *   Relay
> 
>     *   Optocoupler
> 
>     *   Arrow
> 
>     *   LineDot
> 
>     *   Breaker
> 
>     *   OrthoLines
> 
>     *   RightLines
> 
>     *   BusConnect
> 
>     *   BusLine
> 
>     *   Tag
> 
>     *   Photoresistor
> 
>     *   PhotoresistorBox
> 
>     *   Thermistor
> 
>     *   DiodeShockley
> 
>     *   PotBox
> 
>     *   RBoxVar
> 
>     *   Solar
> 
>     *   Neon
> 
>     *   SourceSquare
> 
>     *   AntennaLoop
> 
>     *   AntennaLoop2
> 
>     *   AudioJack
> 
>     *   Tgate
> 
>     *   Schmitt
> 
>     *   SchmittNot
> 
>     *   SchmittAnd
> 
>     *   SchmittNand

v0.6.0, 11-Feb-2020

> *   Refactored internals to allow more control over individual components of drawing. Should have no effect unless the user is accessing internal attributes of the Element object. This also adds the segments list to the Element object, which allows finer control over individual bits of the drawing.
> 
> *   Updated add_label so that “top” labels should always appear on top, regardless of flip/reverse
> 
> *   Swapped the direction of current sources, so that a current source with direction “up” has the arrow pointing up.
> 
> *   Added “zorder” parameter in the element definition dictionary and add method
> 
> *   Added elements.ic and elements.multiplexer functions as replacements to blackbox and mux. These include more functionality such as adjusting indiviudal pin rotation, color, and inverter bubbles.
> 
> *   Labels can be placed relative to an anchor position using the add_label method. This could be useful, for example, in labeling pin numbers on a logic gate or opamp.
> 
> *   Added new anchors to OPAMPs for power supply and offset nulls.
> 
> *   New Elements:
>     *   MIC
> 
>     *   MOTOR
> 
> 
> *   Documentation:
>     *   Upgraded documentation to Sphinx and moved to readthedocs.org at [https://schemdraw.readthedocs.io/en/latest/](https://schemdraw.readthedocs.io/en/latest/).
> 
>     *   Changed preferred import to import SchemDraw.elements as elm. Apparently some people still use import * with pylab; this suggestion will help avoid conflicts.

v0.5.0, 21-Jul-2019
*   Added flowcharting symbol methods to SchemDraw.flow module

*   Added signal processing symbols to SchemDraw.dsp module

*   Implemented fill parameter on Drawing.add to fill shapes and closed paths with a solid color

*   New elements:
    *   Fuse

    *   CapacitorVar,

    *   DiodeTunnel

    *   Jfet

    *   Diac

    *   Triac

    *   SCR

v0.4.0, 03-Nov-2018
*   Fixed drawing of NOT and related gates to property extend the path

*   Fixed arrow translation when grouping elements

*   Fixed sidelabels and plabels of blackbox when empty

*   Fixed arc drawing due to change in Matplotlib 2.2 on asymmetric partial arcs

v0.3.0, 03-Jul-2017
*   Added function for drawing multiplexers/demultiplexers

*   Updates to labelI() method to allow reversing arrow and changing length

*   Add CSS to documentation

*   New elements:
    *   PHOTODIODE

    *   NFET4

    *   PFET4

    *   VSS

    *   VDD

v0.2.2, 06-Mar-2016
*   Documentation updates

*   New elements:
    *   Transformer

    *   Josephson Junction (JJ)

v0.2.1, 03-May-2015
*   Fixed anchor names when element overwrites base anchor, such as BJT_PNP.

*   Added showplot keyword to draw() for non-interactive mode.

*   Added 2-collector BJT.

*   Documentation: added gallery of schematics.

v0.2.0, 29-Apr-2015
*   Added default line width argument to drawing() class. Default width is now 1.5.

*   Converted documentation to use all vector-based images

*   Added XKCD-mode example

*   New elements:
    *   BATTERY

    *   BAT_CELL

    *   SPEAKER

    *   BUTTON

    *   BUTTON_NC

    *   XTAL

    *   MEMRISTOR,

    *   SCHOTTKY

    *   ZENER

    *   LED2

v0.1.4, 30-Sep-2014
*   Add function to group several elements into one

*   Add blackbox() function to generate box elements with arbitrary inputs

*   Allow element definition to specify label alignment

*   Added linestyle to element kwargs and definition

*   New elements:
    *   LED

    *   OPAMP_NOSIGN

    *   GAP_LABEL

    *   ELLIPSIS

v0.1.3, 21-Sep-2014
*   Added logic gate elements

*   Added transparent and dpi options to save() function

*   Fixed issues with zooming and rotating elements with arcs

*   LaTeX typesetting uses sans-serif, regular fonts for consistency

v0.1.0, 25-Aug-2014
*   Initial Release

## Development — https://schemdraw.readthedocs.io/en/stable/contributing.html
Code contributions to schemdraw are welcome, especially with:

*   New circuit elements

*   Building non-electrical component libraries (for example, process flow diagrams would be a great addition)

*   Adding examples to the documentation gallery

Report bugs and feature requests on the [Issue Tracker](https://github.com/cdelker/schemdraw/issues). Please include code for an example schematic drawing affected by the bug.

For simple bug fixes, if you’re comfortable working a fix and submitting a pull request (PR), please fork the [Source Code](https://github.com/cdelker/schemdraw) and issue the (PR). Simple fixes are typically those affecting a few lines in one source file.

For more involved bug fixes, or adding new features and new elements, please open an issue in the [Issue Tracker](https://github.com/cdelker/schemdraw/issues). before submitting a PR. This allows discussion on the best possible solution.

Make sure to include any new elements in an appropriate location in the test Jupyter notebooks and in the documentation.

## Guidelines[¶](https://schemdraw.readthedocs.io/en/stable/contributing.html#guidelines "Link to this heading")

*   All contributions will be included under schemdraw’s MIT license.

*   Schemdraw generally follows PEP 8 code conventions. Please match code style in PRs to the schemdraw style. PRs with superfluous formatting changes, especially where it is difficult to separate the functional from formatting differences, will not be accepted.

*   Code, documentation, or issues generated by an LLM, chatbot, or other code generation bot will not be accepted at this time.

## Citing Schemdraw[¶](https://schemdraw.readthedocs.io/en/stable/contributing.html#citing-schemdraw "Link to this heading")

Are you using schemdraw in digital or printed publication and want to show it off? Great! Share your work by adding an item in the github [Discussion](https://github.com/cdelker/schemdraw/discussions) section. Once enough examples are collected, links may be added in the documentation.

You do not need to cite schemdraw in your publication unless the publication directly discusses use of schemdraw as a schematic drawing tool. If you’d like to cite, one way is to refer to the documentation PDF. Using APA style:

Or a bibtex entry:
