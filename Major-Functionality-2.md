**Purpose of part 2 (Residential):**

The main purpose of the residential class is to gather the configuration information from the file, and determine which regions are the residential zones (represented by the character 'R') and what these regions will need to be changed to.

**Storage and Maintenance:**

A 2 dimensional array called 'region' is used to store all of the regions from each of the configuration files. Each specific region is represented by a different letter(T, P, R, C, I) or character(#, -). Each of these regions is stored into the 2 dimensional array as a char/character. There are multiple types of conditions for adjacency set, in order to change a region ('R') to the correct character. To represent the multiple conditions, there are multiple variables for adjacency. These variables for adjacency are integers/ints labeled: a, b, c, d, and e. Lastly there is another 2 dimensional array called 'temp,' which represents the given cells from the configuration files. The temp array will not change any of the given region, while the array called 'region' will change each region as needed.

**Functionality:**

There are three main functions created in the resident class.
The adjacent function uses a nested for loop to go through each region from the configuration file, and uses an if statement to set the boundaries. There is also an if statement to check the adjacent cells instead of the cell itself. Then there is a switch case that goes through each adjacent cell, and increments the proper adjacent variable by one when the condition is met. This will take a cell with the a residential region and it will check which condition of adjacency is met (based on the adjacency variable). Then when each condition is met the max number of times (1, 2, 4, 6, 8 - depending on the condition), the adjacent variable will reset to zero.
The change function uses a nested for loop to to go through each region from configuration file. Than there is a switch case that uses that fills up the temp array with the original/unchanged characters given from the configuration file.
The resident function uses a nested for loop to to go through each region from configuration file, and finds each case (R, 1, 2, 3, 4) from the temp array and switches the character in that region to 1, 2, 3, 4, or 5 (depending on the case). This function will then call the change function at the end.