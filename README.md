# Hirst Painting - Dots Art Generator

A Python turtle graphics project that generates colorful dot-based art inspired by Damien Hirst's spot paintings. Creates beautiful random dot patterns with various colors.

## Features

- **Random Color Generation**: Uses RGB color values for variety
- **Dot Grid Pattern**: Creates organized dot patterns with calculated spacing
- **Turtle Graphics**: Uses Python's turtle module for drawing
- **Customizable Colors**: Easily modify color palette
- **Scalable Design**: Change dot size and spacing easily
- **Artistic Output**: Beautiful visual output
- **Educational**: Learn about turtle graphics and algorithmic art

## How to Use

1. **Run the script**: `python main.py`

2. **Watch the animation**: Dots are drawn automatically

3. **Close window**: Click the window to close

## File Structure

```
hirst-painting/
└── main.py              # Main art generator
```

## Requirements

- Python 3.x (turtle is included with Python)

## Installation

No additional packages needed! Turtle graphics comes with Python.

## The Code

```python
import turtle as turtle_module
import random

# Set color mode to RGB (0-255)
turtle_module.colormode(255)

# Create turtle object
tim = turtle_module.Turtle()
tim.speed("fastest")
tim.penup()
tim.hideturtle()

# Color palette (RGB tuples)
color_list = [
    (202, 164, 109), (238, 240, 245), (150, 75, 49),
    (223, 201, 135), (52, 93, 124), (172, 154, 40),
    # ... more colors
]

# Position turtle at starting point
tim.setheading(225)  # Point toward bottom-left
tim.forward(300)      # Move to starting corner
tim.setheading(0)     # Point east

# Draw 100 dots
number_of_dots = 100
for dot_count in range(1, number_of_dots + 1):
    # Draw a dot
    tim.dot(20, random.choice(color_list))
    
    # Move forward
    tim.forward(50)
    
    # Start new row every 10 dots
    if dot_count % 10 == 0:
        tim.setheading(90)      # Point north
        tim.forward(50)         # Move up
        tim.setheading(180)     # Point west
        tim.forward(500)        # Move to left edge
        tim.setheading(0)       # Point east again
```

## Color Palette

The project uses a palette of colors from actual Damien Hirst paintings:

```python
color_list = [
    (202, 164, 109),  # Tan
    (238, 240, 245),  # White
    (150, 75, 49),    # Brown
    (223, 201, 135),  # Beige
    (52, 93, 124),    # Navy
    (172, 154, 40),   # Gold
    (140, 30, 19),    # Dark Red
    (133, 163, 185),  # Light Blue
    (198, 91, 71),    # Rust
    (46, 122, 86),    # Dark Green
    # ... add more as desired
]
```

## Customization

### Change Dot Size

```python
tim.dot(30, random.choice(color_list))  # Larger dots (default is 20)
```

### Change Spacing

```python
tim.forward(75)  # More space between dots (default is 50)
```

### Change Number of Dots

```python
number_of_dots = 200  # More dots (default is 100)
```

### Change Grid Dimensions

```python
# Instead of 10x10, make 5x20
if dot_count % 5 == 0:
    tim.setheading(90)
    tim.forward(50)
    tim.setheading(180)
    tim.forward(250)  # Adjust based on dot count
    tim.setheading(0)
```

### Modify Colors

```python
color_list = [
    (255, 0, 0),    # Red
    (0, 255, 0),    # Green
    (0, 0, 255),    # Blue
    (255, 255, 0),  # Yellow
]
```

## Turtle Graphics Basics

### Turtle Setup

```python
import turtle

# Create turtle
my_turtle = turtle.Turtle()
my_turtle.speed(5)  # 1-10, 0=fastest

# Hide turtle pointer
my_turtle.hideturtle()

# Lift pen (don't draw)
my_turtle.penup()

# Put pen down (draw)
my_turtle.pendown()
```

### Movement

```python
# Move forward/backward
turtle.forward(100)
turtle.backward(50)
turtle.goto(x, y)

# Rotation
turtle.setheading(0)    # Point east
turtle.right(90)        # Turn right
turtle.left(45)         # Turn left
```

### Drawing

```python
# Pen control
turtle.pensize(5)
turtle.pencolor('red')
turtle.dot(30, 'blue')

# Shapes
turtle.circle(50)
turtle.stamp()  # Stamp current turtle shape
```

## Color Mode

```python
# RGB mode (0-255 scale)
turtle_module.colormode(255)
turtle.pencolor(255, 0, 0)  # Red
turtle.fillcolor(0, 255, 0)  # Green

# Or use color names
turtle.pencolor('red')
turtle.fillcolor('blue')
```

## Turtle Attributes

```python
turtle.speed("fastest")  # Speed: 1-10, "fastest", "fast", "slow"
turtle.shape("turtle")   # Shape: "turtle", "square", "circle", "dot"
turtle.xcor()            # X coordinate
turtle.ycor()            # Y coordinate
turtle.heading()         # Current heading (0-360)
turtle.distance(x, y)    # Distance to point
```

## Creating Better Art

### Pattern Variations

```python
# Spiral pattern
for i in range(100):
    tim.forward(i)
    tim.right(145)
    tim.dot(5, random.choice(color_list))

# Wave pattern
for x in range(-300, 300, 30):
    y = 100 * math.sin(x / 100)
    tim.goto(x, y)
    tim.dot(15, random.choice(color_list))

# Sunburst pattern
for angle in range(0, 360, 10):
    tim.setheading(angle)
    tim.forward(150)
    tim.dot(20, random.choice(color_list))
    tim.backward(150)
```

### Interactive Art

```python
# Click to add dots
def add_dot(x, y):
    tim.goto(x, y)
    tim.dot(20, random.choice(color_list))

screen = turtle.Screen()
screen.onclick(add_dot)
screen.listen()
```

## Saving Your Art

```python
# Save as PostScript file
ts = turtle.getscreen().getcanvas()
ts.postscript(file="art.eps")

# Screenshot (requires additional libraries)
import tkinter
tkinter.Tk().withdraw()
tkinter.messagebox.showinfo('Save', 'Click Save in window')
```

## About Damien Hirst

Damien Hirst is a British contemporary artist famous for:

- Spot paintings (thousands of colored spots in grids)
- The Physical Impossibility of Death in the Mind of Someone Living
- Butterfly paintings and religious artworks
- Pioneering Young British Artists (YBAs)

This project recreates his signature dot pattern style!

## Educational Value

This project teaches:

- Turtle graphics fundamentals
- Loops and iteration
- Color theory (RGB)
- Algorithmic art generation
- Screen coordinates
- Function decomposition

## Extensions

1. **Add interactivity**: Click to draw dots
2. **Animate**: Smooth animations between positions
3. **Save output**: Export as image
4. **Variations**: Different patterns and shapes
5. **User input**: Let user customize colors
6. **Fractals**: Create fractal patterns

## Troubleshooting

**Turtle window closes immediately?**

- Add `turtle.done()` at the end to keep window open

**Colors not showing correctly?**

- Make sure `colormode(255)` is called first
- Check RGB values are 0-255

**Drawing is too slow?**

- Use `turtle.speed("fastest")`
- Use `turtle.update()` less frequently

## Resources

- Python Turtle Docs: <https://docs.python.org/3/library/turtle.html>
- Damien Hirst: <https://www.damienhirst.com/>
- Turtle Graphics Tutorial: <https://realpython.com/python-turtle-module/>

## Fun Facts

- Hirst's spot paintings can have thousands of dots
- Each spot is hand-painted for authentic artwork
- His most famous painting sold for over $12 million
- The spot pattern is his signature style

Create your own masterpiece! 🎨
