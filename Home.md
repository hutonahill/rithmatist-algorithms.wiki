# Welcome to the rithmatist-algorithms wiki!

### Current modules:
 - [wardingGen.py](https://github.com/hutonahill/rithmatist-algorithms/blob/main/wardingGen.py)
 - [wardingStrength.py](https://github.com/hutonahill/rithmatist-algorithms/blob/main/wardingStrength.py)

## wardingGen.py
For generating test lines of warding in order to test other features
 * `circleGen(radius, centerX =0, centerY=0)`
   * generates a list composed of the cordinates of a circle with a radius of `radius` originating from the point (`centerX`, `centerY`)
 * `circleGenTesting(radius, centerX = 0, centerY = 0)`
   * same as circleGen, except instead of returning a list it prints the list to the command line.

## wardingStrength.py
For generating the strength of segments in lines of warding
* `main(circleCords:list, powerMod = 1)`
  * `circleCords`: The coordinates for points on a line of warding. 
  * `powerMod`: a power modifier for the line of warding
  * Return: a list of strengths of segments of the line of warding starting 
    with the second full segment counterclockwise from the first point in the 
    input list
 * `calculateCurveHeight(base1:tuple, tip:tuple, base2:tuple)`
  * base1: one of the bases of a triangle
  * base2: the other base of a triangle
  * tip: the third point of a triangle
  * Return: the height of the input triangle