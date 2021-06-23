# "Informatics for Complete Beginners"

Ideas for development.

## Questions

Chapters 1 and 2 are probably long enough. Further questions of these type can be put in Chapter 5 ("mixed").

Chapter 3: Looping to solve problems
* Needs more

Chapter 4: Operating on a list of numbers
* Needs more

Chapter 5: Mixed
* Needs more

Chapter 6: 2D data
* This is very sketchy at the moment.

What comes after Chapter 6?
* Problem solving (basically, harder problems using the skills learned so far, like my old favourite: Wet Chairs)
* Dictionaries
* Dynamic programming

## Presentation

* Some kind of "call-out" box for highlighting information, especially programming tips and warnings like (from early experience):
  * how to print three lines instead of one
  * ensuring you indent/outdent your code appropriately
  * introducing new variables to store intermediate results
* The word "Scratch" is used on many pages but it's not really appropriate for most of them. In many cases "Hint(s)" would be better.

## Data

* [[Larger data sets]] kept separate from the main JSON and loaded on demand and garbage collected. Some design questions here.

## Software

* Have a single "version" file with the current version of software, data and book. When user calls `l.update()` it downloads just this file to see if any updates are available.
* Use multiprocessing.Process to perform judging so that timeouts can be enforced.
* Implement [[stress tests]]