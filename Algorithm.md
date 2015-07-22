# Algorithm

#### Methods
* Advanced()
* AdvGetOverLappingArea3(int[], int[])
* MergeSame(int[][])
* SumInputs(int[])


There was a function called "Basic()", but it was ineffective thus removed leaving "Advanced()" by itself.

CrossLogic is a game about overlapping. Therefore one method that finds all the possible layout will do 90% of the work. Here is an example of what the method needs to do:
```
Given the input {2,3,2} there are four possible layouts.
o: fill x: empty
0123456789
ooxoooxoox
ooxoooxxoo
ooxxoooxoo
xooxoooxoo
````
Once we found all the possibilities, we can see there are some overlapping blocks. Let's flatten the filled ones:
```
0123456789
ooxoooxoox
ooxoooxxoo
ooxxoooxoo
xooxoooxoo
__________
xoxxooxxox
```
Think the flattening process as a 'AND' bitwise operator. Only the 'o's will be kept because that's what we want.

So here we have our near-perfect answer. We update the main grid with this answer.

There are some cases where there are something filled in the row. The solving logic is still the same, however we add one extra step to it.
```
Given the input {2,3,2} with the base row of 
[0123456789]
[oo________]
where o: fill x: crossed-out _ : empty
```
We still find all the possible layouts as done previously:
```
0123456789
ooxoooxoox
ooxoooxxoo
ooxxoooxoo
xooxoooxoo
```
But this time, we need the possibles to respect the base. So what we need to do is filter out those who do not comply.
```
base:
oo________
0123456789
ooxoooxoox
ooxoooxxoo
ooxxoooxoo
xooxoooxoo <- The first item doesn't match so we get rid of this
```
then flatten the rest...
```
0123456789
ooxoooxoox
ooxoooxxoo
ooxxoooxoo
__________
ooxxooxxox
```
merge with base...
```
base + flatten = new
  oo________
+ ooxxooxxox
= ooxxooxxox <- replace this with the base
```

The [Advanced()] function does the logic above through every horizontal then vertical rows until no changes has been made to the grid.

Inside [Advanced()], it constantly calls [AdvGetOverLappingArea3(int[],int[])], which does the three processes mentioned above
1. Find all possibles
2. Filtering
3. Merge -> Done in MergeSame(int[][]) function

As the iteration through all possible inputs is somewhat complicated, the [SumInputs(int[])] function is called to check and compare array indexes.
