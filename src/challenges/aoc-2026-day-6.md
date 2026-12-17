---
date: 2026-12-06
status: in-progress
subtitle: "Advent of Code 2026 Day 6"
layout: altpage.njk
permalink: /aoc-2026-day-6/
challenge: aoc-2026
entry: 6
---

{% include 'challengenav.njk' %}

### Day 6: Obscured Airfield

[Link to Day 6](https://adventofcode.com/2026/day/6)

#### Problem One

*Santa's Elves have undertaken the task of installing a new airfield lighting system, consisting of a grid of more than a thousand lights. The lights arrive in a tangled mess, and are connected to each other by wires. There is a manual which describes which lights are connected to other lights. The manual is in the following format:*

```plaintext
7-8
6-9,8
1-4,6
5-7,6,2
9-2,4
3-1
8-3
```

*The number to the left of the hyphen is the light's ID. Note: not all IDs may be listed in the input. The numbers to the right of the hyphen are a list of the IDs of the lights that the light is connected to. When looking at it on a papermap, a light can be connected to another to the right, left, top, or bottom, but not diagonally.*

*Based on your input, **what is the ID in the light which is exactly in the middle of the grid?***

##### Solution

1. Initiate an empty object, map, or dictionary to represent the grid. This solution makes use of repeated loops and look-ups. Looking up a value by key is a function of O(1) complexity for an object, while searching for the desired value to return *another* value has a complexity of O(n).
2. For each item in your input:
    - Perform a "split" function using the hyphen ("-") as your delimiter. This will turn the string into an array/list, splitting it into two strings before and after the hyphen. 
    - Take the first string (index 0) and assign that as the light ID. 
    - Split the second string (index 1) using a comma as a delimiter (",") and assign the list/array as "neighbors". 
    - Check if the light ID has been assigned as a key in the grid:
        - If not, assign it as a key with it's value being an empty list.
    - For each item in the "neighbors" list/array:
        - Check if the neighbor ID has been assigned as a key in the grid.
            - If not assign it as a key in the grid, with its value being a list, and the light ID (NOT the neighbor ID) as the only item in the list
            - If it is a key in the grid, check if the light ID is in its list of neighbors:
                - If not, append the light ID to the list of the neighbor's neighbors.
        - Check if the neighbor ID is the list of the light's neighbors:
            - If not, append it to the light's list of neighbors.
3. At this point, you should have an object of key-value pairs, where the key is the light ID for each light in the grid, and the value is a list of each of that light's neighbors.
4. Create a list of IDs/keys called "corners" limited to the lights with only 2 neighbors
5. Create a list of IDs/keys called "sides" limited to the lights with 3 (no more, no less) neighbors
6. Initiate values for the following: 
    - lines, which is where you are going to sort every line in the grid (list/array)
    - currentLine, which is going to be the list you are currently working on (list/array)
    - prevLine, which is going to be the list you worked on last (list/array)
    - pastLine, which is going to be the list you worked on before last (list/array)
    - prev, which is going to be the *light* you previously worked on
7. Set "current" as any arbitrary member of the "corners" list/array
8. Set "currentNeighbors" as the lookup value for the key of your current value in the object/dictionary grid
9. Set "next" as either of the neighbors in currentNeighbors
10. Take the square root of the length of the grid, and set it as an integer. Create this as your "sidelength" value.
11. Set a "flag" as True
12. Start a while loop, while your flag is true.
    - Append "current" to your current line
    - Check to see if your current line's length is equal to the sidelength value you figured. If so:
        - Change the flag's value to false
    - Set prev equal to current
    - Set current equal to next
    - Set currentNeighbors as the lookup value for the key of your current value in the object/dictionary grid
    - Determine which neighbor in current neighbor is "next" by determining which one meets the following criteria:
        - Is either a "side" or a "corner"
        - Is not "prev"
13. Set flag as True
14. Set "innerFlag" as False
15. Start another "while flag" loop:
    - Append the current line to "lines"
    - Check if the length of lines equals the sidelength
        - if so, set flag as false and break out of the loop without completing it
    - Set an iterator, i, equal to 0
    - Set pastLine as prevLine
    - Set prevLine as currentLine
    - Set currentLine as an empty list
    - set innerFlag as true
    - Start a while innerFlag loop:
        - Set a variable for the "previous neighbor" on the prevLine index i
        - Set a variable for that neighbor's neighbors
        - Find current by finding the previous neighbor's neighbor that meets the following criteria:
            - not in pastLine
            - not in prevLine
        - Append current to currentLine
        - Iterate i by 1
        - Check if i equals sidelength
            - If so, set innerFlag as false
16. Set a midpoint (m) integer variable by taking the sidelength minus 1, then dividing 2. 
17. Find the line in lines at index m.
18. Then find the light at the line from step 17 at index m. Return its ID. 

**NOTE**: I don't know when or if I will have a JavaScript solution to this. It was giving me fits for more than a week, so I switched to Python which was much less painful. For now, I'm leaving it and moving on so I can have a semblance of a chance to get this whole thing finished before Christmas. 

```python
lightgrid = dict()

for item in inp:
  x = item.split("-")
  lightid = x[0]
  neighbors = x[1].split(",")
  if lightid not in lightgrid:
    lightgrid[lightid] = list()
  for neighbor in neighbors:
    if neighbor not in lightgrid:
      lightgrid[neighbor] = [lightid]
    elif lightid not in lightgrid[neighbor]:
      lightgrid[neighbor].append(lightid)
    if neighbor not in lightgrid[lightid]:
      lightgrid[lightid].append(neighbor)

corners = [k for k, v in lightgrid.items() if len(v) == 2]
sides = [k for k, v in lightgrid.items() if len(v) == 3]

lines = list()
currentLine = list()
prevLine = list()
pastLine = list()

prev = str()
current = corners[0]
currentNeighbors = lightgrid[current]
next = currentNeighbors[0]
sidelength = int(math.sqrt(len(lightgrid.keys())))
flag = True

while flag:
  currentLine.append(current)
  if len(currentLine) == sidelength:
    flag = False
  prev = copy.copy(current)
  current = copy.copy(next)
  currentNeighbors = lightgrid[current]
  for neighbor in currentNeighbors:
    if neighbor in sides or neighbor in corners:
      if neighbor != prev:
        next = neighbor


flag = True
innerFlag = False

while flag:
  lines.append(currentLine)
  if len(lines) == sidelength:
    flag = False
    break
  i = 0
  pastLine = copy.copy(prevLine)
  prevLine = copy.copy(currentLine)
  currentLine = list()
  innerFlag = True
  while innerFlag:
    prevNeighbor = prevLine[i]
    prevNeighbors = lightgrid[prevNeighbor]
    current = [n for n in prevNeighbors if n not in pastLine and n not in prevLine][0]
    currentLine.append(current) 
    i = i + 1
    if i == sidelength:
      innerFlag = False

m = int((sidelength - 1)/2)
print(lines[m][m])
```

#### Part Two

*We must figure out the correct orientation of the grid. In order to get this correct, we must put the following lights in the correct coordinates:*

- *Light 1 goes at (47,30)*
- *Light 2 goes at (29, 59)*
- *Light 3 goes at (56, 35)*

*Based on this, what are the correct coordinates for light 2026?*

#### Solution

This is a tricky one to do *completely* programmatically because it involves finding a linear transformation. Mathematically, that means finding the change in the lights' coordinates from where we originally placed them to now. The trick is to find *what* transformation applies. 

A linear transformation is a concept in linear algebra in which a vector is *transformed* by being multiplied by a scalar and/or having a constant added. These operations (the *same* operations) would apply to each value in the vector. 

I didn't want to do math that complex. 

Instead I decided to solve the transformations I already had, because in part one I'd already created a grid system for the lights. 

1. I created a new empty dictionary called "lightcoords"
2. I created a nested list storing the new coordinates of lights 1, 2, and 3
3. I assigned the variable lid (for light ID) as 1
4. Looped through each of the new coordinates:
    - Stringified the light id (lidstr)
    - set i (for the index) as lid - 1
    - set the current iteration as newcoords index i
    - created variables for the new coordinates, newX and newY
    - created a two-point list of the old coordinates using a list comprehension
    - created a dictionary with "x" and "y" values for the new coordinates and an "oldPos" value for the old position
    - iteration "lid"
5. Printed all three lightcoords objects

```python
lightcoords = {}

newcoords = [[47,30],[29,59],[56,35]]
lid = 1

for coord in newcoords:
  lidstr = str(lid)
  i = lid - 1
  nc = newcoords[i]
  newX = nc[0]
  newY = nc[1]
  oc = [[j, e.index(lidstr)] for j, e in enumerate(lines) if lidstr in e][0]
  lightcoords[lidstr] = {
    "x": newX,
    "y": newY,
    "oldPos": oc
  }
  lid += 1

print(lightcoords['1'])
print(lightcoords['2'])
print(lightcoords['3'])
```

Here was my output:

```plaintext
{'x': 47, 'y': 30, 'oldPos': [27, 36]}
{'x': 29, 'y': 59, 'oldPos': [9, 7]}
{'x': 56, 'y': 35, 'oldPos': [36, 31]}
```

Now I needed to figure out how old mapped to new:

| Old X | New X | Transformation | Old Y | New Y | Transformation |
|:-----:|:-----:|:--------------:|:-----:|:-----:|:--------------:|
| 27    | 47    | +20            | 36    | 30    | ~~-6~~         |
| 9     | 29    | +20            | 7     | 59    | ?????          |
| 36    | 56    | +20            | 31    | 35    | ×(-1)+66       |

It took me a minute to figure out that a scalar applied (-1) as well as a constant (66) to the y-transformation. Another way to look at it: y~1~ + y~2~ = 66. 

The next step was the find the former coordinates for the light with the ID "2026", which was easy with Python:

```python
target = "2026"
target_oc = [[h, e.index(target)] for h, e in enumerate(lines) if target in e][0]
print(target_oc)
```

This gave me an output of `[17, 14]`. 

Running these same transformations:

17 + 20 = 37

14 × -1 = -14 + 66 = 52

The coordinates, then, are (37, 52).

{% include 'challengenav.njk' %}