---
date: 2026-12-04
status: complete
subtitle: "Perilous Pier"
layout: altpage.njk
permalink: /aoc-2026-day-4/
challenge: aoc-2026
entry: 4
---

{% include 'challengenav.njk' %}

### Day 4: Perilous Pier

[Link to Day 4](https://adventofcode.com/2026/day/4){.external-link}

#### Problem

*You have a list of partially damages barcodes, each containing ordered lists of the colors red (r), orange (o), yellow (y), green (g), blue (b), and violet (v). Some of the colors are no longer visible and can't be read (a question mark (?) is in their place).*

*Therefore, the barcodes need to be reprinted. The missing colors do not need to match exactly what they were before. However, they scanner should print each barcode using the fewest possible instructions (number of colors). Any color or repeated colors instructed to print will print on repeat until the end of the barcode, so if the barcode is 6-figures long, an instruction of **rv** will print **rvrvrv**. Likewise, if the damaged barcode read **rv??rv**, the shortest possible instruction would still be **rv**, which would have a length of **2**.*

*Write a function that takes a list of these barcodes, and returns the total number of required instructions to reconstruct all of them in the fewest instructions possible.*

##### Solution

###### Some background

The solution revolves around modular arithmetic so before writing it out in an ordered instruction list, I'm going to go through how it works first. 

Look at this barcode:

*"???v??b?"*

In order to see if we can create a set of repeating directions to complete the barcode efficiently, we need to look at this a modular string isntead of one long barcode. 

A mod 1 string follows this pattern: AAAAAAAA

"A" cannot be more than one character. It can be a question mark (?), since it's been established that can be *any* character, but in the string above, it cannot be both "v" and "b".


| ? | ? | ? | v | ? | ? | b | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |

In this pattern, 1 is assigned to both "v" and "b", so it doesn't work. 

Now we need to try mod 2. 

This follows the pattern: 12121212

| ? | ? | ? | v | ? | ? | b | ? |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 2 | 1 | 2 | 1 | 2 | 1 | 2 |

Above, "v" is assigned to 2, and "b" is assigned to 1, and all the others are unknown. There are no conflicts. This works as a solution, and so we only have to use 2 instructions for this barcode. 

In modular math, basically, our counts stop at a "modulus" and we "roll over". So mod 3 goes: 1-2-3-1-2-3-1-2-3. To convert any base-10 integer into a system with a modulus, we use the modulu operator `%`. 

For example, *4 % 3 = 1*. This means that in mod 3, the number 4 is 1: 1(1) -> 2(2) -> 3(3) -> 1(4). You divide 4 by 3, and take the remainder. 

This helps us understand our table a little better. Let's rotate it and add the position as zero-indexed. 

| Character (*c*)| Position (*p*) | Mod 2 (*m*) | Expression |
|:---------:|:--------:|:-----:|:----------:|
| ?         | 0        | 0     | 0 % 2 = 0  |
| ?         | 1        | 1     | 1 % 2 = 1  |
| ?         | 2        | 0     | 2 % 2 = 0  |
| v         | 3        | 1     | 3 % 2 = 1  |
| ?         | 4        | 0     | 4 % 2 = 0  |
| ?         | 5        | 1     | 5 % 2 = 1  |
| b         | 6        | 0     | 6 % 2 = 0  |
| ?         | 7        | 1     | 7 % 2 = 1  |

There should only be one non-question mark *c* for every number in the mod for the mod to be a solution. In this case, 1 is only assigned to v, and 0 is only assigned to b. 

###### The Algorithm

1. Create an integer or array of solutions. 
2. Create a function for determining the smallest period that works for a given string. 
    - Set *n* as the length of the barcode
    - Start a loop, starting a p = 1, going up to and including n:
        - Create an array called *buckets*: 
            + It's values should be `null` 
            + It should be length *p*
        - Set a flag as `true`
        - Start another, inner loop, this time starting at i = 0, up to and not including n:
            + Create a variable *ch* and let this be the character at position *i* of the barcode (zero-indexed)
            + if *ch* is "?", exit the loop, go to the next iteration. 
            + Create a variable *slot* that equals `i % p`:
                * Check the *buckets* array at the index of *slot* (which is a numerical value):
                    - If it is `null`, give it the value *ch*
                    - if it is non-null:
                        + Then check if it has the value *ch*:
                            * If yes, do nothing. 
                            * If no, set flag to false and break the loop.
        - If the flag remains true after all iterations of the inner loop, return *p* as the solution 
3. Add up all the solutions. 

```javascript
function smallestPtn(bc) {
  let n = bc.length
  for (let p = 1; p <= n; p++) {
    let buckets = new Array(p).fill(null);
    let flag = true
    for (let i = 0; i < n; i++) {
      let ch = bc[i]
      if (ch === "?") {
        continue
      }
      let slot = i % p
      if (buckets[slot] === null) {
        buckets[slot] = ch
      } else if (buckets[slot] !== ch) {
        flag = false
        break
      }
    }
    if (flag === true) {
      return p
    }
  }
}

function findTotalInstructions(barcodes) {
    let solutions = 0
    for (let barcode of barcodes) {
        let s = smallestPtn(barcode)
        solutions += s
    } 
    return solutions
}
```

```python
def smallestPtn(bc):
    n = len(bc)
    for p in range(1, n+1):
        buckets = [None] * p
        flag = True
        for i in range(n):
            ch = bc[i]
            if ch == "?": 
                continue
            slot = i % p
            if buckets[slot] == None:
                buckets[slot] = ch
                continue
            elif buckets[slot] != ch:
                flag = False
                break
        if flag == True:
            return p

def findTotalInstructions(barcodes):
    solutions = list()
    for barcode in barcodes:
        solution = smallestPtn(barcode)
        solutions.append(solution)
    return sum(solutions)
```


{% include 'challengenav.njk' %}