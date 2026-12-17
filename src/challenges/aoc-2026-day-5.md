---
date: 2026-12-05
status: complete
subtitle: "Rhythmic Factory"
layout: altpage.njk
permalink: /aoc-2026-day-5/
challenge: aoc-2026
entry: 5
---

{% include 'challengenav.njk' %}

### Day 5: Rhythmic Factory

[Link to Day 5](https://adventofcode.com/2026/day/5){.external-link}

#### Problem One

*A fancy microwave's screen initially output's 0. But when you press the following button's, something happens (where `A` and `B` are numbers):*

- *`[A]`: appends `A` to the output. If the value was `0`, it is replaced with `A` instead. Example:* 
    + *If the screen says 0:*
        * *`[3]` would result in the screen displaying `3`. Pressing `[3]` again would result in the screen displaying `33`.*
- *`[*A]`: multiplies current output by `A`.*
- *`[/A]`: divides current output by `A`, rounded down. Example:*
    + *If the output is `30`, an input of `[/4]` would result in an output of `7`.*
- *`[A->B]`: changes all occurrences of `A` in the current output to `B`.*
    + *Input of `[1->2]` would change a current output of `101` to `202`.*
- *`[oct]`: changes the current output to its **octal** (base-8) form.* 
    + *Note: I created a [base-10 to base-N calculator](https://codepen.io/megan-durham/pen/raxaZrE?editors=0110){.external-link} in CodePen a couple of years back, not thinking it was ever going to come in handy.*
- *`[bksp]`: removes the rightmost character/digit of the displayed value.*
    + *If the displayed value is 26, it becomes 2.*
    + *If the displayed value is 2, it becomes 0.*
    + *If the displayed value is 0, it remains 0.*

*Given a random sample of buttons with any of the above formats, what is the sum of every number reachable in at most three button presses, if we start with 0?*

#### Solution

##### Brute Force

Before we do this algorithmically, I actually want to go through it manually. 

Here is the puzzle input:

`[*9] [0->3] [/3] [*5] [5] [oct] [1->9] [9] [bksp]`

First, let's create a table of what the output will look like after we press each button when the screen is displaying `0`.

| input | output |
|:-----:|:-----:|
| `*9`  | 0     |
| `0->3` | 3    |
| `/3`  | 0     |
| `*5`  | 0     |
| `5`   | 5     |
| `oct` | 0     |
| `1->9` | 0    |
| `9`   | 9     |
| `bksp` | 0    |
| none  | 0     |

There are four possibilities after a single button press. The input could be displaying 0, 3, 5, or 9. Let's take each output, and see what happens after another button press. 

| Button/Screen |  0  |  3  |  5  |  9  |
|:-------------:|:---:|:---:|:---:|:---:|
| `*9`          | 0   | 27  | 45  | 81  |
| `0->3`        | 3   | 3   | 5   | 9   |
| `/3`          | 0   | 1   | 1   | 3   |
| `*5`          | 0   | 15  | 25  | 45  |
| `5`           | 5   | 35  | 55  | 95  |
| `oct`         | 0   | 3   | 5   | 11  |
| `1->9`        | 0   | 3   | 5   | 9   | 
| `9`           | 9   | 9   | 9   | 9   |
| `bksp`        | 0   | 0   | 0   | 0   |
| none          | 0   | 3   | 5   | 9   | 

There are now 14 possibilities: 0, 1, 3, 5, 9, 10, 15, 25, 27, 35, 45, 55, 81, and 95. Let's repeat the process once more:

| Button/Screen |  0  |  1  |  3  |  5  |  9  |  10  |  15  |  25  |  27  |  35  |  45  |  55  |  81  |  95  |
|:-------------:|:---:|:---:|:---:|:---:|:---:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|
| `*9`          | 9   | 9   | 27  | 45  | 81  | 90   | 135  | 225  | 243  | 315  | 405  | 495  | 729  | 855  |
| `0->3`        | 3   | 1   | 3   | 5   | 9   | 13   | 15   | 25   | 27   | 35   | 45   | 55   | 81   | 95   |
| `/3`          | 0   | 0   | 1   | 1   | 3   | 3    | 5    | 8    | 9    | 11   | 15   | 18   | 27   | 31   |
| `*5`          | 0   | 5   | 15  | 25  | 45  | 50   | 75   | 125  | 235  | 175  | 225  | 275  | 405  | 475  |
| `5`           | 5   | 15  | 35  | 55  | 95  | 105  | 155  | 255  | 275  | 355  | 455  | 555  | 815  | 955  |
| `oct`         | 0   | 1   | 3   | 5   | 11  | 12   | 17   | 31   | 33   | 43   | 55   | 67   | 121  | 137  |
| `1->9`        | 0   | 9   | 3   | 5   | 9   | 90   | 95   | 25   | 27   | 35   | 45   | 55   | 89   | 95   |
| `9`           | 9   | 19  | 39  | 59  | 99  | 109  | 159  | 259  | 279  | 359  | 459  | 559  | 819  | 959  |
| `bksp`        | 0   | 0   | 0   | 0   | 0   | 1    | 1    | 2    | 2    | 3    | 4    | 5    | 8    | 9    | 
| none          | 0   | 1   | 3   | 5   | 9   | 10   | 15   | 15   | 27   | 35   | 45   | 55   | 81   | 95   | 

Now, I'm not so much the masochist that I'm just going to manually add up all the numbers by myself. But I think this helps explain my thought process a little better than going straight into the algorithm.

##### Algorithm

1. Create a function to represent the operation of each of the fancy buttons. Include a function for the operation of pressing *no* button. 
2. Create an empty set: *outputs~1~*.
3. For each of the functions in step one, input 0, and add the output in *outputs~1~*.
4. Create a new empty set: *outputs~2~*. 
5. For each function input every output in *outputs~1~*, and add the output in *outputs~2~*. 
6. Create a new empty set: *outputs~3~*. 
7. For every function input every output in *outputs~2~*, and add the output in *outputs~3~*.
8. Sum up the outputs in *outputs~3~*. Return the answer. 

###### The Operations

1. Times `*9` `*5`
    - return input * constant
2. Transform `0->3`
    - convert number to string
    - convert constants to string
    - replace all occurrences of *constant~1~* to *constant~2~*
    - convert number back to number
3. DivideFloor `/3`
    - Divide input by constant
    - Round down to nearest integer
4. Append `5`
    - If number == 0:   
        + number = 5
    - Else:
        + concat number & 5
5. ChangeBase `oct`
    - create a string of eligible characters, starting with integers 0-9, then letters A-Z, depending on the base.
    - if the input is 0, return 0
    - set the result as a string
    - while the input number is greater than 0:
        - set remainder as the input mod base
        - set the digit as the character in the characters string at the position of the remainder
        - place the digit at the front of the result string
        - set the input number as itself divided by the base, rounded down to the nearest integer
    - if possible, change the result string to a number
6. Backspace `bksp`
    - if 0 return 0
    - else:
        - delete final character of number.
7. DoNothing
    - return input

##### Code

```javascript
/* Let's do some object oriented programming together! */

class FancyMicrowave {
  constructor(screen, buttons) {
    this.screen = screen
    this.buttons = buttons
  }
}

class ScreenDisplay {
  constructor() {
    this.value = 0
  }
  reset(value) {
    this.value = value
  }
  doNothing() {
    return this.value
  }
}

class Button {
  constructor(operation, symbol, ...constants) {
    this.operation = operation
    this.symbol = symbol
    if (this.operation !== "backspace") {
      if (this.operation === "transform") {
        this.from = constants[0][0]
        this.to = constants[0][1]
      } else {
        this.constant = constants[0][0]
      }
    }
  }
  press(screen) {
    if (this.operation === "times") {
      screen.value *= this.constant
    } else if (this.operation === "transform") {
      let str = screen.value.toString()
      let newstr = str.replaceAll(this.from, this.to)
      screen.value = parseInt(newstr)
    } else if (this.operation === "divideFloor") {
      screen.value = Math.floor(screen.value/this.constant) 
    } else if (this.operation === "changeBase") {
      let chars = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
      if (screen.value !== 0) {
        let n = screen.value
        let result = "";
        while (n > 0) {
          let rem = n % this.constant
          let ch = chars[rem]
          result = ch + result
          n = Math.floor(n / this.constant)
        }
        screen.value = parseInt(result, 10)
      } else {
        screen.value = 0
      }
    } else if (this.operation === "backspace") {
      let s = screen.value.toString()
      if (s.length === 1) {
        screen.value = 0
      } else {
        screen.value = parseInt(s.slice(0, -1), 10)
      }
    } else if (this.operation === "append") {
      if (screen.value === 0) {
        screen.value = this.constant
      } else {
        let outputstr = screen.value.toString() + this.constant.toString()
        screen.value = parseInt(outputstr)
      }
    }
    return screen.value
  }
}

let buttons = []
o

let i = 0
for (let op of operations) {
  let c = constantsArr[i]
  let symbol = ""
  if (op === "times") {
    symbol = `*${c[0]}`
  } else if (op === "transform") {
    symbol = `${c[0]}->${c[1]}`
  } else if (op === "divideFloor") {
    symbol = `/${c[0]}`   
  } else if (op === "append") {
    symbol = c[0]
  } else if (op === "changeBase") {
    symbol = bases[c[0]-1]
  } else if (op === "backspace") {
    symbol = "bksp"
  }
  btn = new Button(op, symbol, c)
  buttons.push(btn)
  i++
}

const screen = new ScreenDisplay()
const microwave = new FancyMicrowave(screen,buttons)

const outputs1 = new Set()

for (let btn of microwave.buttons) {
  btn.press(screen)
  outputs1.add(screen.value)
  screen.reset(0)
}
screen.doNothing()
outputs1.add(screen.value)
screen.reset(0)

const outputs2 = new Set()

for (let input of outputs1) {
  for (let btn of microwave.buttons) {
    screen.reset(input)
    btn.press(screen)
    outputs2.add(screen.value)
  }
  screen.reset(input)
  screen.doNothing()
  outputs2.add(screen.value)
}

const outputs3 = new Set()

for (let input of outputs2) {
  for (let btn of microwave.buttons) {
    screen.reset(input)
    btn.press(screen)
    outputs3.add(screen.value)
  }
  screen.reset(input)
  screen.doNothing()
  outputs3.add(screen.value)
}

let sum = 0

opArr = Array.from(outputs3)
for (let n of opArr){
  sum += n
}

console.log(sum)
```

#### Problem Two

*We still have the same **fancy microwave** and the same **buttons**. But now, we want to know **every** number we can make using the buttons.*

*The microwave has a safety feature, though: it can only display four digits.*

*So, with that in mind:*

**Starting from 0, what is the sum of every number reachable in any number of button presses?**

##### Solution

Since the fancy microwave display is limited to no more than four digits, that limits the possible outputs from 0 to 9999 (inclusive). Instead of checking every possible keypress sequence like we did in part 1, in part 2 we can instead check each of the possible 10,000 outputs to see if it is reachable. If it is, we can add it to the our list of outputs.  

**But** the thing is we **don't** have to check all 10,000 numbers. 

Remember, on the microwave screen, inputs = outputs. Every possible output is also a possible input. **That means we don't need to check for inputs that aren't produced as outputs!**

This is the perfect scenario for a breadth-first search. The key is that we think of this like a **node graph**. 

```plaintext
            ______f(f(0)) 
           | 
 _______f(0)______f(g(0))
|
0           ______g(f(0))
|_______g(0)
           |______g(g(0))
```

Let's input our real functions here. Input/outputs that are going to be used are captured in parentheses. Lines will terminate when we reach a stopping point.

```plaintext
(0) --- > *9(0) = 0 ---> STOP
 | 
 |
 |
 -------> 0->3(0) = (3) ---> *9(3) = (27) ---> ...      
 |                   |
 |                    ----> 0->3(3) = 3 ---> STOP
 |                   |
 |                    ----> ...
 |
 -------> ...
 ```

For the breadth-first search to work, we must ensure that each valid input gets one button press for each button. To do this, we aren't following one line to its termination. Instead, if you think of the graph as a family tree, we will go *generation by generation*, starting with the oldest. 

###### Algorithm

1. Set up two lists. One is the one you'll be working from (*queue*), the other is the outputs that have been worked (*visited*). At the beginning both lists should have one number: 0. 
2. Take the next number *q* from *queue*, removing it from *queue* to work with it. 
3. Press every button, using *q* as your input:
  - If the output isn't in *visited* AND has less than four digits, add it to both *visited* and *queue*
4. Repeat steps 2-3 until there are no more numbers in *queue*.
5. Sum up the values in *visited*.

###### Code

```python
import math

class Button:
    def __init__(self, operation, *constants):
        self.operation = operation
        if self.operation == "backspace":
            pass
        elif self.operation == "transform":
            self.fr = constants[0][0]
            self.to = constants[0][1]
        else:
            self.constant = constants[0][0]
    def press(self, inputVal: int()):
        outputVal = 0
        if self.operation == "times":
            outputVal = self.constant * inputVal
        elif self.operation == "transform":
            inpStr = str(inputVal)
            newStr = inpStr.replace(str(self.fr), str(self.to))
            outputVal = int(newStr)
        elif self.operation == "divideFloor":
            outputVal = math.floor(inputVal/self.constant)
        elif self.operation == "changeBase":
            chars = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
            if inputVal != 0:
                n = inputVal
                result = ""
                while n > 0:
                    rem = n % self.constant
                    ch = chars[rem]
                    result = ch + result
                    n = math.floor(n / self.constant)
                outputVal = int(result)
            else:
                outputVal = 0
        elif self.operation == "backspace":
            s = str(inputVal)
            if len(s) == 1:
                outputVal = 0
            else:
                outputVal = int(s[:-1])
        elif self.operation == "append":
            if inputVal == 0:
                outputVal = self.constant
            else:
                outputStr = str(inputVal) + str(self.constant)
                outputVal = int(outputStr)
        return outputVal

buttons = list()
operations = ["times", "transform", "divideFloor", "times", "append", "changeBase", "transform", "append", "backspace"]
constantsArr = [[9], [0,3], [3], [5], [5], [8], [1,9], [9], None]

for i in range(len(operations)):
    c = constantsArr[i]
    op = operations[i]
    btn = Button(op, c)
    buttons.append(btn)

queue = [0]
visited = [0]

while True:
    q = queue.pop(0)
    for btn in buttons:
        next = btn.press(q)
        if next not in visited and len(str(next)) <= 4:
            queue.append(next)
            visited.append(next)
    if len(queue) < 1:
        break

total = sum(visited)
print(total)
```

{% include 'challengenav.njk' %}'
