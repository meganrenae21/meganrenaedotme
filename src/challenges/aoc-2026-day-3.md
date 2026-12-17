---
date: 2026-12-03
status: complete
subtitle: "Foggy Forest"
layout: altpage.njk
permalink: /aoc-2026-day-3/
challenge: aoc-2026
entry: 3
---

{% include 'challengenav.njk' %}

### Day 3: Foggy Forest

[Link to Day 3](https://adventofcode.com/2026/day/3){.external-link}

#### Problem One

*Given a grid of spaces that can either contain a plot of ground (marked with a dot ".") or a tree (marked with a hash "#"), find how many **perfect** squares are formed by four trees at all four corners of the square. The sides must all have equal the number of spaces between adjacent corners; for example:*

```plaintext
# . . . #
. . . . .
. . . . .
. . . . .
# . . . #
```

*The above is a square with four trees in the corners because there are three spaces between each tree in the corner and their adjacent tree in the next corner.* 

##### Solution

1. Create a list of lists or tuples (or an array of arrays), marking the x,y coordinates of each tree in the grid.
2. Iterate through each tree (x~1~, y~1~):
    - Within that iteration, fetch each tree (x~2~, y~2~) where x~2~ > x~1~ and y~2~ = y~1~. 
    - For each of these (x~2~, y~2~):
        + Set d = x~2~ - x~1~
        + Check if a tree exists at (x~1~, y~1~ + d). If not, continue. If it does exist:
            * Check if a tree exists at (x~2~, y~1~ + d). If not, continue. If so:
                * Add a tree to your total count of trees, and continue.
3. Total up the count of trees. 

```javascript
const input = document.querySelector("pre").innerText.split("\n") // the test input is always provided
// in a <pre> element for AoC. Today I have extracted that into an array of strings. 

function countSquares(input) {
    for (let i = 0; i < input.length; i++) {
        let row = input[i]
        let ycoord = i + 1
        for (let j = 0; j < row.length; j++) {
            let xcoord = j + 1
            let space = row.charAt(j)
            if (space === "#") {
                trees.push([xcoord, ycoord])
            }
        }
    }

    treegrid = new Set(
        trees.map(t => `${t[0]},${t[1]}`)
    ) // I want to use a set so we can perform look-ups that are O(1). 
    // Inputs can get quite large. Our first loop is O(n) in complexity.

    let count = 0

    trees.forEach(function(tree) {
        let x1 = tree[0]
        let y1 = tree[1]
        let siblings = trees.filter(function(t){
            return t[0] > x1 && t[1] === y1
        })
        siblings.forEach(function(sibling){
            let x2 = sibling[0]
            let d = x2 - x1
            let y2 = y1 + d
            if (treegrid.has(`${x1},${y2}`) && treegrid.has(`${x2},${y2}`)) {
                // these are the look-ups I was talking about. 
                count += 1
            }
        })
    }) 
    return count
}
```

```python
# The python code is very similar to the javascript.
# The main difference is that I only stored the trees in a set to the begin, never a list.
def countSquares(input):
    for i in range(len(input)):
        row = input[i]
        ycoord = i + 1
        for j in range(len(row)):
            xcoord = j + 1
            space = row[j]
            if space == "#":
            trees.add((xcoord, ycoord))

    count = list()

    for tree in trees:
        x1 = tree[0]
        y1 = tree[1]
        siblings = {t for t in trees if t[0] > x1 and t[1] == y1}
        for sib in siblings:
            x2 = sib[0]
            d = x2 - x1
            y2 = y1 + d
            if (x1,y2) in trees and (x2,y2) in trees:
                count.append("square")

    squares = count.count("square")

    return squares
```

#### Problem Two

*Now, we're still counting "squares", but they can be "rotated". In other words, while this still counts as a square:*

```plaintext
#...#
.....
.....
.....
#...#
```

*The following **also** counts as a square:*

```plaintext
.#...
....#
.....
#....
...#.
```

##### Solution

The solution is the same as above, except for how we find the squares. 


1. We're going to start with an array or list of all trees (t) by their (x,y) coordinates. Iterate through the list:
    - Filter a nested list of partner (p) trees with the following conditions:
        + x~p~ > x~t~
        + y~p~ >= y~t~
    - For each p:
        + let dx = x~p~ - x~t~
        + let dy = y~p~ - y~t~
        + (*d* stands for *delta* or the *change* in the value from one point to the next. This is how we find our third and forth points in the square, if they exist.)
        + The way we are finding our squares, we are traversing clockwise, starting with the topmost tree (t), moving to the left and downward to p, then down and to the right where we will try to find (x~3~,y~3~). 
            * let x~3~ = x~2~ - dy
            * let y~3~ = y~2~ + dx
        + Then we move up and back to the right to find where the final tree in the square should be, (x~4~,y~4~):
            * let x~4~ = x~3~ - dx
            * let y~4~ = y~3~ - dy
        + If trees exist at both (x~3~,y~3~) and (x~4~,y~4~), then we have a square. Add it to the count.
2. After you have finished traversing, count up all the squres. 

```javascript
function rotatedTrees(input){
    let trees = []

    for (let i = 0; i < input.length; i++) {
        let row = input[i]
        let ycoord = i + 1
        for (let j = 0; j < row.length; j++) {
            let xcoord = j + 1
            let space = row.charAt(j)
            if (space === "#") {
            trees.push([xcoord, ycoord])
            }
        }
    }

    treegrid = new Set(
        trees.map(t => `${t[0]},${t[1]}`)
    )

    let count = 0

    trees.forEach(function(tree) {
        let x1 = tree[0]
        let y1 = tree[1]
        let partners = trees.filter(t =>
            t[0] > x1 && t[1] >= y1
        )
    partners.forEach(function(t){
        let x2 = t[0]
        let y2 = t[1]
        let dx = x2 - x1
        let dy = y2 - y1
        let x3 = x2 - dy
        let y3 = y2 + dx
        let x4 = x3 - dx
        let y4 = y3 - dy
        if (treegrid.has(`${x3},${y3}`) && treegrid.has(`${x4},${y4}`)) {
            count += 1
            }
        })
    }) 
}
```

```python
def rotatedTrees(input):
    trees = set()

    for i in range(len(input)):
        row = input[i]
        ycoord = i + 1
        for j in range(len(row)):
            xcoord = j + 1
            space = row[j]
            if space == "#":
            trees.add((xcoord, ycoord))

    count = list()

    for tree in trees:
        x1 = tree[0]
        y1 = tree[1]
        partners = {p for p in trees if p[0] > x1 and p[1] >= y1 }
        for p in partners:
            x2 = p[0]
            y2 = p[1]
            dx = x2 - x1
            dy = y2 - y1
            x3 = x2 - dy
            y3 = y2 + dx
            x4 = x3 - dx
            y4 = y3 - dy
            if (x3,y3) in trees and (x4,y4) in trees:
                count.append("square")
        
    squares = count.count("square")
    print(squares)
```

{% include 'challengenav.njk' %}